# Writing MORT OS Programs

MORT OS runs compiled programs: `.mx` sources in [`programs/`](../programs/), built by `build.py`
into flat binaries and launched from the shell by name. This file is the reference for the program
format, the syscall ABI and the userland library. See [`docs/shell.md`](shell.md) for the shell and
[`docs/memory-map.md`](memory-map.md) for the physical layout.

## What a program is

A program is **a flat 32-bit binary with no ELF header**, linked to load at `0x00A00000`. It shares
no symbols with the kernel. The kernel enters it at byte 0, and that byte is the compiled Mort
`main`: `programs/prog.ld` places `.text.mort_main` first and fails the link if `mort_main` is not
at the load base. No assembly entry stub exists any more. A program ends by returning from `main`
or by calling `exit`; both give the kernel an exit status (the low 8 bits).

| Region | Address | Size | Note |
|---|---|---|---|
| Image and bss | `0x00A00000` | 64 KiB | Zeroed, then the file is copied in. `prog.ld` fails the link if image + bss is larger |
| Stack | `0x00A10000` to `0x00A20000` | 64 KiB | Grows down from `0x00A20000`. The program's own, not the kernel's |
| Mailbox | `0x009F0000` | 0x180 B | Syscall arguments and results |
| argv | `0x009F0200` | 0x600 B | Filled by the kernel before entry; read it through syscalls 7 and 8 |

## Build pipeline

`build_program()` in `build.py` concatenates `programs/lib/ulib.mx` with one `programs/*.mx`, then:

1. Compiles the Mort to freestanding C (`main` becomes `mort_main`).
2. Compiles that and `runtime.c` with `-ffunction-sections -fdata-sections -mno-sse -mno-sse2 -mno-mmx`.
   SSE is disabled in this kernel, so vector code would raise `#UD`.
3. Links at the fixed base with `prog.ld`, entry `mort_main`, `--gc-sections` (a program only
   carries the parts of the library it uses).
4. Runs `objcopy -O binary`.

Compiler error line numbers count from the start of the concatenation, so a program's errors are
offset by the length of `ulib.mx`.

Any new `.mx` in `programs/` is picked up automatically by `python build.py prog`. `lib/` is not
scanned.

**The disk image is seeded once.** `ensure_disk()` does nothing if `build/disk.img` exists, so after
adding or rebuilding a program delete that file (or reseed it with `python mkfs.py build/disk.img
--add-bin build/<name>.bin`). A new `<name>.bin` is moved from `/` into `/bin` and marked 0755 at
first boot.

## Running one

From the shell, type its name: the lookup tries `<name>`, `/bin/<name>`, `<name>.bin` and
`/bin/<name>.bin`. `exec <path> [args...]` runs one by path.

`ls`, `cat` and `echo` exist both as programs and as shell builtins. When `/bin/<name>.bin` is
present and executable the shell runs the program; the builtin is only the fallback for a machine
with no disk or an older disk image without the program. `ps`, `kill` and `ed` are programs only;
see [below](#ed-the-line-editor) for `ed`'s commands.

### The builtin fallbacks are not full equivalents

Each builtin slices the raw command string itself (e.g. `(cmd as u32 + 4) as *u8` for `cat`'s
argument) rather than splitting it into `argc`/`argv` words the way a program does, so it can only
act on one word, and two of the three have no no-argument case at all:

- **`cat`**: the builtin (`kmain.mx:3068`-`3091`) matches only `starts_with(cmd, "cat ")`, with no
  `streq(cmd, "cat")` case. A bare `cat` on a machine that falls back to it (no disk, or a disk
  image predating `/bin/cat.bin`) therefore prints `unknown command` instead of the program's
  `usage: cat <file>...` (`programs/cat.mx:22`-`25`, exit status 2). The builtin also reads only
  one file — `cat a b` resolves the literal (nonexistent) filename `"a b"`, since the whole
  remainder of the line is treated as one path, where the program loops over each argument
  (`programs/cat.mx:26`-`33`).
- **`echo`**: the same gap, for the same reason — `starts_with(cmd, "echo ")` (`kmain.mx:3435`-
  `3439`) with no `streq(cmd, "echo")` case, so a bare `echo` likewise falls through to `unknown
  command` (`kmain.mx:3443`-`3444`) instead of the program's blank line (`programs/echo.mx:3`-`14`:
  the argument loop is a no-op when `argc() < 2`, but the trailing `putln("")` always runs, so the
  program prints an empty line and exits 0 either way).
- **`ls`**: the builtin (`kmain.mx:2976`-`3027`) does have a `streq(cmd, "ls")` case matching the
  program's own no-argument default (`programs/ls.mx:42`-`46`, list the cwd), but like `cat` it
  resolves everything after `"ls "` as a single path. `ls /bin /home` is resolved as the one
  (nonexistent) path `/bin /home` and prints `not found: /bin /home`, rather than listing both
  directories under their own `<dir>:` headers the way the program does for more than one argument
  (`programs/ls.mx:50`-`53`).

All three gaps are reachable only on that same no-disk/stale-disk fallback path, since a current
disk image always ships `/bin/cat.bin`/`/bin/echo.bin`/`/bin/ls.bin`, and `try_migrated_program`
(`kmain.mx:2873`-`2887`) runs those instead of ever reaching the builtins above.

`$?` expands to the exit status of the last command. A program sets it to its exit status. A
command that is not found sets 127. Builtins always set 0, including when they print an error,
because they have no status of their own.

Argument splitting: words are separated by spaces, and `"double quotes"` group a word. `$VAR` and
`$?` expand before splitting. The limit is 16 arguments.

## The syscall ABI

A program fills the mailbox and raises `int 0x80`. All fields are 4-byte little-endian. Registers
carry nothing, because Mort's `asm()` takes one string and cannot bind operands (`BLOCKERS.md`).

| Address | Field | Direction |
|---|---|---|
| `0x009F0000` | syscall number | to kernel |
| `0x009F0004` | arg0 | to kernel |
| `0x009F0008` | arg1 | to kernel |
| `0x009F000C` | return value | to program |
| `0x009F0010` | entry address | kernel only |
| `0x009F0014` | arg2 | to kernel |
| `0x009F0018` | arg3 | to kernel |
| `0x009F001C` | saved kernel stack | kernel only |
| `0x009F0020` | exit status of the finished program | kernel only |
| `0x009F0024` | status passed to the exit path | kernel only |
| `0x009F0100` | syscall 4 line buffer, 120 chars + NUL | to program |

Calls that can fail return `-errno` as a u32 (`is_err`, `err_of`). The kernel prints no messages on
a program's behalf: error text is the program's job. Numbers are the POSIX ones.

| # | Name | Arguments | Returns |
|---|---|---|---|
| 1 | print and newline | `str` | none |
| 2 | print inline | `str` | none |
| 3 | uptime | none | seconds |
| 4 | read a line, polling | none | pointer to `0x009F0100` |
| 5 | write bytes | `buf`, `len` | `len`; `\n` starts a new line, `\r` is dropped |
| 6 | exit | `status` | does not return |
| 7 | argc | none | argument count |
| 8 | argv | `i` | pointer to argument `i`, or 0 past the end |
| 9 | stat | `path`, `ent` | 0 |
| 10 | readdir | `path`, `cursor` (start at 0), `ent` | next cursor, 0 at the end |
| 11 | read file | `path`, `offset`, `buf`, `len` | bytes read, 0 at end of file |
| 12 | write file | `path`, `buf`, `len`, `flags` (0 append, 1 replace) | `len`; creates a missing file |
| 13 | getpid | none | pid |
| 14 | process list | `cursor` (start at 0), `rec` | next cursor, 0 at the end |
| 15 | kill | `pid` | 0; killing yourself does not return |

Unknown numbers return `-ENOSYS` (38). Errors used: `EPERM` 1, `ENOENT` 2, `ESRCH` 3, `EIO` 5,
`EACCES` 13, `EFAULT` 14, `ENOTDIR` 20, `EISDIR` 21, `EINVAL` 22, `EFBIG` 27, `ENOSPC` 28,
`ENAMETOOLONG` 36, `ENOSYS` 38.

A directory entry or `stat` result is 40 bytes: `name[24]`, then `type` at +24 (0 file, 1 directory),
`size` +28, `mode` +32, `uid` +36. A process record is 40 bytes: `name[24]`, then `pid` +24, `state`
+28 (1 running, 2 exited), `status` +32, `uid` +36.

### `stat("/")` returns a record with no table entry behind it

The root directory is not a table entry (`kmain.mx:1523`: "Root is implicit: it is not a table
entry, it is 'everything with parent 255'"), so `stat` on it cannot read one. `sys_stat`
(`kmain.mx:2467`-`2475`) resolves the path with `fs_resolve`, which returns the sentinel `255` for
`/` — and, since a relative path starts from `g_cwd`, also for `.` whenever the working directory
is already root (`kmain.mx:1624`-`1633`) — then passes that straight to `ent_fill`
(`kmain.mx:2446`-`2465`). `ent_fill` special-cases index `255` (`kmain.mx:2452`-`2458`) instead of
reading `fs_type`/`fs_mode`/`fs_uid` on it, since those read past the table's 64 real entries: it
writes `name = "/"`, `type` 1 (directory), `size` 0, `mode` `0x1ED` (0755) and `uid` 0 straight into
the record. Those are the same constants `dir_mode`/`dir_owner` (`kmain.mx:3618`-`3625`) use
elsewhere to treat root as a root-owned, `0755` directory for permission checks — see
[`docs/accounts.md`](accounts.md#what-the-permission-bits-actually-do). `readdir`'s own loop only
ever calls `ent_fill` with a real `0`-`63` index (`kmain.mx:2487`), so this synthetic record is
`stat`-only — a program that calls `stat("/")` and then `ent_name()` on the result gets back the
single character `"/"`, not an empty or garbage name.

Paths may be absolute or relative to the shell's working directory, up to 63 characters, with each
component up to 23 — enforced by `path_check` (`kmain.mx:2414`-`2435`), which every one of `stat`,
`readdir`, read file and write file runs before touching the filesystem (`kmain.mx:2468`, `2478`,
`2497`, `2509`), rejecting a longer path with `-ENAMETOOLONG` first. See
[`docs/fs-design.md`](fs-design.md) for why this makes the syscall file API immune to an overflow
that the shell's own `mkdir`/`write` commands do not avoid.

The kernel bounds-checks each pointer a syscall dereferences and returns `-EFAULT` if it fails.
Every buffer must lie wholly inside `0x00A00000` to `0x00A20000` (the program's image, bss and
stack), and the check rejects a range whose end would wrap past 2^32. Buffers the kernel only reads
(syscall 5 and the data of syscall 12) and NUL-terminated strings (syscalls 1 and 2, and paths) may
instead lie in `0x009F0100` to `0x009F0800`, the line buffer and argv area. Results written back
(`stat`, `readdir`, file read, process list) must be in the program's own range.

This check only keeps the kernel's copy loops on addresses it chose to allow. It is a range test,
not protection: a program runs in ring 0, in the kernel's address space, and can write anywhere
itself. The kernel cannot tell a valid buffer from a garbage one inside the permitted range.

A dedicated test program, `programs/tests/sysbounds.mx`, exercises this check against every
wraparound and edge case; see [`docs/testing.md`](testing.md#test_execpy--running-compiled-programs).

Writing checks the file's permission bits, as `write` does. Reading does not check them, matching
the shell's `cat`.

### Typing a long answer to syscall 4 corrupts the row below it

`read_line()` (`kmain.mx:2196`-`2243`), the function behind syscall 4, echoes
each typed character by incrementing `g_pcol` with no upper bound besides
the 120-character buffer cap (`kmain.mx:2229`) — it never checks `g_pcol`
against the console's 80-column width the way its neighbors do. Two other
text-entry paths in the same file both guard against this: `print_prog_byte()`
(`kmain.mx:2162`-`2177`, the per-character helper `print_inline()`
(`kmain.mx:2179`-`2189`, the function syscalls 1 and 2 print through) calls
for each byte, and that syscall 5's write-bytes loop also calls directly,
`kmain.mx:2602`) wraps to a fresh line whenever `g_pcol >= 80`
(`kmain.mx:2171`-`2174`), and `kread_line()` (`kmain.mx:3565`-`3602`, the
shell's own masked-input reader for `su`/`passwd`) sidesteps the problem by
capping input at 60 characters (`kmain.mx:3590`) — comfortably under 80 even
with a prompt already on the line. `read_line()` has neither a wrap check
nor a cap low enough to make one unnecessary. That margin is specific to
`su`/`passwd`'s fixed-length prompts, though — `sudo` reuses the same
`kread_line()` behind a variable-length prompt and reopens this exact
overflow; see
[`docs/accounts.md`](accounts.md#sudos-password-prompt-can-overflow-past-column-79-unlike-sus-or-passwds)
for the concrete repro.

The effect once `g_pcol` reaches 80: `put_cell_at()` (`kmain.mx:752`-`759`)
computes a plain `put_index(row * 80 + col, ...)` in VGA text mode
(`kmain.mx:758`), and `put_index()` itself (`kmain.mx:746`-`749`) does no
bounds check — so column 80 lands at `(row + 1) * 80 + 0`, column 0 of the
row below, silently overwriting whatever is drawn there instead of
scrolling. In graphics mode, `put_cell_at()` instead calls `ui_put_cell()`
(`ui/borehole.mx:581`-`591`), which bounds-checks `col >= 80` and silently
drops the write instead — no glyph is drawn at all, which is a different
failure than the text-mode row-corruption above, not the same one: this
section's older wording ("marching right past the console's drawn edge")
described a pre-Borehole `draw_glyph` call that no longer exists.

This is concretely reachable with the shipped `ask.bin` sample, not just a
theoretical overflow: `exec_file` resets `g_pcol` to `0` right before
entering a program (`kmain.mx:2681`-`2682`), and `ask.mx`'s prompt,
`"what is your name? "` (`programs/ask.mx:5`), is 19 characters, so
`g_pcol` is already 19 when ulib's `read_line()` (`programs/lib/ulib.mx:254`-
`256`, wrapping syscall 4) starts echoing. Typing a name of 62 characters or
more places the 62nd character at column 80, which overwrites column 0 of
the line below the prompt in VGA text mode, or is silently dropped in
graphics mode, instead of wrapping onto a new one either way.

## The userland library

`programs/lib/ulib.mx` is the libc-equivalent, and every program gets it. It is all Mort.

| Area | Functions |
|---|---|
| Syscalls | `sys0` to `sys2`, `sys4`, `is_err`, `err_of`, `err_str` |
| Strings | `str_len`, `str_eq`, `str_copy`, `mem_copy`, `str_to_u32` (`NOT_A_NUMBER` on bad input) |
| Output | `puts`, `putln`, `put_bytes`, `put_char`, `put_u32`, `put_u32_w`, `put_pad`, `put_spaces`, `fmt_u32`, `putf` (`%s %u %%`, up to three arguments), `put_err` |
| Input | `read_line` |
| Process | `argc`, `argv`, `getpid`, `uptime`, `exit`, `kill`, `proc_next`, `proc_name`, `proc_pid`, `proc_state`, `proc_status`, `proc_uid` |
| Files | `stat`, `readdir`, `fs_read`, `fs_write` (`FW_APPEND`, `FW_REPLACE`), `ent_name`, `ent_type`, `ent_size`, `ent_mode`, `ent_uid` |

The names `file_read` and `file_write` are reserved by the Mort compiler, hence `fs_read` and
`fs_write`.

## Processes: what actually exists

There is no scheduler and no preemption. A program runs to completion inside the shell's command
path with interrupts off, in ring 0, in the one shared address space. Exactly one program can be
alive at a time, and it is always the one making the syscall.

The process table is real but small: one permanent record for the kernel (pid 1), the running
program, and records of up to 7 programs that have exited, the oldest overwritten first. Pids count
up from 2 and are not reused.

`kill` therefore has three real outcomes. Killing pid 1 is refused with `EPERM`. Killing your own
pid ends you with status 143. Every other pid, including one that has already exited, is `ESRCH`.
`BLOCKERS.md` records what is missing for anything more.

`ps` (`programs/ps.mx`, 43 lines) prints the process table one `proc_next` record at a time, under
the literal header `  PID STATE   STATUS  UID NAME` (`programs/ps.mx:15`). Each row writes PID
right-aligned to 5 columns, STATE left-padded to 7 (`running` or `exited`), STATUS right-aligned to
8 (the exit status for an exited record; for a running one, a hardcoded `"       -"` — seven spaces
and a dash, chosen to land in the same 8-column field rather than computed with `put_u32_w`,
`programs/ps.mx:31`), UID right-aligned to 4, then NAME (`programs/ps.mx:27`-`39`). With no
argument, only records where `proc_state(r) == PROC_RUNNING` print (`programs/ps.mx:26`) — in
practice exactly two, since at most one program is ever alive: the kernel's permanent slot 0 record
(pid 1, state fixed at `1` by `proc_init`, `kmain.mx:2257`-`2262`) and `ps`'s own record. `ps -a`
(`programs/ps.mx:6`-`8`) additionally prints every exited record still held in the table — up to the
7 remaining slots described above, oldest pid overwritten first. Any argument other than exactly
`-a`, or more than one argument, prints `usage: ps [-a]` and exits 2 (`programs/ps.mx:7`-`11`).

The NAME column is not the path given to `exec` — `proc_start` (`kmain.mx:2265`-`2297`) builds it
when the record is claimed: it starts copying after the last `/` in the path (`find_last_slash`,
`kmain.mx:2300`-`2309`), up to 23 characters, and stops early the moment the remaining text from
that point is exactly `.bin` (an exact string match via `streq`, `kmain.mx:2284`), dropping the
extension. `exec /bin/ask.bin` therefore shows up in `ps` as `ask`, not `ask.bin` or
`/bin/ask.bin`; a program whose filename doesn't end in `.bin` keeps its name as typed, directory
stripped only. The one record never built this way is the kernel's permanent slot 0 (pid 1):
`proc_init` (`kmain.mx:2257`-`2262`) sets its name directly to the literal string `"kernel"`
before any program ever runs, so it is never subject to the same stripping.

## `ed`: the line editor

`ed <file>` (`programs/ed.mx`) holds one file in memory and edits it a line at a time at a `: `
prompt — no screen redraw, no cursor, one command per line. Wrong argument count prints
`usage: ed <file>` and exits 2 (`programs/ed.mx:191`-`195`).

`load()` (`programs/ed.mx:47`-`98`) reads the file through `fs_read`, splitting on `\n` and
dropping `\r`. A missing file (`ENOENT`) is a new, empty document ("new file"); any other read
error prints it and `ed` exits 1 before the edit loop starts (`programs/ed.mx:196`-`199`). The
in-memory buffer is fixed at 200 lines of up to 120 characters each (`MAX_LINES`/`LINE_MAX`,
`programs/ed.mx:13`-`14`) — a file over either limit fails to load with `"ed: file has more than
200 lines"` or `"ed: file has a line over 120 characters"` (`programs/ed.mx:69`-`79`), and `ed`
cannot open it at all, not even read-only.

Commands, read at the prompt (`programs/ed.mx:200`-`245`):

| Command | Does |
|---|---|
| `l` | List every line, numbered from 1 (`list()`, `programs/ed.mx:181`-`189`) |
| `a` | Append lines at the end; a line that is exactly `.` ends input (`input_lines()`, `programs/ed.mx:140`-`155`) |
| `i N` | Insert lines before line `N` (1-based; `N` may be `count + 1` to insert at the end), `.` ends input (`programs/ed.mx:219`-`225`) |
| `c N TEXT` | Replace line `N` with `TEXT` (`programs/ed.mx:232`-`241`) |
| `d N` | Delete line `N` (`programs/ed.mx:226`-`231`) |
| `w` | Save to the path given on the command line (`save()`, `programs/ed.mx:100`-`137`) |
| `q` | Quit; refuses if there are unsaved changes (`programs/ed.mx:205`-`210`) |
| `q!` | Quit, discarding unsaved changes (`programs/ed.mx:211`-`212`) |

Anything else that isn't blank prints `?` (`programs/ed.mx:242`-`244`). An out-of-range `N` (`0`,
or above the line count — `count + 1` for `i`, `count` for `c`/`d`) prints `ed: no such line` and
the command is a no-op (`i`'s own check at `programs/ed.mx:220`-`222`; `c`/`d` share `line_arg()`,
`programs/ed.mx:172`-`179`).

`w` writes the buffer through `fs_write` in up to 512-byte chunks: the first with `FW_REPLACE`
(resets the file to empty), the rest with `FW_APPEND`, one `\n` after every line including the
last. There is no line-range command, no search/replace, no undo, and no multi-file editing —
`w` and `q`/`q!` are the only way in or out.

That first `FW_REPLACE` chunk is not undone if the save fails partway through. In the kernel,
`sys_fwrite` (`kmain.mx:2508`-`2543`) handles `FW_REPLACE` by setting the entry's size to 0 and
calling `fs_sync()` (`kmain.mx:2532`-`2539`) *before* writing any new bytes; only if that sync
itself fails does it restore the old size (`kmain.mx:2536`, "undo: the old contents are still
there"). Once that sync succeeds, the truncation is already committed to disk, and the new
content is written separately by `fs_append_bytes` (`kmain.mx:2059`-`2096`), which has its own,
later `fs_sync()` and its own "undo" — but that undo only restores the in-memory size field to
what it was at the *start of `fs_append_bytes`*, which for a `w` save is already 0. So a disk
failure on any sector write inside `fs_append_bytes` (`kmain.mx:2069`/`2086`) or on its own sync
(`kmain.mx:2092`-`2095`) makes `sys_fwrite` return `EIO` to `ed`'s `save()`
(`programs/ed.mx:111`-`114`, `:129`-`132`), which prints the error and stops — but the file is
already empty on disk, not restored to what `w` was asked to save over. A disk error partway
through any other `w` chunk (the `FW_APPEND` ones) only loses the lines written so far in that
chunk, since `FW_APPEND` never truncates first. Not reproducible without a faulty disk, so left
undemonstrated — flagged in [`BACKLOG.md`](../BACKLOG.md) for a human to decide whether `w`
should hold the truncation until the new content is confirmed written.

## Writing a new one

Drop a `.mx` file with `fn main() -> int` in `programs/`. Call the library directly; do not
redeclare syscalls. [`programs/echo.mx`](../programs/echo.mx) is the smallest complete example.
