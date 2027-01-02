# Backlog

Real, finishable improvements — the daily agent picks ONE and ships it end-to-end.
Rules: check items off when done, add follow-ups you discover, never do two at once,
smallest reviewable change wins.

**Safety — read this first.** MORT OS is a from-scratch kernel whose behavior can
only be verified by **booting it in QEMU**, and the daily cloud agent has **no QEMU
and cannot build or boot the kernel**. So the agent works on **documentation and
non-behavioral text only** — `README.md`, files under `docs/`, and source code
*comments*. It must **not** change kernel logic (the behavior of any `*.mx` file),
`build.py` behavior, assembly (`*.s`), or linker scripts — those require a local
QEMU boot test that a human runs. Every factual claim in a doc must be grounded in
the actual source (cite `file:line`); if the only useful work would touch kernel
behavior, add a backlog item describing it and stop.

## Documentation
- [x] A `docs/programs.md` reference for MORT OS's user-program format and syscall ABI. Done 2026-08-09: no doc previously gathered the four-syscall ABI (print+newline, print inline, uptime, read-line), the mailbox layout, and the `programs/*.mx` build pipeline (`pstart.s`/`prog.ld`, `build_program()` `build.py:274`-`320`) in one place — it was scattered across a one-paragraph summary in `docs/architecture.md`, an address-only table in `docs/memory-map.md`, and comments duplicated across the three `programs/*.mx` sample files. Wrote a grounded reference: what a program is, the build pipeline cited to `build.py`, a full syscall table cited to `on_syscall()` (`kmain.mx:1860`-`1881`), the calling convention shown via real snippets from `programs/hello.mx`/`ask.mx`, and how `_program_sources()` (`build.py:323`-`328`) auto-discovers any new `.mx` file dropped in `programs/`. Linked from README's "Running programs" section and `docs/architecture.md`'s "Programs and syscalls" section. Verified every `file:line` citation against current source and checked all markdown links resolve (script-checked, not just spot-checked).
- [x] `docs/architecture.md` — the boot chain, execution model, and major subsystems, cited to source. Done 2026-07-29: covers both boot paths (`qemu-system-i386 -kernel` vs. the Limine ISO), the `_start` → `kernel_setup` → `mort_kmain` handoff (`boot.s`, `idt.s`), the `kmain()` init order (`kmain.mx:3589-3625`), the three interrupt sources that drive all post-boot behavior (keyboard/timer/syscall), the four-app desktop dispatch (`g_app`, `switch_app`, `kmain.mx:2839-2850`), and the `exec`/syscall mailbox ABI — linking out to the four existing detail docs rather than repeating them. Corrected two inaccuracies in this backlog item's own description while writing it: the kernel never transitions to long mode (stays 32-bit protected mode throughout — verified in `boot.s`/`idt.s`), and the filesystem is MortFS, not "VexFS" (Vex is the unrelated browser-app tribute, `g_app == 2`). Also confirmed, contrary to the item's wording, there is no scheduler anywhere in the source — documented that absence explicitly instead of describing a scheduler that doesn't exist. Linked from README's "How it fits together" section.
- [x] `docs/memory-map.md` — a single table of every fixed address the kernel uses, each row citing the source line that defines it. Done 2026-07-26: kernel load (1 MiB), VGA buffer (`0xB8000`), disk buffers (SECBUF/TABCACHE/FILEBUF), syscall mailbox (`0x009F0000`-`0x009F0179`), program load base (`0x00A00000`, not `0x01000000` — that address is actually the heap base per `kmain.mx:1043`, so this item's own description had the wrong address; corrected in the doc), heap base/top. Framebuffer address is dynamic (read from multiboot info), noted as such rather than listed as fixed.
- [x] `docs/shell.md` — a reference table of the built-in shell commands (read them out of `kmain.mx`), one line of behavior each. Done 2026-07-25: every command in `run_command_impl` (`kmain.mx:2100`-`2602`), cited by line, plus `$VAR` expansion and command history.
- [x] `docs/networking.md` — the mortnet layers (RTL8139 → ARP → IPv4 → UDP → DHCP → DNS → TCP → HTTP) and which `net/*.mx` file implements each. Done 2026-07-28: a layer table citing every builder/parser function by `file:line`, plus a "what `net`/`httpd` actually do" section tracing the real runtime path through `net/netapp.mx`'s `net_dhcp`/`net_httpd`. Linked from README's Networking section. Also noted, grounded in a grep across the repo: `net/dns.mx` is fully implemented and host-testable but is never called from the kernel (no shell command or `netapp.mx` path invokes it), and none of `test.py`/`test_fs.py`/`test_exec.py`/`test_gfx.py` exercise `net`/`httpd` at all.
- [x] README: a "build and boot it yourself" quickstart — the real `build.py` subcommands and QEMU invocation, with the expected first lines of serial output. Verify command names against the actual `build.py`. Done 2026-07-31: the existing quickstart's commands already matched `build.py`'s `COMMANDS` dict, so the gap was the "expected output" half — and there is no serial console in this kernel (confirmed: no serial I/O anywhere in `kmain.mx`/`boot.s`/`idt.s`), so that part of the item's own premise was wrong; documented the real VGA/framebuffer console output instead. Added two grounded transcripts: the bare `-kernel` path (`build.py run`) shows just the boot banner (`kmain.mx:3599`) and prompt, since `run_script(1)` (`kmain.mx:884`) finds no multiboot module without an ISO and no-ops; the `run-iso` path additionally runs the baked-in `STARTUP_TXT` (`build.py:88-90`) via `run_script(1)` at `kmain.mx:3608`, but boots straight to the home launcher overlay (`open_launcher`, `kmain.mx:3362`), so the transcript is only visible after pressing `Esc` — noted that, since a reader who doesn't press Esc would otherwise never see it. Traced every intervening init call (`fs_init`, `fs_ensure_layout`, `fs_populate_bin`, `acct_init`, `login_default`, `cwd_init`) for stray output before writing the transcript; none print anything.

- [x] A `docs/hardware.md` reference for the PCI/USB/audio subsystem (`net/hardware.mx`, `net/hci_usb.mx`, `net/audio.mx`) — the only subsystem with real implementation depth but no dedicated doc, only a one-paragraph README bullet. Done 2026-08-11: wrote a grounded reference covering `hw_scan_pci`'s class/subclass table (`net/hardware.mx:12`-`34`) and that it only runs on-demand from Settings, not at boot; the PC speaker (`net/hardware.mx:36`-`58`); `ethernet_disconnect` (`net/hardware.mx:60`-`66`); the full UHCI boot-time enumeration sequence in `net/hci_usb.mx` (controller find/reset, root-port probing, the hand-built TD/QH control-transfer pipeline for GET_DESCRIPTOR/SET_ADDRESS/GET_CONFIGURATION, and the Bluetooth-HCI-class heuristic that's the only thing behind `g_hw_bluetooth`) — including the "polling until IRQ support is added" comment (`net/hci_usb.mx:205`) confirming it runs before interrupts are enabled; and AC'97 init/volume/test-tone in `net/audio.mx`, also on-demand not at-boot. Caught and fixed one of my own draft claims before committing: I initially wrote that the Settings volume-cycle control could momentarily display above 100, but tracing `(g_audio_volume + 25) % 125` through `ac97_set_volume`'s own clamp (script-verified) showed the clamp happens before the value is stored, so the display never actually exceeds 100 — corrected. Also documented a small but genuine gotcha: Settings' "PS/2 keyboard" row always prints the literal string `"Ready"` (`net/settings.mx:283`) with no actual presence probe behind it. Linked from README's hardware bullet, `docs/architecture.md`'s kernel-entry section, and `docs/networking.md`'s "unrelated to mortnet" disclaimer. Verified every `file:line` citation and markdown link with the same script-based check used in prior passes (0 out of range, 0 broken).
- [x] A `docs/settings.md` reference for the Settings app (`net/settings.mx`, 623 lines) — it had real surface area (13 sidebar sections, 5 interactive sub-pages, a keyword search overlay) but no dedicated doc, only passing mentions in README/`docs/hardware.md`. Done 2026-08-13: read the file in full and wrote a grounded reference: the 13-section sidebar table (which sections are read-only vs. open a sub-page, each cited to its draw function); the `g_settings_view`/`g_settings_section`/`g_settings_sel`/`g_settings_scroll` navigation state machine (`settings_up`/`settings_down`/`settings_back`/`settings_enter`, `net/settings.mx:452`-`545`); the Personalization, Clock, Accessibility, and Ethernet sub-pages (Hardware controls deliberately deferred to `docs/hardware.md`, cross-linked, since that doc already covers it in depth); and the search overlay's fixed 16-keyword index, substring matcher (`settings_matches`, `:78`-`96`), and result-to-section mapping. Caught one genuine drift while grounding the doc: the `g_settings_view` field comment (`net/settings.mx:11`) only listed 3 of its 6 actual values (missing accessibility/hardware/network, added after the comment was written) — fixed the comment in place, kept it on one line so no line numbers after it shifted (verified: file still 623 lines, and existing `net/settings.mx:` citations in `docs/hardware.md`/`README.md`/this file, all below line 11, still match). Linked from README's app-list bullet and `docs/architecture.md`'s window-manager section. Verified every `file:line` citation against current source and checked every markdown link/anchor across `README.md` and `docs/*.md` resolves with a script (0 out of range, 0 broken).
- [x] A `docs/testing.md` reference for the four test scripts (`test.py`, `test_fs.py`, `test_exec.py`, `test_gfx.py`) — README only ever listed the invocation commands, never what each one actually checks. Done 2026-08-12: wrote a grounded reference covering what each script boots/seeds and asserts (read all four scripts in full to write this, not just their docstrings), plus a table documenting the shared harness API `test.py` exports (`boot`/`type_line`/`screen_text`/`wait_for`/`shutdown`) that `test_fs.py`/`test_exec.py` build on. While tracing `test_gfx.py`'s per-app top-bar tab assertions (`test_gfx.py:105`-`140`, checking pixel colors at fixed coordinates for "tab active"/"tab inactive") against current source to cite them accurately, found they test for a feature that doesn't exist in `kmain.mx` as currently written: `draw_topbar()` (`kmain.mx:467`-`473`) draws no per-app tabs (only the OS label, F5/F12 hints, and the clock), and `draw_tab()` (`kmain.mx:453`-`462`) — the helper that would draw one — is confirmed dead code by grep, consistent with this backlog's own existing item about it. Documented the mismatch in `docs/testing.md` rather than editing `test_gfx.py` itself (Python test assertions are outside this agent's docs-only scope, and I have no QEMU to confirm whether the assertion currently passes or fails) — added a follow-up item below for a human to check. Linked from README's testing section. Verified every `file:line` citation and markdown link with the same script-based check used in prior passes (0 out of range, 0 broken).

- [x] `docs/architecture.md` never described how the Mort source actually becomes the multiboot ELF that its own "Boot chain" section boots — `build.py`'s `build()` was undocumented outside a one-paragraph mention in README's ASCII diagram. Done 2026-08-16: added a "Build pipeline" section between "Boot chain" and "Kernel entry" covering all four real steps, each grounded and cited: (1) `net/*.mx` is concatenated with `kmain.mx` into one translation unit before compiling (`build.py:109-122`) — the same glue loop `net/settings.mx`'s header comment already points at; (2) cross-compilation to `x86-freestanding-none` via Zig (`_zig()`, `build.py:96-103`), including a genuinely undocumented "why" worth surfacing: the `-mno-sse`/`-mno-sse2`/`-mno-mmx` flags exist because SSE is disabled at runtime (`CR4.OSFXSR=0`) and an `-O2` vectorized `memset` would otherwise fault (`#UD`) on real hardware (`build.py:127-132`); (3) `runtime.c`'s freestanding `memset`/`memcpy`/`memmove`, compiled and linked in exactly like `kmain.c`/`boot.s`/`idt.s` (`build.py:139-146`, `runtime.c:1-4`) — this file wasn't mentioned in any doc before today; (4) the final link into `build/kernel.elf` and what `build.py check` validates on it (`build.py:148-153`, `check()` `build.py:158-190`). Cross-linked to `docs/programs.md`'s existing build-pipeline section for the parallel (but differently-linked) `programs/*.mx` path. Verified every `file:line` citation against current source; no new links added (referenced files already had entries elsewhere in the doc).

- [x] `docs/architecture.md`'s "desktop / window manager" section named the Files and Vex apps in one clause each with no further detail — everything else about them (navigation, keybindings, graphics-only reachability) was undocumented. Done 2026-08-17: read both apps in full (`files_draw`/`files_draw_content`/`files_open`/`files_back`/`files_on_key`, `kmain.mx:2681`-`2774`; `vex_page_home`/`vex_page_about`/`vex_draw`/`vex_on_key`, `kmain.mx:2778`-`2821`) and added a new "The Files and Vex apps" section between "The desktop / window manager" and "Programs and syscalls", grounded and cited: Files' two-view state machine (list vs. content, `g_files_sel`/`g_files_view`/`g_files_entry`/`g_files_count`, `kmain.mx:50`-`53`) and the no-disk error path (`kmain.mx:2694`-`2698`); Vex's two static pages (`g_vex_page`, `kmain.mx:54`) and that its drawn address bar accepts no input despite looking like one. Also traced and documented a genuine, previously-unstated asymmetry: `switch_app` (`kmain.mx:2839`-`2850`) resets Files' view/selection state on every switch into it, but has no equivalent reset for Vex. Confirmed both apps are entirely unreachable in text mode by re-checking `on_key`'s `g_gfx` gate around the F1-F4 dispatch (`kmain.mx:3503`-`3508`) — `g_app` can never leave `0` without it. Verified every `file:line` citation against current source with the same script-based range check used in prior passes (0 out of range); no new markdown links added (checked all existing links across `README.md`/`docs/*.md` still resolve).

## Doc quality
- [x] Audit `README.md` and `docs/` for claims that have drifted from the current source (feature list vs. what is actually implemented) and correct them, citing the source for each fix. Partial progress 2026-08-06: spot-checked every `file:line` citation in `README.md`, `docs/architecture.md`, `docs/shell.md`, and most of `docs/memory-map.md` against the current source (`kmain.mx`, `boot.s`, `idt.s`, `linker.ld`) — all matched, nothing stale found there. The real drift found was a missing feature, not a stale citation: `net/hardware.mx` (PCI bus scan), `net/hci_usb.mx` (UHCI USB driver), and `net/audio.mx` (AC'97 audio) are fully implemented and wired into the Settings app's "Hardware & Devices" page (`settings_hardware`, `net/settings.mx:280`) but were entirely absent from README's "What it does" list — fixed with a new grounded bullet. Also fixed `kmain.mx:49`'s `g_app` comment, which listed only 3 of the 4 apps (`0 terminal, 1 files, 2 vex` — missing `3 settings`), found while cross-checking the app-switch dispatch (`kmain.mx:3510-3518`) against it. Still unaudited: `docs/networking.md`'s `net/*.mx` citations beyond the NIC driver row, `docs/fs-design.md`'s historical sections 1-5, and `mkfs.py`/`build.py` internals. Further progress 2026-08-07: audited every `file:line` citation in `docs/networking.md`'s layer table and its "What `net`/`httpd` actually do" section (`net/endian.mx`, `net/checksum.mx`, `net/rtl8139.mx`, `net/eth.mx`, `net/arp.mx`, `net/ip.mx`, `net/icmp.mx`, `net/udp.mx`, `net/dhcp.mx`, `net/dns.mx`, `net/tcp.mx`, `net/http.mx`, `net/netcfg.mx`, `net/netapp.mx`, plus `kmain.mx:2131-2137`'s `net`/`httpd` dispatch). All matched except the NIC driver row: `rtl_init`, `rtl_poll_rx`, and `rtl_transmit` were each cited one line past their actual `fn` line (`net/rtl8139.mx:64`/`129`/`175` vs. the real `63`/`128`/`174`) — fixed all three. Still unaudited: `docs/fs-design.md`'s historical sections 1-5, and `mkfs.py`/`build.py` internals. Further progress 2026-08-08: audited `docs/fs-design.md` against `mkfs.py` and the current `kmain.mx` FS code — found the biggest drift yet. MortFS is now v2, not v1: `mkfs.py` writes `version = 2` (`mkfs.py:31`) and `fs_init` (`kmain.mx:1296`-`1332`) auto-upgrades any v1 disk in place on first boot. v2 adds directories, Unix-style permissions (`mode`), and ownership (`uid`) in the 12 bytes of each file-table entry that Section 2.3 called "reserved" — `type`/`parent`/`uid`/`mode`/`mtime`, accessors at `kmain.mx:1269`-`1273`. None of this was in `docs/fs-design.md` at all, and its Section 7 non-goals still claimed "No directories" as current. `docs/shell.md` (audited 2026-08-06, still accurate) already documents the resulting `cd`/`mkdir`/`rmdir`/`chmod`/`chown` commands, so only `fs-design.md` was stale. Fixed: added a grounded "MortFS has since grown a v2 format" note up top citing every relevant function, corrected the Section 2.3 reserved-bytes row, and corrected the Section 7 non-goals bullet (left the stale text visible with a strikethrough-style note rather than silently deleting a direct quote of the original v1 list, per this doc's own established convention for historical sections). Also fixed `mkfs.py`'s docstring and `--help` text, which still said `python kernel/mkfs.py`/`python kernel/build.py`/`kernel/docs/fs-design.md` (comment/docstring only — no argparse behavior changed, verified with `--help`). Still unaudited: `docs/fs-design.md` Sections 1 and 3-6 line-by-line (only the format-version and directory claims were checked against source; the ATA driver section (1) and buffer/shell-spec sections (3-6) were not re-verified this pass), and `build.py` internals. Further progress 2026-08-09: audited `docs/fs-design.md` Section 1 (ATA PIO driver spec) and Section 3 (buffer addresses) line-by-line against `kmain.mx`'s `ata_init`/`ata_wait_bsy`/`ata_wait_drq`/`ata_read`/`ata_write` and the `SECBUF`/`TABCACHE`/`FILEBUF` constants — every port number, status-bit mask, and address matched exactly, including the `0xFC` PIC mask claim (verified against `idt.s:131`). Also mechanically checked every `file:line` citation across `README.md` and all of `docs/*.md` with a script that resolves each citation against the cited file's actual line count (0 out of range) and a second script that resolves every markdown link (0 broken) — a cheap check worth re-running on future passes since it catches the citation-drifted-after-an-edit-elsewhere failure mode that spot-checking misses. Spot-verified `build.py`'s `net/*.mx` glue-loop citation in `net/settings.mx` (`build.py:113`-`121`, still accurate) and the `STARTUP_TXT`/`ensure_disk`/`disk()` citations behind README's ISO quickstart (still accurate). Sections 4-6 remain deliberately unaudited per-claim: the doc's own header already discloses they're historical/pre-implementation prose superseded by `docs/shell.md`, so auditing them further would just restate that disclosure. `build.py` internals are now covered by this pass and the new `docs/programs.md` item above (its build-pipeline section audited `build_program()`/`_program_sources()`/`prog()` in full). Net effect: no remaining unaudited surface found to be materially stale — treating this item as complete unless a future pass turns up new drift after further source changes.
- [x] `docs/fs-design.md` opens with "Nothing here is implemented yet; this is the spec to implement from" (line 3), but MortFS is fully implemented and shipping (`kmain.mx` has `fs_init`/`fs_read_file`/etc., `docs/shell.md` documents `ls`/`cat`/`write`/`rm`/`run` as working commands). Done 2026-07-27: replaced the header with a "Status: implemented" note citing the real functions (`fs_init` `kmain.mx:1296`, `fs_create` `kmain.mx:1587`, `fs_read_file` `kmain.mx:1662`, `fs_remove` `kmain.mx:1732`, `ata_init`/`ata_read`/`ata_write` `kmain.mx:1175`-`1241`, `g_run_depth` guard `kmain.mx:40`/`895`) and flagging that Sections 0-5 are historical (drafting-time paths like `kernel/kmain.mx`/`kernel/mkfs.py`/`mort/typechecker.py` were not rewritten, only the header), Section 6 is the executed plan not a to-do, Section 7's non-goals are current limitations. Body sections 1-5 left untouched per the item's own scope.
- [x] `docs/fs-design.md` sections 1 and 5.1 still say `kernel/kmain.mx` and `kernel/mkfs.py` — the real files are `kmain.mx` and `mkfs.py` at the repo root. Done 2026-08-02: fixed the copy-pasteable commands in Section 5 (`### 5.1 mkfs.py`, `### 5.2 build.py` headers and their code blocks) to the real flat-layout paths, since those are invocations a reader could actually try to run. Left the historical narrative prose alone (e.g. "drafted as `kernel/kmain.mx` below" in the intro) per the doc's own header explaining Sections 0-5 are a kept-as-is historical record — only the runnable bits were broken, so only those were fixed. While grounding the Section 2 quote of the kernel's `bad filesystem` message against the actual source, found it doesn't match verbatim (doc said "run:", source says "host:" — `kmain.mx:1751`); corrected the quote and discovered the source string itself still hard-codes the stale `kernel/mkfs.py` path, which is a genuine source bug (see new item below), not a doc bug — left the quote showing that stale path since it's what the kernel actually prints.
- [ ] `kmain.mx:1751`'s `bad filesystem` message hard-codes a stale path: `"bad filesystem (host: python kernel/mkfs.py disk.img)"` — the real invocation is `python mkfs.py build/disk.img` (`mkfs.py` lives at the repo root, not under `kernel/`, and `build.py`'s own hints at `build.py:345`/`372` point at `build/disk.img`). A one-line string fix for a human with a local QEMU boot test to confirm the new message still fits the print budget; found while grounding `docs/fs-design.md`'s quote of this message against the actual source.
- [x] `power`, `lock`, and `sleep` shell commands silently no-op in VGA text mode — `open_power_menu` (`kmain.mx:3145`), `open_lock` (`kmain.mx:3199`), and `open_sleep` (`kmain.mx:3229`) all `return` immediately `if !g_gfx`. Worth a doc note (or, as a code change for a human with a local QEMU boot test, a `no display` message instead of silent no-op). Done 2026-08-04: this item's own premise was only a third right — read all three functions and only `open_power_menu` actually silently no-ops; `open_lock` and `open_sleep` both print an explicit message (`"lock needs the graphical desktop"` / `"sleep needs the graphical desktop"`, `kmain.mx:3200`-`3203` and `kmain.mx:3230`-`3233`) before returning. Documented the real per-command behavior in `docs/shell.md`'s `power`/`lock`/`sleep` rows, which previously said nothing about text-mode at all. Left the code as-is (no message for `power` in text mode) — a human with a local QEMU boot test could add one, matching the pattern `open_lock`/`open_sleep` already use, per this item's own suggestion.
- [x] `net/rtl8139.mx`'s header comment (line 1) says the file lives at `glue/rtl8139.mx`; the real path is `net/rtl8139.mx`. Same comment also says "M1 does transmit only — receive arrives with ARP in M2" (line 10-11), but receive is already implemented in this same file (`rtl_poll_rx`, `net/rtl8139.mx:129`) — a stale milestone note from an earlier development stage. Small comment fix, found while writing `docs/networking.md`. Done 2026-08-01: fixed the path (`net/rtl8139.mx`), dropped the now-false "lives in `glue/` rather than `net/`" rationale, and replaced the transmit-only milestone note with a line naming both `rtl_transmit` and `rtl_poll_rx` (the latter polled from `net/netapp.mx:79`/`195`, confirmed by grep) as implemented.
- [ ] `net/dns.mx` is a fully implemented, host-tested DNS A-record resolver that no shell command or kernel code path ever calls (confirmed by grepping for `dns_` outside that file) — found while writing `docs/networking.md`. Either wire it up (e.g. an `httpd` variant that resolves a configured hostname, or a `nslookup`-style shell command) as a code change for a human with a local QEMU boot test, or leave as-is and just keep the doc note that it's currently dead code.
- [x] README's "What it does" list only names three apps (Terminal, Files, Vex browser) switched with F1/F2/F3, but the source has four: `on_key` (`kmain.mx:3503-3508`) maps F1-F4 to `switch_app(0..3)` where app `3` is a Settings app (`settings_on_key`/`settings_draw`, dispatched at `kmain.mx:2849`), and F5 opens a home launcher (`open_launcher`, `kmain.mx:3362`) not mentioned in the README at all. Found while writing `docs/architecture.md`; feeds the "audit README for drifted claims" item above. Done 2026-07-30: fixed both the intro paragraph and the "What it does" bullet to name all four apps (Terminal, Files, Vex, Settings — the latter backed by `net/settings.mx`, confirmed a real personalization/clock/network/hardware control center, not a stub) plus the F5 launcher, citing `kmain.mx:3503-3508` and `kmain.mx:3362`.
- [x] `net/settings.mx` implements the Settings app (`settings_draw`/`settings_on_key`) but lives under `net/` alongside the actual networking stack — it's pulled in only because `build.py`'s `build()` (`build.py:110-119`) glues every `net/*.mx` file into the same translation unit as `kmain.mx`. Not a bug (build works fine), just a confusing location for a file with nothing to do with networking; worth a one-line comment at the top of `net/settings.mx` noting why it's there, or a human could move it to a top-level file as a build.py-touching change. Found while verifying the app-list fix above. Done 2026-08-03: added a comment block at the top of `net/settings.mx` explaining the file's location, citing the actual glue loop (`build.py:113-121`, confirmed by reading the current file — line numbers had drifted slightly from this item's original `build.py:110-119`). Comment-only change, no behavior touched.
- [x] `draw_tab()` (`kmain.mx:453-462`) — a helper for drawing a highlighted app-switcher tab in the top bar — is defined but never called anywhere in the source (confirmed by grep); `draw_topbar()` (`kmain.mx:467-473`) only draws static "F5 home"/"F12 power" hint text, no per-app tabs. Either dead code a human can remove, or an unfinished feature; found while verifying the app-list fix above. Done 2026-08-05: `draw_topbar()`'s own header comment was itself stale — it claimed to draw "app switcher tabs (F1/F2/F3)" when the function body never does. Fixed both comments (source-comment-only change, verified line count unchanged so no other doc's `kmain.mx:` citations drifted): `draw_tab()` now notes it's unused, `draw_topbar()` now describes what it actually draws and points at `draw_tab()` as the unused helper. No other doc referenced "app switcher tabs" so nothing else needed correcting. The underlying dead-code-or-unfinished-feature question is still a human call — left as a new backlog item below since it requires a code decision, not a doc one.
- [x] `draw_tab()` (`kmain.mx:453-462`) is a fully-working unused helper — a code-level decision, not a doc one: either wire it into `draw_topbar()` to actually render F1-F4 tabs (an unfinished feature), or delete it as dead code. Either way needs a local QEMU boot test to confirm the top bar still renders correctly. Left open when correcting `draw_topbar()`'s stale comment (2026-08-05); this item is the follow-up code work the comment fix doesn't cover. OBSOLETE 2026-11-10: moot — see the "Borehole GUI rewrite" entry below. `draw_tab`/`draw_topbar` (and `g_app`/the whole F1-F4 app model) no longer exist anywhere in the source (0 grep hits across `kmain.mx`/`ui/borehole.mx`/`net/*.mx`); the old GUI was deleted wholesale (`git log --oneline -- ui/borehole.mx`, first commit `95770a7 Borehole: delete the old GUI and build the drill-site start screen`).
- [x] There is no serial console anywhere in this kernel (`boot.s`, `idt.s`, `kmain.mx` — grepped, nothing touches COM1/0x3F8 or any UART). All console output is VGA text (`put_index`) or a drawn framebuffer console (`draw_glyph`), both behind `put_cell_at` (`kmain.mx:505-517`). Worth a one-line note wherever a reader might assume a serial log exists (there is currently no such assumption in the docs, but the original wording of the README-quickstart backlog item above assumed one — future doc work should not repeat that assumption). Found while grounding the 2026-07-31 README quickstart addition. Done 2026-08-10: added the note right after README's quickstart transcript (the one place a reader watching QEMU output might reach for a serial log instead), citing the same grep result and `put_cell_at` (`kmain.mx:505-517`, verified exact) as the funnel point for both VGA and framebuffer output. Re-confirmed the grep: no `serial`/`0x3F8`/`COM1`/`UART` hit anywhere in `boot.s`, `idt.s`, or `kmain.mx`.
- [x] The `run-iso` boot path opens straight to the home launcher overlay (`open_launcher`, `kmain.mx:3619`, called unconditionally when `g_gfx`) rather than the terminal, so first-time users booting the ISO see icon tiles, not a shell prompt, until they press `Esc` or `Enter` on Terminal. Not necessarily a bug, but worth confirming is the intended first-boot experience — a human with a local QEMU boot test could decide whether to change it (code change, out of scope for the docs agent) or just leave it as designed. Found while writing the ISO transcript in the README quickstart addition (2026-07-31). OBSOLETE 2026-11-10: `open_launcher` no longer exists (0 grep hits) — the whole launcher/icon-tile GUI it describes was deleted in the Borehole rewrite (see entry below).
- [x] `test_gfx.py`'s per-app top-bar tab assertions (`test_gfx.py:105`-`140`) check for pixel colors that no current source path produces — see `docs/testing.md`'s `test_gfx.py` section for the full trace (`draw_topbar()` draws no tabs; `draw_tab()`, the helper that would, is unused dead code per the existing `draw_tab()` backlog item above). A human with a local QEMU + ISO toolchain should actually run `test_gfx.py` to confirm whether these specific checks currently pass or fail. If they fail, this is the same underlying code decision as the `draw_tab()` item (wire it up or remove it) plus a test fix; if they somehow pass, this doc's reasoning has a gap worth finding. Found 2026-08-12 while writing `docs/testing.md`. OBSOLETE 2026-11-10: `test_gfx.py` no longer contains any `draw_topbar`/tab-color assertion (grepped: zero hits) — it was rewritten for the Borehole UI along with the rest of the old-GUI test surface.
- [x] `python build.py iso`/`run-iso` (and `test_gfx.py`, which calls `build.iso()` directly) only work on Windows — undocumented anywhere. Done 2026-08-14: read `build.py` in full looking for fresh doc gaps (BACKLOG's own doc items were all already checked off) and found `iso()` (`build.py:219`-`271`) fetches `limine.exe`/`xorriso.exe` — Windows PE binaries, `LIMINE_ZIP`/`XORRISO_ZIP` at `build.py:65`-`66` — and executes them directly via `subprocess.run` (`build.py:261`-`269`), with `_cygpath()` (`build.py:212`-`216`) converting paths to the Cygwin form `xorriso.exe` expects; no Wine invocation or OS branch anywhere in the script. Added a grounded note to README's "A real bootable ISO" section and to `docs/testing.md`'s harness-requirements paragraph (linking back to the README note), so a Linux/macOS reader hits this before an opaque exec-format failure instead of after. `build`/`check`/`run`/`window`/`disk`/`prog`/`test.py`/`test_fs.py`/`test_exec.py` are unaffected — confirmed none of them call `iso()` or touch `TOOLS`/`LIMINE_ZIP`/`XORRISO_ZIP`.
- [ ] `build.py iso()` fails on non-Windows hosts with a raw `subprocess`/OS-level exec error (attempting to run a fetched `.exe` directly, `build.py:261`/`269`) rather than a clear message. A human with the ability to test on Linux/macOS could add an early `sys.platform` check in `iso()` that exits with a clear "Windows only (or install/invoke via Wine)" message instead — a `build.py`-behavior change, out of scope for the docs-only agent, and small enough to verify without a QEMU boot (just needs running `python build.py iso` on a non-Windows host to confirm the current failure mode first). Found 2026-08-14 while grounding the Windows-only ISO note above.
- [x] `font_data.mxinc` (repo root, 258 lines) declares a `g_font: [u8; 4096]` bitmap font but is never referenced by `build.py` or any `*.mx`/`*.s` file. Done 2026-08-15: all prior doc-item leads in this backlog were either already checked off or explicitly out-of-scope code changes, so this pass re-read the repo root for undocumented surface and found this file by grepping for `font_data` across the whole tree (zero hits outside the file itself). Diffed it byte-for-byte against the `g_font` array actually compiled into the kernel (`kmain.mx:74`-`331`, used by `draw_glyph`, `kmain.mx:420`) — identical. Added a header comment to `font_data.mxinc` itself (comment-only, no behavior change) explaining it's an orphaned duplicate, and a new "Orphaned files" section in `docs/architecture.md` with the same finding, cited and cross-linked. Left the file in place rather than deleting it — deleting an unreferenced file is safe (nothing includes it) but is a repo-structure change outside this pass's README/docs/comments scope; noted below as a follow-up a human can do in one command.
- [ ] `git rm font_data.mxinc` — confirmed dead/orphaned (see item above, `docs/architecture.md`'s "Orphaned files" section, and the header comment now on the file itself). Deleting it changes no kernel behavior since nothing includes it, so this is safe for a human to do without a QEMU boot test; left undone by the docs-only agent since removing a tracked file is a repo-structure change, not documentation.
- [x] `docs/shell.md`'s `export NAME=value` row never mentioned that custom shell variables are capped at 8 slots, and that exceeding the cap fails **silently** (no error, no message — the assignment is just dropped). Done 2026-08-18: every other unchecked backlog item was an explicitly out-of-scope code change (kernel logic, `build.py` behavior, or a QEMU-verified test run), so this pass searched the source directly for undocumented gotchas and found one: `g_env_name`/`g_env_val` are fixed at "8 slots x 32 bytes" / "8 slots x 64 bytes" (`kmain.mx:36`-`37`), and `env_set` (`kmain.mx:1938`-`1955`) silently `return`s (`kmain.mx:1941`-`1943`) when asked to add a *new* variable name past `g_env_count >= 8` — with no feedback printed anywhere in the `export` dispatch (`kmain.mx:2362`-`2371`). Also confirmed re-`export`-ing an *already-set* name still works past the cap, since updates skip the count check (`env_find` finds the existing slot, so the `i == 64` branch containing the cap check never runs). Extended the `export` row in `docs/shell.md` with this, cited to source. Comment/doc-only change; verified the citation ranges against current source.

## Doc quality (found 2026-08-18, not yet done)
- [x] `mkfs.py:60`'s `make()` function docstring still says `"""Create (or overwrite) a MortFS v1 image at \`path\`."""` even though `mkfs.py` writes `VERSION = 2` (`mkfs.py:33`), self-checks `version == VERSION` (`mkfs.py:152` after this pass's edit; was `:148`), and its own success message prints "MortFS v2" (`mkfs.py:134` after this pass's edit; was `:130`). The *module-level* docstring (`mkfs.py:19`-`21`) was already corrected to v2 during the 2026-08-08 pass (see the "Audit README and docs/ for claims that have drifted" item above), but that pass missed this second, function-level docstring 40 lines later. One-word fix (`v1` → `v2`), comment-only, no behavior change — small enough for tomorrow's docs pass to pick up directly. Done 2026-08-20: corrected the `make()` docstring to "MortFS v2" and, since a fresh image is the one case that never hits the kernel's v1->v2 upgrade path, added a sentence noting `make()` writes every entry's v2 metadata directly (file/root-parent/uid 0/mode `0o644`, `mkfs.py:120`-`123`, `struct.pack("<BBBBII", 0, 255, 0, 0, 0o644, 0)`) so the docstring's own claim is verifiable at the code right below it. Also fixed a stale citation this item introduced: the doc claim in `docs/fs-design.md` pointed at `mkfs.py:31` for the version constant, but `VERSION = 2` is at `mkfs.py:33` (line 31 is `SECTOR = 512`) — corrected the citation and named the constant (`VERSION`) so it survives future line drift. Docstring/doc-only change, no `argparse` or write behavior touched. Re-ran the citation/link check across `README.md` + all `docs/*.md`: 329 citations, 0 out of range; 43 links, 0 broken.
- [x] README's "Build & run" section documents `check`/`run`/`iso`/`run-iso`/`prog` each with an explanation, but `python build.py window` (`build.py:432` → `run_windowed()` → `_run(fullscreen=False)`, `build.py:428`-`429`) is only ever name-dropped once, in the aside listing which commands aren't Windows-only (`README.md:155`). Worth a one-line addition near `README.md:71`-`73` alongside `check`/`run` explaining it boots the same kernel+disk as `run` but in a resizable window instead of fullscreen. Found 2026-08-18 while looking for fresh doc gaps after the rest of the backlog was resolved or out-of-scope. Done 2026-08-19: verified `run_windowed()` (`build.py:428`-`429`) calls the same `_run()` (`build.py:403`-`421`) as `run()`, differing only in the `fullscreen` flag (skips the `-full-screen` QEMU arg, `build.py:413`-`414`) — same `build()`+`ensure_disk()`+disk-attached QEMU invocation either way. Added a one-line `python build.py window` entry to the `check`/`run` code block (`README.md:71`-`73`).
- [x] `docs/*.png` had three screenshots (`app-vex.png`, `mortos-home.png`, `mortos-lock.png`) that no `README.md`/`docs/*.md` file referenced (checked with a grep of every `.png` basename across all markdown) — found 2026-08-21 while looking for fresh doc gaps after every unchecked backlog item turned out to be an explicitly out-of-scope code/asset change. Done 2026-08-21: viewed all three. `mortos-home.png` and `mortos-lock.png` are accurate, current screenshots — text-matched byte-for-byte against `draw_launcher()`'s tile labels/hint string (`kmain.mx:3327`-`3359`, "Terminal"/"Files"/"Vex"/"Settings"/"Power", "arrows move   Enter open   Esc close   (F5 = home)") and `draw_lock()`'s copy (`kmain.mx:3168`-`3195`, "Locked"/"type your password, then Enter") — so added both to README: the lock screen next to the existing power-menu screenshot in "Session & power" (both describe `open_lock`/the power menu in the same paragraph), and the home launcher in "What it does" right before the existing Files screenshot (the launcher is the F5 entry point the same bullet already describes). `app-vex.png` turned out to be stale, not just unused: it shows per-app tabs (`F1 terminal`/`F2 files`/`F3 vex`) drawn in the top bar, but `draw_topbar()` (`kmain.mx:467`-`473`) draws no such tabs — confirmed by this backlog's own earlier finding that `draw_tab()`, the helper that would draw them, is unused dead code (`kmain.mx:453`-`462`). Left it out and added a follow-up below rather than publish a doc image that contradicts the already-documented current behavior. Verified every `.png` reference across `README.md`/`docs/*.md` resolves to an existing file (script-checked).
- [x] `docs/app-vex.png` is a stale screenshot: it shows `F1 terminal`/`F2 files`/`F3 vex` tabs drawn in the top bar, but current `draw_topbar()` (`kmain.mx:467`-`473`) draws no per-app tabs at all (`draw_tab()`, the would-be tab-drawing helper, is confirmed unused dead code — see the existing `draw_tab()` backlog item). Either the screenshot predates a since-removed feature, or it was staged/mocked rather than captured from a real boot. A human with a local QEMU+ISO boot (`python build.py run-iso`, screen-dumped) could recapture an accurate one and add it next to the existing `docs/app-files.png` in README's "What it does" section — the Vex app currently has prose but no screenshot, same gap this pass filled for the home launcher and lock screen. Found 2026-08-21 while adding the other two previously-unused screenshots to README. OBSOLETE 2026-11-10: moot both ways — `docs/app-vex.png` no longer exists in the tree, and the Vex app itself is gone (deleted along with the rest of the old GUI in the Borehole rewrite, see entry below).
- [x] `net/netcfg.mx`'s header comments (lines 10-11, 19 before this fix) said our IPv4 address was "fixed to QEMU's default SLIRP guest address so the demo needs no DHCP (that arrives in M3)" and that `net_set_ip` was "hardcoded at boot, or learned from DHCP in M3" — stale milestone language from before DHCP existed, same pattern as the already-fixed `net/rtl8139.mx` header comment. DHCP is fully implemented (`net/dhcp.mx`) and already wired up: `net_dhcp()` (`net/netapp.mx:46`-`121`) zeroes `g_our_ip` at the start of every lease attempt (`net/netapp.mx:57`-`58`) and calls `net_set_ip()` again with the DHCP-leased address on ACK (`net/netapp.mx:95`) — confirmed by reading `net_dhcp` in full and cross-checking `docs/networking.md`'s own already-correct note about this (`docs/networking.md:61`-`65`, added in an earlier pass) against the two now-corrected comments. Done 2026-08-23: rewrote both comments to describe DHCP as implemented rather than a future milestone, citing the real functions/lines above; comment-only change, no behavior touched. Since the new comment adds lines, updated the two `net/netcfg.mx:` citations that shifted in `docs/networking.md` (`g_our_ip`'s declaration: `:13` -> `:18`; `net_handle_frame`: `:29` -> `:35`) and re-ran the repo's citation/link checks (all `file:line` citations across `README.md`+`docs/*.md` in range, all markdown links resolve).
- [x] The users/authentication/permissions subsystem (`kmain.mx:2852`-`3009`, plus the `can_write` call sites in the FS code) had real depth — an account table, hashed passwords, auto-login, `su`/`sudo`/`passwd`, and owner/mode bits on every MortFS v2 entry — but no dedicated doc: `docs/shell.md` documented the commands one row each, and the only prose about the *model* was a single clause in `docs/architecture.md`'s kernel-entry section. Done 2026-08-24: every remaining unchecked backlog item was an explicitly out-of-scope code change, so this pass read the subsystem in full and wrote `docs/accounts.md`: the in-memory 8-slot account table and its two default accounts (`root`/`toor` uid 0, `mortuex`/`mort` uid 1, `acct_init` `kmain.mx:2900`-`2904`) with djb2 hashes (`hash_pw` `kmain.mx:2860`-`2868`); the three consequences of the table being in-memory and fixed (nothing persists across a reboot, `acct_add` `kmain.mx:2870`-`2885` has no caller but `acct_init` so `su` can only target those two names, and `chown` `kmain.mx:2533` accepts a uid with no account behind it); the boot-time auto-login sequence (`kmain.mx:3603`-`3606`) and why `ensure_home`/`fs_ensure_layout`/`fs_populate_bin` produce root-owned entries (they run before `login_default()` sets `g_uid = 1`, while `g_uid` is still its initial 0, `kmain.mx:25`); the six places the current user surfaces (prompt, `whoami`, `$USER`/`$HOME`, `ls`'s uid column, the launcher's welcome line, and the lock screen); and the permission model itself — `can_write` (`kmain.mx:2974`-`2982`) and its exactly three call sites (`fs_create_full` `kmain.mx:1540`-`1544`, `write` `kmain.mx:2296`-`2300`, `rm` `kmain.mx:2334`-`2338`) plus `chmod`'s owner-or-root and `chown`'s root-only checks. Two grounded findings worth the doc on their own: `lock_ok` (`kmain.mx:3212`-`3219`) checks the *current user's* hash, so README's "the lock password is `mort`" is only true before an `su root` (then it's `toor`) — documented rather than changing README's line, which is correct for the default session; and the mode bits are only partly live — read bits are never consulted (`cat`, `kmain.mx:2258`-`2277`), execute bits are never consulted (`exec_file`, `kmain.mx:1892`-`1920`, runs a `0600` file just as happily as the `0755` one `fs_populate_bin` marks at `kmain.mx:1649`), and `rmdir` (`kmain.mx:2235`-`2257`) makes no `can_write` call at all. Linked from README's "What it does" list and `docs/architecture.md`'s kernel-entry paragraph — and while linking, corrected that paragraph's "the one built-in user account", which has been wrong since `acct_init` has always created two. Re-ran the citation/link check across `README.md` + all `docs/*.md`: 305 citations, 0 out of range; 51 links, 0 broken.

## Doc quality (found 2026-08-25, not yet done)
- [x] `fs_create` (`kmain.mx:1587`) is dead code with a stale, misleading comment: it claimed to be "used by `write`'s fast path", but that stopped being true once MortFS grew directories (v2) — `write`'s creation path (`kmain.mx:2302`-`2311`) always resolves the target directory via `fs_parent_of` and calls `fs_create_full` directly, even for root-level files, so `fs_create` (a thin `fs_create_full(name, 255, 0)` wrapper) has no call sites anywhere in the repo (confirmed by grep across every `.mx`/`.py` file: the only hit is its own `fn` line). Found 2026-08-25 while looking for fresh doc gaps — every remaining unchecked backlog item was an explicitly out-of-scope code change (kernel logic or a QEMU-verified test run), so this pass grepped every `fn` definition in `kmain.mx`/`net/*.mx` for call-site counts, same technique that previously found `draw_tab`/`font_data.mxinc`/`net/dns.mx` as dead/unwired code. Done 2026-08-25: rewrote `fs_create`'s comment (`kmain.mx:1586`-`1591`) to state it's dead code and why, citing the real `write` call site instead of the false one. Also fixed two docs that cited `fs_create` as part of the live filesystem core: `docs/architecture.md:201`'s subsystem-summary bullet now names `fs_create_full` (the function `write`/`mkdir`/account setup actually call); `docs/fs-design.md`'s top "Status: implemented" note now cites `fs_create_full` too, with a new parenthetical explaining `fs_create` is the now-dead wrapper this note used to point at. Left the historical Section 1-6 body of `fs-design.md` untouched (it still says `fs_create` in several places, e.g. lines 400/425/518/665) — those sections are the doc's own pre-implementation design prose, already explicitly marked as a kept-as-is historical record predating the v1-to-v2 split, and `fs_create` as originally specced there is what `fs_create_full` grew from; rewriting historical narrative is against this doc's own established convention (see the 2026-08-02 backlog entry above). Comment/doc-only change, no kernel logic touched. Re-ran the citation/link check across `README.md` + all `docs/*.md`: citations in range, links resolve.

## Doc quality (found 2026-08-26, not yet done)
- [x] `docs/networking.md`'s per-layer table cited several `net/*.mx` functions as if they were part of the live receive/verify path, when they're actually dead code — same "audit for drift" pattern as earlier passes, this time turned up a cluster instead of one line. Found 2026-08-26: every remaining unchecked backlog item was an explicitly out-of-scope code change (kernel logic, `build.py`, or something needing a QEMU boot), so this pass re-ran the "grep every `fn` for call-site count" technique that previously found `fs_create`/`draw_tab`/`font_data.mxinc`/`net/dns.mx`, this time across all of `net/*.mx` + `kmain.mx` together (322 `fn` definitions checked). Found a cluster of unused functions the doc's table presented as live: `swap16`/`swap32` and the `hton16`/`ntoh16`/`hton32`/`ntoh32` wrappers around them (`net/endian.mx:11`-`22` — the stack actually uses `be16_load`/`be32_load`/etc. instead); `arp_build_request` (`net/arp.mx:25` — only `arp_build_reply` is ever called, since the kernel never initiates its own ARP request); `mac_eq`/`eth_dst` (`net/eth.mx:23`/`58`); `rtl_send_hello` (`net/rtl8139.mx:196`, a debug broadcast-test-frame helper); and, in every transport-layer `*_verify` function (`ip_verify` `net/ip.mx:50`, `icmp_verify` `net/icmp.mx:17`, `udp_verify` `net/udp.mx:48`, `tcp_verify` `net/tcp.mx:76`) plus `icmp_build_echo_request`/`tcp_window`/`tcp_payload`/`udp_src_port`. Traced *why* the four `*_verify` functions are unused by reading the actual receive dispatch in full — `net_handle_frame` (`net/netcfg.mx:35`-`85`) and the DHCP/TCP handling in `net_dhcp`/`net_httpd` (`net/netapp.mx:82`-`90`, `:203`-`212`) — and confirmed (via `awk` scan of both function bodies) that neither calls any checksum/verify function anywhere: the kernel builds correct checksums on every packet it sends but validates none of what it receives. That's a genuine, previously-undocumented runtime fact, not just dead-code trivia, so it got its own new "Unverified receive path" section rather than a table-cell footnote. Fixed the table rows for Byte order/NIC driver/Ethernet/ARP/IPv4/ICMP/UDP/TCP to name only the functions actually called and flag the rest as unused with citations. Comment/doc-only change, no kernel logic touched; verified every new `file:line` citation against current source line-by-line (not just range-checked) since several were multi-function ranges.

## Doc quality (found 2026-08-27, not yet done)
- [x] `docs/architecture.md`'s "Execution model" section listed three interrupt sources (keyboard, timer, syscall) as driving all post-boot behavior, but a fourth exists and behaves very differently: the 32 CPU exception vectors. Found 2026-08-27 while looking for fresh doc gaps — every remaining unchecked backlog item was an explicitly out-of-scope code change, so this pass read `idt.s`'s exception path (`ISR_STUB` macro, `idt.s:180`-`184`; `isr_common`, `idt.s:219`-`226`) and `on_exception` (`kmain.mx:2629`-`2635`) in full. Done 2026-08-27: added a fourth bullet documenting that unlike the other three sources, an exception's stub never returns (`cli` then an infinite `hlt` loop — no `iret`, no end-of-interrupt) so a fault is unrecoverable and only a reboot clears it, and that `on_exception` prints only the raw vector number — through the same `put_cell_at` (`kmain.mx:505`-`517`) funnel as all other console output, so visible in both VGA text and graphics mode — not a per-vector fault name, demonstrated by the `crash` shell command's `ud2` (vector 6, `#UD`). While grounding the `crash` citation, found `docs/shell.md`'s entire command table had drifted: every `kmain.mx` line number in the Source column from `help` onward, plus several inline citations further down (`exec_file`, `open_power_menu`, `open_lock`, `open_sleep`, `poweroff`, `try_exec_path`, `env_set`'s cap-check, `fs_guard`, `expand_vars`, `run_command`/`run_command_impl`), were each off by exactly 4 lines from current source — traced to an untracked 4-line insertion somewhere between `fs_init` (`kmain.mx:1296`, still correctly cited everywhere) and `fs_create_full` (`kmain.mx:1533`, already correct in `docs/fs-design.md`), meaning different docs drifted out of sync with source at different times rather than from one clean repo-wide shift. Re-verified and corrected every citation in `docs/shell.md` line-by-line against current source (61 spot-checks scripted against the actual file content, not just range-checked) rather than assuming a uniform offset applied everywhere. Re-ran the citation/link check across `README.md` + all `docs/*.md`: 378 citations, 0 out of range; 48 links, 0 broken.
- [x] The `docs/shell.md` citation-drift fix (2026-08-27) covered only that one file; this pass covered the two files it flagged as likely also affected. Done 2026-08-28: verified every `kmain.mx:` citation in `docs/architecture.md` (44 citations) and `docs/accounts.md` (49 citations) individually against current source — not a blanket offset, since the prior pass's own finding held (`docs/fs-design.md`'s `fs_create_full` citation was already current while others weren't). Confirmed drift is real but *localized*: most citations from `on_syscall` (kmain.mx:1864) onward through the account/shell-dispatch region (kmain.mx:2200s-3600s) were stale by exactly +4 lines and got fixed (28 citations in `architecture.md`, 24 in `accounts.md`) — but a contiguous block around `fs_create_full`/`fs_set_meta` (`kmain.mx:1533`-`1593`, cited in `accounts.md`'s permission-bits section) was already correct and needed no change, confirming those exact items from the note above (`fs_create_full` at `kmain.mx:1540`-`1544`) were false alarms. Also fixed one unrelated pre-existing off-by-one, found while verifying: `fs_uid`/`fs_mode`'s citation in `accounts.md` said `kmain.mx:1272`-`1273`, real is `1271`-`1272`. Method: for every citation, read the actual source at the cited line(s) and confirm it matches what the doc says is there — line-count-in-range checks alone would have missed all of this, same lesson as the `shell.md` pass. Re-ran the citation/link check across `README.md` + all `docs/*.md`: 0 citations out of range, 0 broken links.
- [x] The `docs/shell.md`/`docs/architecture.md`/`docs/accounts.md` citation-drift audits (2026-08-27/28) did not cover `README.md`, `docs/memory-map.md`, `docs/fs-design.md`, `docs/programs.md`, or `docs/networking.md` — a quick automated pass (compare each `` `fn_name` `` citation's line number against that function's real `^fn fn_name(` line in `kmain.mx`) turned up candidates in all five, e.g. `README.md`'s `on_key`/`open_launcher`/`acct_init`/`can_write` citations and `docs/fs-design.md`'s `fs_create`/`fs_ensure_layout`/`fs_populate_bin`/`fs_read_file`/`fs_remove`/`ata_write`. Many of these will be false positives the same way `docs/accounts.md`'s `fs_create_full`/`fs_set_meta` citations were (the naive check compares against a function's own `fn` line, but plenty of citations correctly point at a body line or call site instead) — each one needs the same direct read-the-actual-source verification used in the two 2026-08-28 passes above, not the naive script alone. `README.md` is the highest-value next target (it's what a new reader sees first). Found 2026-08-28. Done 2026-08-29 (README.md only, per the item's own recommendation to start there — `docs/memory-map.md`, `docs/fs-design.md`, `docs/programs.md`, and `docs/networking.md` are still unaudited by this method and split out as a follow-up below): read every citation's cited line directly against current source rather than trusting the naive `fn`-line diff. Confirmed real drift, same +4 pattern found in the 2026-08-27/28 passes over a different line range: `on_key`'s F1-F4/F5 dispatch block (`kmain.mx:3503`-`3508` -> `3507`-`3512`), `open_launcher` (`kmain.mx:3362` -> `3366`, both of its two citations), `acct_init` (`kmain.mx:2900` -> `2904`), `login_default`/`cwd_init` (`kmain.mx:2906`/`2912` -> `2910`/`2916`), `can_write` (`kmain.mx:2974` -> `2978`), the boot-banner `print_string` call (`kmain.mx:3599` -> `3603`), the `run_script(1)` call site in the ISO-path paragraph (`kmain.mx:3608` -> `3612` — the other `run_script` citation, `kmain.mx:884`, points at the function's own `fn` line and was already correct), and the `usb_boot_init()` call site (`kmain.mx:3616` -> `3620`). Confirmed several citations were already correct and needed no change: `draw_prompt` (`kmain.mx:709`-`727`), `put_cell_at` (`kmain.mx:505`-`517`), every `net/hardware.mx`/`net/hci_usb.mx`/`net/audio.mx`/`net/settings.mx` citation in the PCI/USB/audio bullet, and every `build.py:` citation in the Windows-only ISO note. Re-ran the repo's link-resolution check across `README.md` + all `docs/*.md`: 0 broken links. Doc-only change, no kernel/build.py logic touched.

## Doc quality (found 2026-09-17, not yet done)
- [x] `docs/architecture.md`'s Vex paragraph claimed "there's no network stack
  behind it, a fact its own 'about' page states" — both halves were wrong.
  Found 2026-09-17: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure change (re-read
  `BACKLOG.md` in full to confirm — matches every prior daily pass's
  finding), and the usual dead-code `fn`-call-site grep across
  `kmain.mx`+`net/*.mx` turned up nothing new (every currently-unused
  function is already flagged in an existing entry), so this pass read the
  Files/Vex app code (`kmain.mx:2765`-`2825`) end to end looking for a fresh
  gap. MORT OS has a real, extensively-documented network stack (`mortnet`,
  vendored into `net/`, see `docs/networking.md` — written 2026-07-28,
  *before* this Vex paragraph was added on 2026-08-17, so the contradiction
  was avoidable at the time) — it's a server (`net`/`httpd`), not a client,
  which is the real reason Vex can't load a page, not the absence of any
  stack at all. Also traced the citation itself: `kmain.mx:2789`-`2790` (the
  "there is no network stack here yet" text) falls inside `vex_page_home`
  (`kmain.mx:2782`-`2791`), not `vex_page_about` (`kmain.mx:2793`-`2800`) as
  the doc said — the "about" page was the wrong page from the start. While
  reading both pages in full for the rewrite, found a second, previously
  undocumented drift: `vex_page_about`'s own hint line, "Switch apps any
  time with F1 / F2 / F3" (`kmain.mx:2799`), predates the F4 Settings app —
  the same missing-4th-app pattern already fixed once in README's app list
  (2026-07-30 entry above), just never caught in this string. Done
  2026-09-17: rewrote `docs/architecture.md`'s Vex paragraph to state
  mortnet is real but server-only, correctly attribute the stale text to
  the home page, and note the F1/F2/F3 drift, all re-cited. Also fixed the
  misleading source comment directly above `vex_page_home`
  (`kmain.mx:2780`-`2781`) — comment-only, kept it at exactly two lines so
  no citation below it (there are hundreds, across every doc) drifted;
  verified `wc -l kmain.mx` is still 3629 lines before and after. Did not
  touch either on-screen string itself (`draw_text_abs` calls are visible
  kernel behavior, not comments — out of scope without a QEMU boot to
  confirm a corrected string still fits); added both as follow-up items
  below. Re-ran the citation-range check (0 out of range) and
  link-resolution check (0 broken) across `README.md` + all of `docs/*.md`.

## Code follow-ups (found 2026-09-17, need a local QEMU boot test)
- [x] `vex_page_home` (`kmain.mx:2782`-`2791`) prints "This page is a local
  tribute rendered by MORT OS -- there is no network stack here yet, so it
  can't load real websites" (`kmain.mx:2789`-`2790`) — stale since mortnet
  shipped (`net/`, documented in `docs/networking.md`). MORT OS does have a
  network stack; it's just server-only (`net`/`httpd`), with no HTTP client
  for a browser to use. A human with a local QEMU boot could reword this to
  something like "...MORT OS's network stack only serves a page (`net` +
  `httpd`), it can't fetch one, so this can't load real websites" — needs a
  boot test to confirm the new line(s) still fit the window's text budget.
  Found 2026-09-17 while fixing `docs/architecture.md`'s Vex paragraph.
  OBSOLETE 2026-11-10: the entire Vex app is gone — `vex_page_home` has 0
  grep hits in current source. Deleted along with the rest of the old GUI
  in the Borehole rewrite (see entry below).
- [x] `vex_page_about` (`kmain.mx:2793`-`2800`) has the hint line "Switch
  apps any time with F1 / F2 / F3" (`kmain.mx:2799`), which predates the F4
  Settings app (`g_app == 3`) — same class of miscount as the already-fixed
  README app list (2026-07-30 entry above) and `g_overlay`/`g_settings_view`
  stale-comment findings, just in an on-screen string this time. A human
  with a local QEMU boot could change it to "F1 / F2 / F3 / F4" (or name
  Settings) and confirm it still fits the line. Found 2026-09-17 while
  fixing `docs/architecture.md`'s Vex paragraph. OBSOLETE 2026-11-10: same
  as the `vex_page_home` item above — `vex_page_about` has 0 grep hits in
  current source.

## Code follow-ups (found 2026-08-24, all need a local QEMU boot test)
- [ ] `fs_create` (`kmain.mx:1587`) is confirmed dead code (see the doc-quality item above) — a human could `git rm` it, i.e. delete the function, since nothing calls it and MortFS v2's real creation path is `fs_create_full`. Low risk (removing an uncalled function changes no behavior) but still needs a local build to confirm nothing else in the translation unit references it in a way a text grep missed, and a QEMU boot to confirm `write`/`mkdir`/login still work exactly as before. Found 2026-08-25.

- [ ] `rmdir` (`kmain.mx:2235`-`2257`) removes a directory with no permission check whatsoever — it verifies the path resolves, that it's a directory, and that it's empty, then frees the slot. `rm` on a *file* does check (`can_write`, `kmain.mx:2334`-`2338`), and creating an entry inside a directory checks the parent (`fs_create_full`, `kmain.mx:1540`-`1544`), so this looks like an oversight rather than a decision: as uid 1 you cannot create a file in a root-owned `0755` directory, but you can `rmdir` that directory once it's empty. A human could add the `can_write(fs_uid(r), fs_mode(r))` guard to match `rm`'s. Found 2026-08-24 while writing `docs/accounts.md`.
- [ ] The `r` and `x` mode bits are stored, printed by `ls` (`kmain.mx:2201`-`2204`), settable with `chmod`, and never read by anything: `cat` (`kmain.mx:2258`-`2277`) and `exec_file` (`kmain.mx:1892`-`1920`) both act on any entry they can resolve. Only the write bits are live, via `can_write` (`kmain.mx:2974`-`2982`). A code decision for a human — either enforce them (a `can_read`/`can_exec` pair alongside `can_write`, which needs a boot test since `run_script`, `fs_populate_bin` and the `$PATH` fallthrough `try_exec_path` `kmain.mx:2056` all read/exec files during boot as varying uids) or leave them decorative. Documented as-is in `docs/accounts.md` either way. Found 2026-08-24.
- [ ] `passwd` (`kmain.mx:2457`-`2470`) updates `g_acct_hash` in RAM only, so a changed password lasts until reboot — the printed message says so (`password updated (this session)`), and `g_acct_*`'s own declaration comment already calls the table in-memory "persistence comes later" (`kmain.mx:26`). MortFS v2 has directories and an `/etc` seeded at boot (`fs_ensure_layout`, `kmain.mx:1613`-`1621`), so an `/etc/passwd`-style file that `acct_init` reads and `passwd` writes is now actually possible. A real feature for a human, not a doc fix. Found 2026-08-24 while writing `docs/accounts.md`.

## Doc quality (found 2026-08-29, not yet done)
- [x] The README.md citation-drift audit (2026-08-29, see the "did not cover README.md..." item above) only covered `README.md`; `docs/memory-map.md`, `docs/fs-design.md`, `docs/programs.md`, and `docs/networking.md` are still unaudited by the direct read-the-actual-source method (a naive `fn`-line diff flagged candidates in all of them, e.g. `docs/fs-design.md`'s `fs_create`/`fs_ensure_layout`/`fs_populate_bin`/`fs_read_file`/`fs_remove`/`ata_write`, but as with `docs/accounts.md`'s false positives, each candidate needs to be checked against the actual cited line, not assumed stale). Same technique as the four prior passes: for each `` `file:line` `` citation, read that exact line and confirm it matches what the doc claims is there. Done 2026-08-30: audited every `kmain.mx:` citation in the four named docs by reading the exact cited line(s) against current source, not just range-checking. Found and fixed real drift in three of them (`docs/networking.md`'s only `kmain.mx:` citation — the `net`/`httpd` dispatch block — needed the same fix; its `net/*.mx:` citations were already verified by the 2026-08-26 pass and were not re-touched). Root cause, now pinned exactly: the 2026-08-25 pass that marked `fs_create` dead code (see the "Code follow-ups" item below) expanded its one-line comment into a 5-line one (`kmain.mx:1586`-`1590`), net +4 lines — every citation to code *below* that point (roughly `kmain.mx:1587` onward in the old numbering) drifted +4 in every doc not re-audited since; every citation *above* it (`fs_init`, `fs_create_full`, `heap_init`, the VGA/framebuffer helpers, the `MortFS v2` metadata accessors, etc.) was already exactly correct and needed no change — confirming again that a blanket offset is not safe to assume and each citation needs its own check (e.g. `docs/memory-map.md`'s own `exec_enter`/`exec_file` range citation on the "program load base" row was already correct while its "Notes" section's separate `exec_enter` citation two paragraphs down was not, in the same file). Fixed: `docs/memory-map.md` — `SECBUF`/`FILEBUF` usage-site line lists, the whole syscall-mailbox row group (number/arg0/return-value/entry-address/input-buffer addresses and every read/write site), `exec_enter`'s Notes-section citation, and the 120-char input cap line. `docs/fs-design.md` — `fs_read_file`, `fs_remove`, `fs_create`, `fs_ensure_layout`, `fs_populate_bin`, and both quotes of the `bad filesystem` message line. `docs/programs.md` — the `0x00A00000` load-address comment, `exec_file`/`exec_enter`'s cited ranges and the `exec` dispatch line (aligned to the same dispatch-condition-line convention `docs/shell.md` already uses), the mailbox field-table comment, `on_syscall()`'s range, and all four per-syscall body ranges. `docs/networking.md` — the `net`/`httpd` dispatch range. Re-ran the citation-range check (377 citations, 0 out of range) and the link check (48 links, 0 broken) across `README.md` + all of `docs/*.md`. Doc-only change, no kernel/build.py logic touched.

## Doc quality (found 2026-08-31, not yet done)
- [x] `docs/hardware.md`, `docs/settings.md`, and `docs/testing.md` were the only three docs never covered by the 2026-08-27 through 2026-08-30 citation-drift audit passes (those covered `shell.md`, `architecture.md`, `accounts.md`, `README.md`, `memory-map.md`, `fs-design.md`, `programs.md`, `networking.md`). Found 2026-08-31 while looking for fresh doc gaps — every remaining unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test change. Done 2026-08-31: read every `` `file:line` `` citation in all three docs directly against the cited source line (not just range-checking) — `net/hardware.mx`, `net/hci_usb.mx`, `net/audio.mx`, `net/rtl8139.mx`, and every cited `net/settings.mx` line for `docs/hardware.md`/`docs/settings.md`; `test.py`, `test_gfx.py`, and `kmain.mx` for `docs/testing.md`. `docs/settings.md` (56 citations checked) had zero drift — every one matched exactly, including several multi-line function ranges. Found and fixed two real issues in the other two: (1) `docs/hardware.md`'s USB enumeration section named a queue-head *variable* `g_usb_qh` that does not exist anywhere in the source (confirmed by grep across every `.mx` file) — the real identifiers at that citation (`net/hci_usb.mx:28`-`30`) are the functions `usb_qh()` and `usb_td()`; fixed the doc to name the real functions. (2) `docs/testing.md`'s `test_gfx.py` section said `draw_topbar()` is "called from `switch_app()` at `kmain.mx:2841`" — line 2841 is a blank line; `switch_app()` itself starts at `kmain.mx:2843` and its `draw_topbar();` call is at `kmain.mx:2845` — fixed the citation to `2845`, the actual call site. Re-ran the citation-range check (0 out of range) and the link-resolution check (0 broken) across `README.md` + all of `docs/*.md`. Doc-only change, no kernel/build.py logic touched.

## Doc quality (found 2026-09-01, not yet done)
- [x] `docs/shell.md`'s `reboot`/`restart` and `shutdown`/`poweroff` rows named the functions that implement them (`reboot`, `kmain.mx:1024`; `poweroff`, `kmain.mx:3245`) but never said *how* either one actually reaches the hardware — no other doc covers it either. Found 2026-09-01: every remaining unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test change (confirmed by re-reading BACKLOG.md in full), and a fresh audit of `boot.s`/`idt.s`/`linker.ld`/`test_fs.py`/`test_exec.py` citations against `docs/architecture.md`/`docs/memory-map.md`/`docs/testing.md` (the boot-assembly and non-kmain.mx test-harness surface not explicitly named in any prior citation-drift pass) turned up zero drift — all citations there were already exact. Read `reboot()` (`kmain.mx:1024`-`1029`) and `poweroff()` (`kmain.mx:3245`-`3263`) in full instead. Done 2026-09-01: expanded both rows in `docs/shell.md` with the real mechanism, cited: `reboot` pulses the 8042 keyboard controller's reset line (`outb(0x64, 0xFE)`, `kmain.mx:1025`) then falls into a `hlt` loop (`kmain.mx:1026`-`1028`) in case the pulse doesn't land immediately; `poweroff` prints its message, then writes three emulator-specific ACPI shutdown values in sequence — `outw(0x604, 0x2000)`, `outw(0xB004, 0x2000)`, `outw(0x4004, 0x3400)` (`kmain.mx:3256`-`3258`, labeled QEMU/Bochs/VirtualBox in source's own comment, in that port order) — before falling into a `cli`+`hlt` loop (`kmain.mx:3259`-`3262`) for bare metal, where none of those ports do anything. Comment/doc-only change, no kernel logic touched. Re-checked every citation in the edited rows against current source line-by-line.

## Doc quality (found 2026-09-02, not yet done)
- [x] `docs/settings.md`'s Personalization section said the accent color "also colors the selected sidebar row" as its one example of the setting reaching outside the Settings window, but undersold how global `g_accent` actually is: every app's window title bar is painted by the same `window_title()` helper (`kmain.mx:476`-`479`), called by Terminal (`kmain.mx:493`/`2830`), Files (`kmain.mx:2696`), Vex (`kmain.mx:2803`), and Settings itself (`net/settings.mx:442`, plus the dynamic `"settings - connecting..."` title at `net/settings.mx:539`) — none of that was mentioned anywhere in the docs (grepped `window_title` across `README.md`/`docs/*.md`: zero hits before this pass). Found 2026-09-02: every other unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test change (re-read BACKLOG.md, then re-verified a sample of already-audited citations across `docs/shell.md`/`docs/testing.md`/`docs/programs.md` — `run_command`/`expand_vars`/`fs_guard`/`run_command_impl`'s range, `draw_tab`/`draw_topbar`/`switch_app`'s call site, `pstart.s`/`prog.ld`/`build_program`/`_program_sources` — all still exact, no new drift), so this pass looked for genuinely undocumented behavior instead by tracing `g_accent`'s full call-site list (`grep -n g_accent kmain.mx net/*.mx`). Done 2026-09-02: added a paragraph after the existing sidebar-row sentence in `docs/settings.md`'s Personalization section explaining `g_accent` recolors every app's title bar on its next draw, with all five call sites cited. Verified every new `file:line` citation against current source and re-ran the citation-range check (0 out of range) and link-resolution check (0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-03, not yet done)
- [x] `docs/architecture.md`'s execution-model section named `on_key()` as the entry point for "the terminal/shell scancode-to-ASCII path" but never said what that path actually covers — found 2026-09-03 while looking for fresh doc gaps (every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test change, re-confirmed by re-reading BACKLOG.md in full). Read `scancode_to_ascii` (`kmain.mx:606`-`641`) in full and grepped its call sites (`grep -n "scancode_to_ascii\|ch != 0" kmain.mx`): a hand-built table covering only the letter keys, the digit row with shifted symbols, space, and 11 punctuation keys, `return 0` for anything else (Tab, Caps Lock, function keys, numpad, media keys) — and all four call sites (`on_key` for the main prompt, `kread_line` for `su`/`passwd`/masked input, the program `read-line` syscall's `read_line`, and `lock_on_key` for the lock screen) silently drop a `0` result rather than inserting a character. Also confirmed there is no Caps Lock state anywhere in the source — only a tracked Shift flag. Done 2026-09-03: added a grounded paragraph to `docs/architecture.md`'s execution-model section (after the four-interrupt-source bullet list) covering the table's real coverage and all four call sites, each cited to the exact `scancode_to_ascii` call line and, where the doc claims the drop behavior, the following `ch != 0` line. Comment/doc-only change, no kernel logic touched. Verified every new citation by reading the exact cited line against current source, not just range-checking. Doc-only change, no kernel logic touched.

## Doc quality (found 2026-09-04, not yet done)
- [x] `docs/shell.md`'s `memtest` row said it "Runs a RAM test", but `memtest` (`kmain.mx:971`-`1021`) doesn't touch physical RAM integrity at all — it's a smoke test for the `kmalloc`/`kfree` heap allocator (allocate two blocks, verify writes don't collide, free+reuse to check first-fit, free both to check coalescing, print PASS/FAIL). Found 2026-09-04: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test change (re-read BACKLOG.md in full to confirm), so this pass grepped every top-level `fn` in `kmain.mx`+`net/*.mx` for zero-hit names in `README.md`/`docs/*.md` (same technique that previously found `fs_create`/`draw_tab`/`font_data.mxinc`/`net/dns.mx`) and `kmalloc`/`kfree` came back essentially undocumented — only `docs/memory-map.md`'s heap-base row named `kmalloc` in passing, nothing described the allocator itself. Read `heap_init`/`kmalloc`/`kfree`/`heap_used` in full (`kmain.mx:1031`-`1131`) and confirmed by grep across every `.mx` file that `kmalloc`/`kfree` have exactly one caller pair in the whole codebase — `memtest` — and `heap_used` (`kmain.mx:1121`-`1131`) has zero callers anywhere, not even wired into `mem` (which sums the multiboot memory map instead). Also traced `kfree`'s coalescing loop line-by-line and confirmed it only merges forward into following free blocks, never backward into a preceding one — a real, verifiable fragmentation gap, not speculation. Done 2026-09-04: fixed the misleading `memtest` row in `docs/shell.md` to describe what it actually tests, and added a new "The kernel heap allocator" section to `docs/memory-map.md` covering the block-header format, `kmalloc`'s first-fit/split/grow behavior, `kfree`'s forward-only coalescing (and the fragmentation gap that leaves), `heap_used`'s dead-caller status, and that the allocator itself is unused outside its own smoke test — cross-linked both directions. Comment/doc-only change, no kernel logic touched. Verified every new `file:line` citation against current source (script-checked, 0 out of range) and every markdown link across `README.md` + all of `docs/*.md` resolves (0 broken).

## Doc quality (found 2026-09-07, not yet done)
- [x] The four standalone test scripts' own docstrings all told a reader to invoke them as `python kernel/test.py`, `python kernel/test_fs.py`, `python kernel/test_exec.py`, `python kernel/test_gfx.py` — a `kernel/` prefix left over from an earlier, non-flat repo layout, the same bug class already fixed once in `mkfs.py`'s docstring (2026-08-20 entry above) but missed in these four files. Found 2026-09-07: every unchecked backlog item was still an explicitly out-of-scope code/build.py-behavior/QEMU-test change (re-read BACKLOG.md in full to confirm), and the usual dead-code grep (checking every top-level `fn` in `kmain.mx`+`net/*.mx` for zero call sites) turned up nothing new — every currently-unused function is already flagged in an existing backlog entry. So this pass grepped the whole tree for lingering `kernel/` path references instead (the same search that originally caught the `mkfs.py` docstring and `kmain.mx:1751`'s hard-coded `bad filesystem` message) and found five live ones: `test.py:8`-`9`, `test_fs.py:6`, `test_exec.py:7`, and `test_gfx.py:6` (all confirmed at the repo root, not under any `kernel/` directory — `ls` shows no such directory exists), plus `build.py:60`'s comment claiming ISO tooling is "cached once under kernel/tools/" when `TOOLS = os.path.join(HERE, "tools")` (`build.py:61`, `HERE` = repo root, confirmed by the `tools/` entry in `.gitignore`) resolves to `tools/` at the repo root. Cross-checked that `README.md`/`docs/testing.md` already give the correct `python test.py`/`python test_fs.py`/etc. invocations (no doc was stale, only the scripts' own docstrings), so a reader copy-pasting straight from the source file — the one place `mkfs.py`'s docstring bug had already shown does happen — was the actual risk. Done 2026-09-07: fixed all five stale `kernel/` references, comment/docstring-only, no argparse or runtime behavior touched (verified: `ast.parse` on all five edited files still succeeds, and the diff is confined to comment/docstring lines). Re-ran the citation-range check across `README.md` + all of `docs/*.md`: 0 out of range (this pass added no new citations, so this is a no-drift confirmation, not new coverage).

## Doc quality (found 2026-09-14, not yet done)
- [x] `docs/architecture.md`'s "desktop / window manager" section named `g_overlay` only in passing ("F12 opens the power menu as a modal overlay... overlays intercept the keyboard ahead of app routing") without ever describing the overlay mechanism itself — found 2026-09-14: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm — matches every prior daily pass's finding), so this pass grepped every top-level `fn` in `kmain.mx`+`net/*.mx` for zero-doc-hits (the same technique that previously found `fs_create`/`draw_tab`/`font_data.mxinc`/`net/dns.mx`/`heap_used`/the unused `net/*.mx` verify functions) and, seeing nothing new there, read the session/power-overlay code (`kmain.mx:3092`-`3493`) in full instead, since it had real depth but only a one-clause mention. Found the same stale-field-comment bug class already fixed once for `g_settings_view` (2026-08-13): `g_overlay`'s own comment (`kmain.mx:56`) said "0 none, 1 power menu, 2 lock, 3 sleep" — missing the 4th value, `4` (the home launcher, `F5`), added after the comment was last written and confirmed live by `open_launcher()` (`kmain.mx:3372`) and `overlay_on_key`'s dispatch (`kmain.mx:3485`). Fixed the comment (comment-only). Also traced and documented two genuine, previously-undocumented behaviors: (1) the four overlays don't dismiss the same way — only the power menu's Esc-cancel path restores a saved 260x200 pixel snapshot (`save_box`/`restore_box`, `kmain.mx:3096`-`3124`), while unlocking, sleep-wake, and the launcher's Esc/Enter-an-app branches all call `restore_desktop()` (`kmain.mx:3163`-`3168`) for a full repaint instead — not a bug, since the lock/sleep/launcher screens each paint over the entire framebuffer themselves, so the saved 260x200 box would be too small to undo any of them; (2) the lock screen has no cancel key at all (`lock_on_key`, `kmain.mx:3449`-`3480`, checks only Enter/Backspace/Shift/character keys — Esc silently no-ops via `scancode_to_ascii`'s `0`-for-unmapped fallthrough), unlike the power menu and launcher, which both close on Esc. Added a new "The overlay state machine" subsection to `docs/architecture.md` covering all of this, cited. Comment/doc-only change, no kernel logic touched. Verified every new `file:line` citation by reading the exact cited line(s) against current source and re-ran the citation-range check (0 out of range) and link-resolution check (0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-15, not yet done)
- [x] `docs/networking.md`'s DHCP coverage never traced what happens to the subnet mask, router, and DNS server options `net`'s own DHCP DISCOVER explicitly asks for. Found 2026-09-15: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm — matches every prior daily pass's finding), so this pass read `net/dhcp.mx` end to end looking for a behavior gap in code not yet exhausted by citation-drift or dead-code-grep passes. Found that `dhcp_build_discover`'s option 55 (parameter request list, `net/dhcp.mx:54`-`56`) asks the server for the subnet mask (option 1), router (option 3), and DNS server (option 6) alongside the address — but `dhcp_find_option`, the only function that can read an option value back out of an OFFER/ACK (`net/dhcp.mx:76`-`95`), has exactly two call sites in the entire repo (confirmed by grep): `dhcp_msg_type` (`net/dhcp.mx:99`, option 53) and one direct call in `net_dhcp` for option 54, the server id (`net/netapp.mx:90`). Options 1/3/6 are never looked up anywhere, and there is no `g_gateway`/`g_netmask`/`g_dns`-style variable anywhere in `kmain.mx`+`net/*.mx` (grepped) — only `g_our_ip` for the leased address itself. Done 2026-09-15: added this to the DHCP row in `docs/networking.md`'s layer table and a new "DHCP asks for a gateway and DNS server, then discards them" subsection under "What `net` and `httpd` actually do", cross-linked to the existing `net/dns.mx` dead-code row as the concrete reason a wired-up DNS resolver would still have no server address to query. Doc-only change, no kernel/net logic touched. Re-ran the citation-range check (474 citations, 0 out of range) and link-resolution check (53 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-16, not yet done)
- [x] `docs/accounts.md` already documented that `fs_ensure_layout`/`fs_populate_bin` leave the standard directories and reparented `*.bin` programs root-owned on a fresh disk, but never traced the sharper, more user-facing case: the seeded `hello.txt` itself. Found 2026-09-16: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm — matches every prior daily pass's finding), and the usual dead-code `fn`-call-site grep across `kmain.mx`+`net/*.mx` turned up nothing new, so this pass read `mkfs.py`'s `make()` (already documented as writing uid 0/mode `0644` into every entry, `mkfs.py:120`-`123`) together with `fs_populate_bin` (`kmain.mx:1641`-`1662`) looking for a concrete, traceable consequence. Found one: `fs_populate_bin` only reparents names ending in `.bin` (`ends_with_bin`, `kmain.mx:1628`-`1636`), so `hello.txt` — seeded by `ensure_disk()` (`build.py:341`-`365`) on every fresh disk image — is never reparented or re-owned; it stays at the filesystem root, owned by root, mode `0644`. Traced `can_write(uid, mode)` (`kmain.mx:2978`-`2986`) for that against the default `mortuex` session (`g_uid=1`, per "Login is automatic"): neither the root case nor the owner case applies, and `0644` has no other-write bit, so the check fails. Confirmed the concrete effect by reading `write`'s and `rm`'s `can_write` call sites (`kmain.mx:2300`, `kmain.mx:2338`): `cat hello.txt`/`exec hello.bin` both work (read/exec are never checked, already documented), but `write hello.txt <text>` and `rm hello.txt` print `permission denied` for the default user until `su root`. Contrasted with self-created files, which `fs_create_full` stamps with the creator's own `g_uid` (`kmain.mx:1578`) and are therefore always writable by their creator. Done 2026-09-16: added a new "The seeded `hello.txt` belongs to root, not to you" subsection to `docs/accounts.md` between "Login is automatic" and "Where the current user shows up", cited as above. Doc-only change, no kernel/build.py logic touched. Verified every new `file:line` citation by reading the exact cited line(s) against current source and re-ran the citation-range check and link-resolution check across `README.md` + all of `docs/*.md`: 0 out of range, 0 broken.

## Doc quality (found 2026-09-18, not yet done)
- [x] `docs/accounts.md`'s "What is not checked" section already listed three specific gaps (read bits, execute bits, `rmdir`) but never named the much larger, more foundational one underneath all of them: path *traversal* is never permission-checked at all, only ever the final path component. Found 2026-09-18: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm — matches every prior daily pass's finding), and the usual dead-code `fn`-call-site grep across `kmain.mx`+`net/*.mx` turned up nothing new beyond what's already flagged, so this pass read `fs_resolve` (`kmain.mx:1367`-`1421`) and `fs_parent_of` (`kmain.mx:1448`-`1490`) in full, tracing exactly what runs inside the per-component path-walk loop. Found that `fs_resolve`'s loop is a bare `fs_find_in` name lookup (`kmain.mx:1400`) with no call to `can_write`, `dir_mode`, or anything permission-related anywhere in it — and that `fs_resolve` is the *only* path-resolution function in the kernel: `cd` (`kmain.mx:2157`), `ls <path>` (`kmain.mx:2178`), `rmdir` (`kmain.mx:2241`), and, through the thin `fs_find` wrapper (`kmain.mx:1494`-`1500`), `cat`/`write`/`rm`/`run`/`exec` all call it directly on the full path typed; `fs_parent_of` (used by `write`'s create path and `fs_mkdir`, `kmain.mx:1597`-`1607`) resolves everything but the leaf the same unchecked way, via its own nested `fs_resolve` call at `kmain.mx:1480`. Confirmed the concrete consequence: the "parent directory" row in `docs/accounts.md`'s existing enforcement table is narrower than it reads — it fires once, on the immediate parent of the thing being created, never on any directory higher up the path — so a `0700` root-owned directory is still fully walkable by any user (`cd` into it, `ls` it, `cat`/`run` anything inside, however deep), and `mkdir a/b/c/newdir` only ever checks write permission on `c`, never on `a` or `b`. Done 2026-09-18: added this as a new lead bullet in `docs/accounts.md`'s "What is not checked" section, cited to all of the above. Doc-only change, no kernel logic touched. Re-ran the citation-range check (491 citations, 0 out of range) and link-resolution check (54 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-19, not yet done)
- [x] `docs/architecture.md`'s Files-app paragraph said the list view "renders
  each in-use file's name and byte count", but the filter it's describing
  (`files_draw`'s `used`-flag check, `kmain.mx:2712`) has nothing to do with
  MortFS v2's `type`/`parent` fields — the list is not files, it's every
  used table slot, files and directories together, flattened across the
  whole tree. Found 2026-09-19: every unchecked backlog item was still an
  explicitly out-of-scope code/build.py/QEMU-test/repo-structure change
  (re-read `BACKLOG.md` in full to confirm — matches every prior daily
  pass's finding), and the usual dead-code `fn`-call-site grep across
  `kmain.mx`+`net/*.mx` turned up nothing new beyond what's already
  flagged, so this pass read the Files app (`kmain.mx:2669`-`2778`) end to
  end against its own doc section, the one place in `docs/architecture.md`
  not yet re-verified line-by-line against source this way. Confirmed:
  `files_draw`'s loop condition (`kmain.mx:2712`) checks only the v1
  `used` flag (byte offset 24), never `fs_type` (`kmain.mx:1269`) or
  `fs_parent` (`kmain.mx:1270`), so directories (`/bin`/`/etc`/`/home`/
  `/var`, seeded by `fs_ensure_layout`, `kmain.mx:1617`-`1625`) show up
  with no visual distinction from files, and every entry at every nesting
  level is shown in one flat list — a `.bin` program `fs_populate_bin`
  (`kmain.mx:1641`-`1662`) reparented into `/bin` still appears next to
  root-level entries, with no path shown. Traced what happens if you
  actually select a directory and press Enter: `files_open`
  (`kmain.mx:2750`-`2758`) has no type check either, so it switches to the
  content view and calls `fs_read_file` on the directory entry;
  `fs_read_file` (`kmain.mx:1666`-`1682`) returns `0` immediately whenever
  the stored `size_bytes` is `0` (`kmain.mx:1668`-`1671`), and every
  directory's is, since `fs_create_full` never gives a `typ == 1` entry a
  data extent (`kmain.mx:1561`-`1564`) and nothing ever appends to one —
  so the content view shows an empty page under the directory's name, not
  an error and not real contents. There is no way to browse into a
  subdirectory from the Files app at all; only the shell's `cd`/
  `ls <path>` actually walk the tree. Done 2026-09-19: rewrote the Files
  paragraph in `docs/architecture.md` with the above, cited, and
  cross-linked to `docs/shell.md` for the real directory-navigation
  commands. Doc-only change, no kernel logic touched. Re-ran the
  citation-range check and link-resolution check across `README.md` +
  all of `docs/*.md`: 0 out of range, 0 broken.

## Doc quality (found 2026-09-20, not yet done)
- [x] `docs/hardware.md`'s PC speaker section claimed "All three are no-ops
  when `g_speaker_enabled` is `false`" for `speaker_start`/`speaker_stop`/
  `speaker_test` together, but that's only true for two of them. Found
  2026-09-20: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure change (re-read
  `BACKLOG.md` in full to confirm — matches every prior daily pass's
  finding), and a fresh sweep of every top-level `fn` in `kmain.mx`+
  `net/*.mx` for zero-call-site names (the same technique that previously
  found `fs_create`/`draw_tab`/`font_data.mxinc`/`net/dns.mx`/`heap_used`/
  the unused `net/*.mx` verify functions) turned up nothing new — the only
  two candidates it flagged, `on_exception`/`on_tick`, are called from
  `idt.s` (assembly), not `.mx`, so the `.mx`-only grep missed their real
  call sites; both are already documented as live. So this pass re-read
  `net/hardware.mx` end to end instead, the one hardware file whose
  citations had been range-checked but not verified line-by-line against
  its own claims. Read `speaker_start`/`speaker_stop`/`speaker_test`
  (`net/hardware.mx:37`-`58`) and found `speaker_stop()`
  (`net/hardware.mx:47`-`50`) has no `g_speaker_enabled` check at all —
  only `speaker_start` (`net/hardware.mx:38`) and `speaker_test`
  (`net/hardware.mx:53`) check the flag. Traced why this is correct
  behavior, not a bug: the Settings speaker toggle
  (`net/settings.mx:530`) calls `speaker_stop()` unconditionally when
  switching the speaker *off*, specifically so a currently-playing tone
  is silenced immediately rather than left running — if `speaker_stop`
  itself no-op'd on the flag, turning the speaker off mid-tone would do
  nothing audible until the tone's own busy-wait finished. Also noted the
  concrete UI consequence: pressing "Test" (`net/settings.mx:531`) while
  disabled produces no tone and no message — a silent no-op with no
  feedback that the keypress registered. Done 2026-09-20: rewrote the
  PC-speaker paragraph in `docs/hardware.md` with the accurate per-function
  breakdown, cited. Doc-only change, no kernel logic touched. Re-ran the
  citation-range check (0 out of range) and link-resolution check (55
  links, 0 broken) across `README.md` + all of `docs/*.md`.

## Code follow-ups (found 2026-09-19, needs a local QEMU boot test)
- [x] The Files app (`kmain.mx:2695`-`2778`) lists MortFS's whole file
  table flattened, with no way to browse into a subdirectory and no
  visual distinction between files and directories (see the doc-quality
  item above for the full trace). A human with a local QEMU boot could
  give it real directory navigation — filter `files_draw`'s loop by
  `fs_parent(i) == g_files_cwd` instead of just `used`, add a "cwd" state
  field, mark rows with `fs_type`, and make Enter on a directory descend
  into it instead of calling `fs_read_file` — mirroring what the shell's
  `cd` already does. Needs a boot test to confirm the new list still fits
  the window and Up/Down/Enter/Esc still behave correctly at each nesting
  level. Found 2026-09-19 while documenting the current flat-listing
  behavior. OBSOLETE 2026-11-10: that Files app (`files_draw`) is gone —
  0 grep hits in current source. Borehole's Objects scene (`ui_scan_dir`/
  `ui_compose_objects`, `ui/borehole.mx`) replaced it and already does
  real directory navigation (per `docs/architecture.md`'s "Objects"
  paragraph), so the underlying ask is also already satisfied, not just
  moot. See the Borehole-rewrite entry below.

## Code follow-ups (found 2026-09-04, needs a local QEMU boot test)
- [ ] `heap_used()` (`kmain.mx:1121`-`1131`) is a fully-working, correctly-implemented function with zero callers — not even `mem` (`kmain.mx:2127`), which reports total RAM from the multiboot map but says nothing about heap usage. A human could wire it into `mem`'s output (e.g. an added "heap: X/Y KB used" line) or leave it as unused infrastructure alongside `kmalloc`/`kfree` themselves, which are also only ever exercised by `memtest`. Needs a QEMU boot to confirm the added output fits the existing print budget and doesn't break `mem`'s current callers/tests. Found 2026-09-04 while documenting the heap allocator in `docs/memory-map.md`.

## Doc quality (found 2026-09-05, not yet done)
- [x] `docs/networking.md`'s HTTP row and its "What `net` and `httpd` actually do" section described `http_is_get` as checking "for a `GET ` request line" without saying what happens to the rest of the request — found 2026-09-05 while looking for fresh doc gaps (every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test change, re-confirmed by re-reading BACKLOG.md in full). Read `net/http.mx` in full: `http_is_get` (`net/http.mx:82`-`87`) reads exactly the first 4 bytes of the request buffer and returns whether they spell `"GET "` — it never reads past byte 3, so the request path, query string, and every header (including `Host`) are completely ignored. Cross-checked the one call site in `net_httpd` (`net/netapp.mx:233`) and `net_page`/`http_build_response` (`net/netapp.mx:141`, `net/http.mx:63`-`79`): there is no branch anywhere that could return anything but the one fixed page with a `200 OK`, so a real client hitting `GET /nonexistent` or `GET /favicon.ico` gets the identical homepage back, not a 404. Done 2026-09-05: added this to both the HTTP table row and the `httpd` bullet in `docs/networking.md`, cited to the exact 4-byte comparison. Doc-only change, no kernel/net logic touched. Re-ran the citation-range check (0 out of range) and link-resolution check (0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-06, not yet done)
- [x] `docs/fs-design.md`'s "MortFS v2" note listed `mtime` alongside `type`/`parent`/`uid`/`mode` as if it were a live, read-back field, but it's write-only — found 2026-09-06 while looking for fresh doc gaps (every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test change or repo-structure change, re-confirmed by re-reading BACKLOG.md in full). Re-ran the "grep every `fn` for call-site count" technique from earlier passes (that previously found `fs_create`/`draw_tab`/`font_data.mxinc`/`net/dns.mx`/`heap_used`/the unused `net/*.mx` verify functions) across `kmain.mx` + `net/*.mx` together and it turned up one genuinely fresh, previously-undocumented case: `fs_mtime` (`kmain.mx:1273`) has zero callers anywhere in the source. Traced why: `fs_set_meta` (`kmain.mx:1286`-`1293`) stamps the field from `fs_now()`'s CMOS-RTC read (`kmain.mx:1276`-`1283`) only once, when `fs_create_full` creates the entry (the call at `kmain.mx:1578`); `write`'s existing-file branch (`kmain.mx:2294`-`2305`) falls straight through to `fs_append_line` (`kmain.mx:2317`) without ever calling `fs_set_meta` again, so the value is really a creation time, not a last-modified time despite its comment. And nothing reads it back: `ls` (`kmain.mx:2195`-`2214`) prints type/mode/name/size/uid but never a timestamp, and no `stat`/`touch`-style command exists. Done 2026-09-06: added a paragraph to `docs/fs-design.md`'s v2 note explaining both facts, cited. Doc-only change, no kernel logic touched. Re-ran the citation-range check (414 citations, 0 out of range) and link-resolution check (49 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-08, not yet done)
- [x] Neither `README.md`'s "Running programs" section nor `docs/programs.md`'s build-pipeline section documented a real gotcha in how program binaries reach the bootable disk. Found 2026-09-08: every unchecked backlog item was still an explicitly out-of-scope code/build.py-behavior/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm), and a fresh `fn`-call-site grep across `kmain.mx`+`net/*.mx` turned up nothing new (every currently-unused function is already flagged in an existing entry), so this pass read `build.py` end-to-end looking for undocumented mechanics instead. Traced `ensure_disk()` (`build.py:341`-`365`): it seeds every compiled `programs/*.mx` binary onto `build/disk.img` — but only the first time the image is created, since it `return`s immediately if the file already exists (`build.py:349`-`350`), which is true after the very first `run`/`window`/`disk`/`run-iso`. `prog()` (`build.py:331`-`338`) never touches `disk.img` at all — it only (re)writes loose `build/*.bin` files. So a reader who edits an existing `programs/*.mx` file (or adds a new one) and re-runs `python build.py prog`, expecting `exec <name>.bin` to pick up the change inside a running OS, gets the stale binary already on disk — silently, no error. Contrasted this with the kernel itself: `_run()` (`build.py:403`-`421`) calls `build()` on every `run`/`window`, so kernel-source edits always take effect on the next boot; only the disk image (and the program binaries baked onto it) is create-once. Done 2026-09-08: expanded `docs/programs.md`'s build-pipeline section with this, cited; added a short pointer + fix (`delete build/disk.img`) to README's "Running programs" section linking to it. Doc-only change, no kernel/build.py logic touched. Verified every new `file:line` citation against current source and re-ran the citation-range check (0 out of range) and link-resolution check, including the new `docs/programs.md#build-pipeline` anchor (0 broken), across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-09, not yet done)
- [x] `docs/architecture.md`'s "Execution model" section said "three interrupt sources drive all behavior after `sti`" but then listed four bullets (IRQ1 keyboard, IRQ0 timer, `int 0x80` syscall, CPU exceptions) — a leftover miscount from the 2026-08-27 pass that added the fourth (CPU exceptions) bullet without updating the intro sentence's count. Found 2026-09-09: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm — 20+ prior daily passes have already exhausted the citation-drift and dead-code-grep techniques on every doc), so this pass line-by-line re-verified `boot.s`'s and `idt.s`'s citations in `docs/architecture.md`'s Boot chain and Execution model sections against current source (all were already exact — no drift there) while reading both files in full for anything genuinely undocumented. Found one: `load_idt` (`idt.s:78`-`114`) fills all 224 IRQ-range IDT gates (vectors 32-255) with `default_isr` (`idt.s:157`-`162`, `idt.s:90`-`96`) *before* overwriting the three specific gates it actually uses (`idt.s:98`-`111`) — a catch-all EOI-and-`iret` stub with zero Mort-level handling, never mentioned in any doc (grepped `default_isr` across `README.md`+`docs/*.md`: zero hits before this pass). Traced why it can never actually run: `remap_pic`'s PIC mask (`0xFC` master, `idt.s:131`; `0xFF` slave, `idt.s:133`) enables only IRQ0/IRQ1 and masks the master's IRQ2 cascade line, so no other hardware IRQ can reach the CPU, and nothing in the source raises a software `int` in that range — it's dead-in-practice safety-net code, same class of finding as `draw_tab`/`fs_create`/`heap_used` but in assembly rather than Mort. Done 2026-09-09: fixed the "three"->"four" miscount and added a new paragraph after the CPU-exceptions bullet documenting `default_isr` and why it's unreachable, both cited. Comment/doc-only change, no kernel/assembly logic touched. Re-ran the citation-range check (422 citations, 0 out of range) and link-resolution check (50 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-10, not yet done)
- [x] `docs/networking.md`'s `httpd` coverage already documented that `net_httpd`'s inline TCP state machine tracks only one connection at a time, but never said what happens when a second connection is attempted, or what happens if a client doesn't close gracefully — both are genuine, previously-undocumented gaps in the same state machine. Found 2026-09-10: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm — matches every prior daily pass's finding), so this pass read `net/tcp.mx` and `net_httpd` (`net/netapp.mx:176`-`260`) in full looking for undocumented behavior in the one area (the TCP layer) not yet exhausted by citation-drift or dead-code-grep passes. Found that `TCP_RST` (`net/tcp.mx:18`) is defined but never sent (`httpd_xmit`, `net/netapp.mx:153`-`173`) or checked on receive (`net/netapp.mx:206`-`247`) anywhere in the source — confirmed by grep, the only hit is its own declaration. Traced the two consequences by reading `state`'s three assignments end to end (`net/netapp.mx:189`, `213`-`221`, `224`-`227`, `247`-`251` — no others exist in the function): (1) a second client's SYN arriving while `state != 0` doesn't match the accept branch (`state == 0` required) and falls into the `else` at `net/netapp.mx:222`, whose `sport == g_h_port` check fails for a different port, so the frame is silently dropped — no SYN/ACK and no RST, the second client just times out; (2) `state` only ever returns to 0 on a received `TCP_FIN` at the exact expected sequence number (`net/netapp.mx:247`), so a client that sends `TCP_RST` instead of closing gracefully (or whose closing `FIN` is lost) leaves the server stuck serving no further requests from any client until reboot — there is no timeout anywhere in the loop. Done 2026-09-10: added a `TCP_RST` sentence to the TCP row in the layer table and a new "httpd has no reset handling" subsection under the `httpd` bullet, both cited. Doc-only change, no kernel/net logic touched. Verified every new citation by reading the exact cited line against current source and re-ran the citation-range check (433 citations, 0 out of range) and link-resolution check (50 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-11, not yet done)
- [x] `docs/shell.md` documented `export`/`env`/`unset` and `$VAR` expansion but never traced what happens when you `export` one of the four names `env_get` treats as computed built-ins (`USER`, `HOME`, `PATH`, `PWD`) — a genuinely undocumented gotcha, not a rehash of prior dead-code findings. Found 2026-09-11: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm), and the networking stack's obvious remaining gaps (ARP-request dead code, checksum/pseudo-header logic, USB/audio init) were already documented by prior passes, so this pass read the shell's environment-variable plumbing end to end (`env_find`/`env_set`/`env_get`/`expand_vars`, `kmain.mx:1930`-`2017`, plus the `export`/`env`/`unset` command handlers, `kmain.mx:2366`-`2409`) looking for a behavior gap in code not yet exhausted. Found that `export` and `env_set` have no reserved-name check, but `env_get` (`kmain.mx:1963`-`1978`) tests `USER`/`PWD`/`PATH`/`HOME` with `streq` *before* ever consulting the custom table (`env_find`, `kmain.mx:1930`-`1940`) — traced three consequences by reading every caller of `env_get`: (1) `export PATH=/custom` (or `USER=`/`HOME=`/`PWD=`) stores into the 8-slot custom table and counts against its cap, but every read of `$PATH` or `env`'s `PATH=` line still returns the hardcoded `"/bin"` (`kmain.mx:1966`) — the exported value is never read back anywhere in the source (confirmed by reading every `env_get` call site); (2) `env` (`kmain.mx:2384`-`2395`) prints the built-ins, then loops over custom entries by name through the same `env_get`, so an exported `PATH` prints `PATH=/bin` a second time, identically, instead of showing what was exported; (3) `try_exec_path` (`kmain.mx:2060`-`2096`), which resolves unknown commands against `/bin/<name>` (hardcoded literal at `kmain.mx:2081` and `kmain.mx:2090`), never calls `env_get("PATH")` at all — the `PATH` variable and the shell's real command-lookup path are unconnected code. `unset` still works as an escape hatch since `env_find` only searches the custom table. Done 2026-09-11: added a new "`export`ing `USER`, `HOME`, `PATH`, or `PWD` is invisible" subsection to `docs/shell.md` under `$VAR` expansion, citing every claim above. Doc-only change, no kernel logic touched. Verified every new citation by reading the exact cited line(s) against current source and re-ran the citation-range check (446 citations, 0 out of range) and link-resolution check (50 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-12, not yet done)
- [x] `docs/networking.md`'s `net` bullet said "There is no fallback: if no OFFER arrives before the spin count runs out, `net` prints `DHCP: no response (timeout)`" — true as far as it goes, but it names only one of the two ways `net_dhcp` (`net/netapp.mx:46`-`121`) actually times out, and doesn't say the REQUEST is sent only once. Found 2026-09-12: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm — matches every prior daily pass's finding), and the obvious remaining network/shell gaps from recent passes (TCP_RST, PATH/env shadowing, unverified receive path) were already documented, so this pass read `net_dhcp` itself line-by-line instead of re-auditing citations. Traced `have_offer`/`requested` (`net/netapp.mx:73`-`74`) through the full 30,000,000-iteration spin loop (`net/netapp.mx:77`-`115`): a REQUEST is sent exactly once, guarded by `if have_offer && !requested` (`net/netapp.mx:108`-`113`), the first time an OFFER is seen; there is no code path that ever sends a second REQUEST, whether because the REQUEST itself is dropped or because the server's ACK never arrives. Since the loop has no separate "OFFER seen" exit — it only returns early on a matching ACK (`net/netapp.mx:94`-`104`) — a lost REQUEST or ACK falls all the way through to the same `spins < 30000000` exhaustion and the same `DHCP: no response (timeout)` message (`net/netapp.mx:118`) as if no OFFER had ever arrived, even though in that case the server did respond once. Done 2026-09-12: rewrote the bullet to describe the single-REQUEST behavior and both failure modes that share the one timeout message, citing the exact guard and spin-count lines. Doc-only change, no kernel/net logic touched. Re-ran the citation-range check (449 citations, 0 out of range) and link-resolution check (50 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-13, not yet done)
- [x] Neither `docs/settings.md`'s Clock section nor `docs/fs-design.md`'s `mtime` note mentioned a real gap in the CMOS-RTC reads both features depend on. Found 2026-09-13: every unchecked backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to confirm — matches every prior daily pass's finding), and the shell command table, environment-variable plumbing, TCP state machine, and DHCP timeout path were already covered by the last several passes, so this pass looked at the one remaining hardware-adjacent subsystem with its own doc section but no depth: the top-bar clock (`docs/settings.md`'s Clock section only described the two display toggles, not the read itself). Read `draw_clock()` and `rtc_reg()` in full (`kmain.mx:3031`-`3090`) and grepped for every RTC access in the tree: exactly two call sites share `rtc_reg()` (`draw_clock()`, `kmain.mx:3059`-`3063`, and `fs_now()`, `kmain.mx:1276`-`1283`, which stamps MortFS file-creation `mtime`), and neither — nor anything else in the kernel — ever reads CMOS register `0x0A` (confirmed by grep across every `.mx`/`.s` file: zero hits). That register is where an MC146818-compatible RTC (the class of chip this hardware presents) exposes its Update-In-Progress flag; the documented-safe read pattern for such a chip polls that flag (or reads twice and compares) before trusting the seconds/minutes/hours registers, since the chip holds them mid-update for a stretch roughly once a second. This kernel does neither, so a read landing in that window can return a torn value in whichever field is mid-update. Done 2026-09-13: added a "The RTC reads are unguarded against the chip's own update cycle" subsection to `docs/settings.md`'s Clock section (the fuller writeup, since that's where `draw_clock()` is otherwise documented) and a shorter cross-linked note to `docs/fs-design.md`'s `mtime` paragraph (since `fs_now()` shares the exact same gap). Comment/doc-only change, no kernel logic touched. Verified both new citation ranges against current source and re-ran the citation-range check (0 out of range) and link-resolution check, including the two new cross-links between `settings.md` and `fs-design.md` (0 broken), across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-21, not yet done)
- [x] `docs/settings.md`'s Storage and Diagnostics pages display "Heap
  used"/"Heap allocated" fields, and Diagnostics' own subtitle calls itself
  "Live kernel health and resource counters" (`net/settings.mx:320`), but
  neither doc said what those two fields actually compute or whether they
  ever move. Found 2026-09-21: every unchecked backlog item was still an
  explicitly out-of-scope code/build.py/QEMU-test/repo-structure change
  (re-read `BACKLOG.md` in full to confirm — matches every prior daily
  pass's finding), and the usual dead-code `fn`-call-site grep across
  `kmain.mx`+`net/*.mx` turned up nothing new beyond what's already
  flagged (only `on_tick`/`on_exception`, already-known false positives
  since `idt.s` calls them), so this pass read `net/settings.mx`'s
  Storage/Diagnostics sections (`:227-236`, `:319-331`) end to end looking
  for a fresh gap in code not yet exhausted. Found that both "Heap used"
  (`net/settings.mx:233-234`) and "Heap allocated"
  (`net/settings.mx:325-326`) compute `(g_heap_brk - g_heap_base) / 1024`
  directly — not `heap_used()` (`kmain.mx:1121-1131`, already documented as
  dead code with zero callers) — and `g_heap_brk` is a high-water mark that
  `kfree` never lowers. Traced the exact byte math since `memtest`
  (`kmain.mx:971-1021`) is the only caller of `kmalloc`/`kfree` anywhere in
  the kernel (already documented in `docs/memory-map.md`): its two
  allocations round up to 112 and 208 bytes (`kmain.mx:980-981`, `1066`),
  bumping `g_heap_brk` by exactly 320 bytes the first time `memtest` ever
  runs; its closing `kfree` calls (`kmain.mx:1003-1004`) forward-coalesce
  that back into one free block that every later `memtest` run reuses
  exactly (traced the first-fit split/exact-fit addresses match run to
  run), so `g_heap_brk` never grows past that first 320 bytes. `320 / 1024`
  is `0` under integer division, so both fields read `0 KiB` before
  `memtest` has ever run and still `0 KiB` after — static in this kernel's
  own practice regardless of the "live" label. Done 2026-09-21: added a new
  bullet to `docs/memory-map.md`'s heap-allocator section with the full
  trace, and cross-linked it from `docs/settings.md`'s existing
  not-quite-live-data paragraph (now "Three rows" instead of "Two").
  Doc-only change, no kernel logic touched. Verified every new
  `file:line` citation by reading the exact cited line(s) against current
  source and the new `docs/memory-map.md` anchor link resolves; re-ran the
  citation-range check (508 citations, 0 out of range) and link-resolution
  check (57 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-22, not yet done)
- [x] `docs/shell.md`'s "Line editing" section was one paragraph that only
  named `g_history` and cited where Up/Down decode the `0xE0`
  extended-scancode prefix — it never said how recall, storage, or the
  ring-buffer wraparound actually work, and one of its two citations had
  drifted. Found 2026-09-22: every unchecked backlog item was still an
  explicitly out-of-scope code/build.py/QEMU-test/repo-structure change
  (re-read `BACKLOG.md` in full to confirm — matches every prior daily
  pass's finding), so this pass cross-checked every `fn`-defined function
  in `kmain.mx`+`net/*.mx` against every doc's text (322 functions,
  case-sensitive name search) to find fresh territory; nearly all the
  misses were small accessor/helper functions (e.g. `arp_oper`,
  `str_copy`, `num_to_str`) not worth individual doc entries, but
  `history_up`/`history_down` stood out — the two functions that back the
  paragraph's own "recalled with Up/Down arrows" claim were never cited or
  explained anywhere. Read `hist_slot`/`hist_store`/`history_up`/
  `history_down` in full (`kmain.mx:752`-`802`) plus their two call sites
  in the keyboard handler (Enter's store-on-submit at `kmain.mx:3551`-
  `3556`, the character-typed reset at `kmain.mx:3580`-`3583`, and the
  extended-scancode dispatch at `kmain.mx:3524`-`3536`). Two concrete
  findings: (1) the doc's `kmain.mx:3520` citation for the `0xE0` prefix
  check had drifted — that line is now the middle of the unrelated
  `g_app == 2` dispatch block a few lines above; the actual `if sc == 224`
  check is `kmain.mx:3524`. (2) `kmain.mx:729`'s own section-header comment
  said "ring of 8 x 40-byte slots", but both `hist_slot`
  (`kmain.mx:752`-`755`) and `hist_store` (`kmain.mx:757`-`761`) index
  slots with `idx * 80`, matching `g_history`'s declaration comment at
  `kmain.mx:71` ("8 slots x 80 bytes") — confirmed the buffer's actual
  string-literal length is exactly `640` bytes (`8 * 80`) by reading it
  with a script; the "40-byte" comment was stale, not the code. Fixed the
  comment in place (comment-only, no behavior change). Done 2026-09-22:
  rewrote `docs/shell.md`'s "Line editing" section with the real
  mechanism, cited: only non-empty lines are stored and nothing
  de-duplicates (`hist_store`, `kmain.mx:757`-`761`, gated by
  `kmain.mx:3553`-`3554`); storage always writes slot `g_hist_n % 8`
  (`kmain.mx:21`), so past 8 commands each new one silently overwrites the
  oldest surviving slot; `g_hist_nav` (`kmain.mx:22`) is `0` for the live
  line or `k` for the `k`-th most recent recalled command; `history_up`
  (`kmain.mx:785`-`792`) caps recall at `min(g_hist_n, 8)`; `history_down`
  (`kmain.mx:794`-`802`) clears to blank at `1` or below, including
  repeated presses on an already-blank live line; and typing any character
  silently resets `g_hist_nav` to `0` (`kmain.mx:3583`), so editing a
  recalled command and pressing Enter stores it as a new entry rather than
  editing history in place. Doc/comment-only change, no kernel logic
  touched. Verified every citation (old and new) by reading the exact
  cited line(s) against current source with a script, then re-ran the
  citation-range check (514 citations, 0 out of range) and link-resolution
  check (57 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-23, not yet done)
- [x] `docs/architecture.md`'s overlay-state-machine section documented the
  power menu, lock screen, and sleep screen's text-mode fallbacks (each has
  a shell command and a real `if !g_gfx` guard) but never covered the home
  launcher's entry points at all. Found 2026-09-23: every unchecked backlog
  item was still an explicitly out-of-scope code/build.py/QEMU-test/
  repo-structure change (re-read `BACKLOG.md` in full to confirm — matches
  every prior daily pass's finding; `git log` also showed zero non-doc
  commits since the 2026-09-22 pass, so no source had changed to re-audit),
  so this pass grepped every top-level `fn` in `kmain.mx`+`net/*.mx` for
  names absent from every doc (same technique as the 2026-09-22 pass) and,
  seeing only small accessors among the new hits, read the launcher code
  (`kmain.mx:3286-3417`) end to end instead, since `docs/architecture.md`
  only ever named `open_launcher`/`draw_launcher` in passing. Found that
  `open_launcher()`'s own `if !g_gfx { return; }` guard (`kmain.mx:3367-3369`)
  is dead code: its only two call sites are the `F5` dispatch
  (`kmain.mx:3512`) and the boot-time greet call (`kmain.mx:3623`), and both
  are already nested inside their own `if g_gfx` block (`kmain.mx:3507`,
  `3622`) one level up — confirmed by grep, those are the function's only
  two callers anywhere in the source. This is the opposite of
  `open_power_menu()`/`open_lock()`/`open_sleep()`'s identical-looking
  guards, which *are* reachable, because each of those three also has a
  shell-command call site (`power`/`lock`/`sleep`, `kmain.mx:2557`/`2565`/
  `2569`) with no `g_gfx` check upstream — confirmed there's no equivalent
  `home`/`launcher` shell command by grepping every `streq(cmd, "...")`
  dispatch in `run_command_impl` for one. Done 2026-09-23: added a new
  paragraph to `docs/architecture.md`'s overlay-state-machine section
  contrasting the launcher's single, already-gated `F5` entry point against
  power/lock/sleep's shell-reachable ones, cited as above. Doc-only change,
  no kernel logic touched. Verified every new `file:line` citation by
  reading the exact cited line(s) against current source and re-ran the
  citation-range check (0 out of range) and link-resolution check (0
  broken) across `README.md` + all of `docs/*.md`.

## Code follow-ups (found 2026-09-23, needs a local QEMU boot test)
- [x] `open_launcher()`'s `if !g_gfx { return; }` guard (`kmain.mx:3367-3369`)
  is confirmed dead code (see the doc-quality item above) — a human could
  delete it, since both of `open_launcher()`'s call sites are already
  behind their own `g_gfx` check one level up. Low risk (removing an
  unreachable branch changes no behavior) but still needs a local build to
  confirm nothing else in the translation unit calls `open_launcher()` in a
  way a text grep missed, and a QEMU boot to confirm `F5` and the boot-time
  greet still open the launcher exactly as before. Found 2026-09-23.
  OBSOLETE 2026-11-10: `open_launcher` itself is gone (0 grep hits) — the
  whole function, dead guard included, was deleted in the Borehole rewrite
  (see entry below).

## Doc quality (found 2026-09-24, not yet done)
- [x] `docs/programs.md`'s "Running one" section documented how `exec_file`
  loads and jumps into a program but never said what happens to `main`'s
  own `int` return value. Found 2026-09-24: every unchecked backlog item
  was still an explicitly out-of-scope code/build.py/QEMU-test/
  repo-structure change (re-read `BACKLOG.md` in full to confirm — matches
  every prior daily pass's finding, and `git log` showed no non-doc
  commits at all in the visible history), and the usual dead-code
  `fn`-call-site grep across `kmain.mx`+`net/*.mx`
  turned up nothing new beyond what's already flagged, so this pass looked
  at the `programs/` build target itself (`pstart.s`/`prog.ld`), the one
  small surface not yet mined function-by-function the way `kmain.mx` and
  `net/*.mx` have been. Read `_pstart` (`programs/pstart.s:6`-`8`) —
  `call mort_main` then a bare `ret`, no register handling — alongside
  `exec_enter` (`kmain.mx:1890`-`1892`, an indirect `call *0x009F0010`) and
  `exec_file` (`kmain.mx:1896`-`1924`, whose body ends immediately after
  the `exec_enter();` call). Under the cdecl convention the Mort compiler
  targets, `main`'s `int` result is left in `eax` after `ret`, and nothing
  on the kernel side ever reads it — confirmed by grep across
  `kmain.mx`/`net/*.mx` for `eax`/`$?`/`exit_code`: zero hits outside
  `pstart.s` itself, and no exit-code concept anywhere in
  `run_command_impl`. All three example programs always `return 0`
  (`programs/hello.mx:16`, `programs/count.mx:17`, `programs/ask.mx:30`),
  so this has no visible effect today, but a program that tries to signal
  failure via a nonzero return has no way to make that reach the shell.
  Done 2026-09-24: added a paragraph to `docs/programs.md`'s "Running one"
  section documenting this, cited as above. Doc-only change, no kernel
  logic touched. Verified every citation by reading the exact cited
  line(s) against current source and re-ran the citation-range check (0
  out of range) and link-resolution check (0 broken) across `README.md` +
  all of `docs/*.md`.

## Doc quality (found 2026-09-25, not yet done)
- [x] `docs/shell.md`'s `help` row said `help` "Prints the five command-group
  summary lines shown below" — miscounted and incomplete. Found 2026-09-25:
  every unchecked backlog item was still an explicitly out-of-scope
  code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in
  full to confirm — matches every prior daily pass's finding; `git log`
  and a `git rev-parse` check also showed the local `main` branch had
  drifted behind a detached, already-pushed commit from the 2026-09-24
  pass — reconciled by fast-forwarding, no actual lost work, `origin/main`
  already had it), and the usual dead-code `fn`-call-site grep across
  `kmain.mx`+`net/*.mx` turned up nothing new beyond already-known false
  positives (`on_tick`/`on_exception`, called from `idt.s`). So this pass
  cross-checked the full `run_command_impl` `streq`/`starts_with` dispatch
  chain (`kmain.mx:2104`-`2606`) against `docs/shell.md`'s command table —
  confirmed the table itself lists every real command including `mods` —
  and then read the `help` command's own literal output (`kmain.mx:2108`-
  `2121`) against the doc's description of it, the one row describing
  output rather than dispatching to it. Found two things: (1) `help`
  prints exactly six `feed()`+`print_string` lines, not five — one bare,
  unlabeled list of command names (`"help clear about echo uptime crash
  readme mem"`, `kmain.mx:2110`) followed by five lines each prefixed with
  a labeled group (`files:`/`net:`/`power:`/`users:`/`env:`,
  `kmain.mx:2112`-`2120`); (2) `mods` (`kmain.mx:2131`, `945`), a real,
  already-documented command, appears in none of those six lines — a user
  who only ever reads `help`'s own output has no way to discover it
  exists, same "the summary text doesn't list a real command" class of
  gap as the already-fixed `docs/architecture.md` "three interrupt
  sources" miscount (2026-09-09 entry above), just self-inflicted by this
  doc's own row rather than by the kernel's help text (the kernel's `help`
  text is what's incomplete; this fix only corrects the *doc's*
  description of that fact, since rewording `help`'s own printed string is
  a kernel-behavior change needing a QEMU boot to confirm it still fits
  the print budget — flagged as a follow-up below). Done 2026-09-25:
  rewrote the `help` row in `docs/shell.md` to state the real six-line
  structure and name the `mods` gap explicitly, cited to the exact lines
  above. Doc-only change, no kernel logic touched. Verified both new
  citations by reading the exact cited lines against current source, and
  re-ran the citation-range check (529 citations, 0 out of range) and
  link-resolution check (58 links, 0 broken) across `README.md` + all of
  `docs/*.md`.

## Code follow-ups (found 2026-09-25, needs a local QEMU boot test)
- [ ] `help`'s own printed text (`kmain.mx:2108`-`2121`) never mentions
  `mods` in any of its six lines, unlike every other real shell command
  (see the doc-quality item above for the full trace: `readme`/`mem` are
  named in the bare first line, but `mods` — right next to them in the
  dispatch chain, `kmain.mx:2131` — was left out, plausibly just missed
  when that line was last edited). A human could add `mods` to the bare
  first line (`kmain.mx:2110`) or its own line; needs a QEMU boot to
  confirm the edited line still fits the fixed-width text console. Found
  2026-09-25 while auditing `help`'s output against `docs/shell.md`.

## Doc quality (found 2026-09-26, not yet done)
- [x] `docs/architecture.md`'s execution-model paragraph already traced all
  four text-entry call sites of `scancode_to_ascii` (`on_key`, `kread_line`,
  `read_line`, `lock_on_key`) but never said what happens when one of them
  receives an arrow key, a two-byte `0xE0`-prefixed sequence its own table
  isn't built to parse. Found 2026-09-26: every unchecked backlog item was
  still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure
  change (re-read `BACKLOG.md` in full to confirm — matches every prior
  daily pass's finding), and the usual dead-code `fn`-call-site grep across
  `kmain.mx`+`net/*.mx` turned up nothing new beyond already-known false
  positives, so this pass grepped every `sc == 224` site in `kmain.mx` (the
  `0xE0` extended-scancode prefix) to see which functions handle it and
  which don't. Found a real split: the desktop's list/menu contexts —
  `files_on_key` (`kmain.mx:2766`), `launcher_on_key` (`kmain.mx:3377`),
  `power_on_key` (`kmain.mx:3422`), the shell prompt's own history recall
  (`kmain.mx:3524`, already documented in `docs/shell.md`'s Line editing
  section), and Settings' sidebar/search (`net/settings.mx:608`,
  `:611`-`613`) — all explicitly check for the prefix and act on the raw
  scancodes `72`/`75`/`77`/`80` (Up/Left/Right/Down) that follow it. The
  three plain text-entry line readers do not: `kread_line` and `read_line`
  drop the prefix only incidentally, since `224` fails their own
  `sc < 128` gate (`kmain.mx:2959`, `kmain.mx:1841`) before ever reaching
  `scancode_to_ascii`; `lock_on_key` drops it explicitly
  (`kmain.mx:3452`). Confirmed by reading `scancode_to_ascii`
  (`kmain.mx:606`-`638`) that the arrow key's second byte also maps to `0`
  there regardless — none of `72`/`75`/`77`/`80` fall inside any of its
  mapped ranges — so the net effect in all three readers is a harmless,
  silent no-op: no digit inserted, no cursor moves, no history recalled.
  Done 2026-09-26: added this as a new paragraph in `docs/architecture.md`
  right after the existing four-call-site paragraph, cited as above.
  Doc-only change, no kernel logic touched. Verified every new
  `file:line` citation by reading the exact cited line(s) against current
  source, and ran a citation-range + link-resolution check across
  `README.md` + all of `docs/*.md`: 538 citations, 0 out of range; 59
  links, 0 broken.

## Doc quality (found 2026-09-27, not yet done)
- [x] `docs/hardware.md`'s AC'97 bullet already said `ac97_fill_tone`/
  `ac97_test_tone` generate "one square wave" into a 1024-stereo-frame
  buffer, but never stated the wave's actual pitch or the buffer's actual
  duration, even though both are plain arithmetic on constants already
  sitting in the source. Found 2026-09-27: every unchecked backlog item
  was still an explicitly out-of-scope code/build.py/QEMU-test/
  repo-structure change (re-read `BACKLOG.md` in full to confirm — matches
  every prior daily pass's finding), and the usual `fn`-call-site-zero-hits
  grep across `kmain.mx`+`net/*.mx` turned up nothing new beyond
  already-known accessor/helper false positives, so this pass read
  `net/audio.mx` end to end (69 lines, the shortest file with a dedicated
  doc section not yet mined this way) looking for a fact computable from
  its own constants but never stated. Found it in `ac97_fill_tone`
  (`net/audio.mx:43`-`54`): the polarity flip every 27 frames
  (`net/audio.mx:52`) at the 48000 Hz rate `ac97_init` programs
  (`net/audio.mx:27`) makes the tone a square wave at
  `48000 / (2 * 27)` ≈ 889 Hz, and the 1024-frame buffer holds only
  `1024 / 48000` ≈ 21 ms of audio. Also confirmed `ac97_test_tone()`
  (`net/audio.mx:56`-`68`) starts the DMA and returns immediately, with no
  wait for playback to finish, unlike `speaker_test()`'s busy-wait
  (already documented one section above in the same doc) — so pressing
  Settings' "Test" plays a roughly 21 ms blip, not a sustained tone. Done
  2026-09-27: added this to `docs/hardware.md`'s AC'97 bullet, cited as
  above. Doc-only change, no kernel logic touched. Re-ran the
  citation-range check (777 citations, 0 out of range) and link-resolution
  check (59 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-09-29, not yet done)
- [x] `docs/architecture.md`'s execution-model section described IRQ0
  (`on_tick()`) as doing only one thing — bumping `g_ticks` for `uptime` —
  but it does a second, undocumented thing in graphics mode: redraw the
  top-bar clock once a second on its own. Found 2026-09-29: every unchecked
  backlog item was still an explicitly out-of-scope code/build.py/QEMU-test/
  repo-structure change (re-read `BACKLOG.md` in full to confirm — matches
  every prior daily pass's finding; also reconciled the environment's
  detached-`HEAD`/stale-local-`main` state left over from the 2026-09-27
  pass by fast-forwarding `main` to `origin/main`, no lost work), so this
  pass read `on_tick()` (`kmain.mx:2617`-`2624`) end to end looking for
  behavior not yet mined by prior citation-drift or dead-code-grep passes.
  Found: `on_tick()` calls `draw_clock()` every 100th tick when `g_gfx` is
  true (`kmain.mx:2619`-`2622`), so the clock advances continuously with no
  user action needed — not previously stated anywhere (`docs/settings.md`'s
  existing Clock section documents *what* `draw_clock()` draws and its RTC
  read, but not what calls it or how often). Traced two more facts while
  grounding this: `draw_clock()` no-ops whenever an overlay is open
  (`g_overlay != 0`, `kmain.mx:3056`-`3058`), so the once-a-second tick can
  never paint over a full-screen power/lock/sleep/launcher screen; and
  `restore_desktop()`'s own explicit `draw_clock()` call
  (`kmain.mx:3163`-`3168`) is redundant in the common case, since it runs
  right after `switch_app(g_app)`, whose `draw_topbar()`
  (`kmain.mx:2843`-`2845`) already redraws the clock unconditionally —
  harmless (same 108x24 region repainted twice), just previously-unnoticed
  duplication. Done 2026-09-29: expanded the IRQ0 bullet in
  `docs/architecture.md`'s execution-model section with all of the above,
  cross-linked to `docs/settings.md`. Doc-only change, no kernel logic
  touched. Verified every new `file:line` citation by reading the exact
  cited line(s) against current source and ran a citation-range +
  link-resolution check across `README.md` + all of `docs/*.md`: 544
  citations checked, 0 out of range; 60 links checked, 0 broken.

## Doc quality (found 2026-09-29, not yet done)
- [x] `restore_desktop()` (`kmain.mx:3163`-`3168`) calls `draw_clock()`
  right after `switch_app(g_app)`, but `switch_app()`'s own `draw_topbar()`
  (`kmain.mx:2843`-`2845`) already redraws the clock unconditionally — the
  explicit call is a redundant second repaint of the same 108x24 region
  every time an overlay closes. Harmless today (just a wasted draw), but a
  human with a local QEMU boot could drop the redundant `draw_clock()` line
  from `restore_desktop()` and confirm the clock still updates correctly on
  every overlay-close path (unlock, sleep-wake, launcher Esc/Enter-an-app).
  Found 2026-09-29 while documenting `on_tick()`'s clock-refresh behavior in
  `docs/architecture.md`. OBSOLETE 2026-11-10: this `restore_desktop()`/
  `switch_app()`/`draw_clock()` are all gone from `kmain.mx` (0 grep hits
  for any of the three) — deleted with the rest of the old GUI in the
  Borehole rewrite (see entry below). Note there is a *different*,
  same-named `restore_desktop()` now in `ui/borehole.mx:1836`, unrelated to
  this item's finding (it doesn't call `draw_clock` at all) — see the new
  dead-code finding about that function below.

## Doc quality (found 2026-09-30, not yet done)
- [x] `docs/architecture.md`'s overlay-state-machine section already traced
  the power menu's Esc-cancel restore (`save_box`/`restore_box`) and every
  other overlay's `restore_desktop()` exit, but never covered what happens
  when you select "Lock" or "Sleep" *from inside* the power menu itself —
  a third transition path neither restore mechanism handles. Found
  2026-09-30: reconciled a detached-`HEAD`/stale-local-`main` state at the
  start of this pass (five unpushed commits from the 2026-09-29 run sitting
  on a detached `HEAD`, already present on `origin/main` — fast-forwarded
  local `main` to match, same reconciliation this backlog has needed on at
  least two prior passes, 2026-09-25 and 2026-09-29). Then confirmed every
  unchecked backlog item was still an explicitly out-of-scope
  code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in
  full), and a fresh `fn`-call-site-vs-every-doc name search across
  `kmain.mx`+`net/*.mx` (322 functions checked) turned up `power_activate`
  among 73 unmentioned names — nearly all small accessors not worth their
  own entry, same as prior passes, but `power_activate` looked worth
  reading since the power *menu* itself (`draw_power_menu`,
  `kmain.mx:3137`-`3147`) was already documented while what happens on
  Enter was not. Read `power_activate()` (`kmain.mx:3412`-`3417`) and
  `power_on_key()`'s Enter branch (`kmain.mx:3443`-`3446`) in full: selecting
  "Lock" or "Sleep" (`sel == 0`/`1`) calls `open_lock()`/`open_sleep()`
  directly, running neither `restore_box()` nor `restore_desktop()` first —
  the `g_boxsave` snapshot `open_power_menu()` took on `F12` is simply
  abandoned, exactly as `power_activate()`'s own comment already says
  (`kmain.mx:3413`). Traced why this is harmless (both screens repaint the
  whole framebuffer themselves, and the next `open_power_menu()` overwrites
  `g_boxsave` wholesale before anything could read the stale copy) and a
  second, previously-undocumented consequence: since `F12` is reachable from
  any app (`kmain.mx:3502`-`3504`) but the `lock`/`sleep` shell commands need
  the Terminal app focused, the power menu is the *only* graphical route to
  the lock/sleep screens from Files, Vex, or Settings. Also confirmed
  "Restart"/"Shut down" (`sel == 2`/`3`) need no restore logic at all, since
  `reboot()` (`kmain.mx:1024`-`1029`) and `poweroff()`
  (`kmain.mx:3245`-`3263`) both end in an infinite `hlt` loop with no `iret`
  — control never returns to `power_activate()`. Done 2026-09-30: added a
  new paragraph to `docs/architecture.md`'s overlay-state-machine section,
  right after the existing box-save/restore-desktop contrast, covering all
  of the above, cited. Doc-only change, no kernel logic touched. Verified
  every new `file:line` citation by reading the exact cited line(s) against
  current source, and ran a citation-range + link-resolution check across
  `README.md` + all of `docs/*.md`: 546 citations checked, 0 out of range;
  72 links checked, 0 broken.

## Doc quality (found 2026-10-01, not yet done)
- [x] Every remaining unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure change (re-read
  `BACKLOG.md` in full to confirm — matches every prior daily pass's
  finding), and a fresh `fn`-call-site-vs-every-doc name search across
  `kmain.mx`+`net/*.mx` turned up nothing not already covered by an
  existing entry or already-known small-accessor false positives, so this
  pass read the graphics bring-up path (`fb_init`, `kmain.mx:340-355`) end
  to end against the fixed-pixel desktop it enables, since `docs/
  architecture.md`'s desktop section described *what* each app draws but
  never the coordinate system itself. Found a real, previously-undocumented
  gap: `fb_init()` only validates the multiboot framebuffer's pixel format
  (`bpp == 32 && kind == 1`) before setting `g_gfx = true` — it never checks
  that `g_fb_w`/`g_fb_h` are large enough for the desktop actually drawn on
  top, which is almost entirely hardcoded pixel geometry, not derived from
  the real framebuffer size: `draw_desktop()`'s window frame is a literal
  `fill_rect(180, 160, 664, 456, ...)` (`kmain.mx:492`, x:180-844,
  y:160-616), and `window_title()`/`clear_window()`
  (`kmain.mx:476-479`/`482-484`) are equally absolute — only the top bar
  itself tracks `g_fb_w` (`kmain.mx:468`, `470-471`). Traced why this works
  today anyway: the only bootloader that ever supplies a linear framebuffer,
  Limine on the ISO path, honors the exact `1024x768` mode the multiboot
  header requests (`boot.s:28-29`) — confirmed not just by inference but by
  `test_gfx.py`'s own direct assertion of that resolution
  (`test_gfx.py:105`). Confirmed the failure mode is real, not
  hypothetical, by reading `fill_rect`/`put_pixel`
  (`kmain.mx:357-358`/`362-373`): both compute every pixel address from
  `g_fb_pitch` with no width/height bound anywhere, so a hypothetical
  smaller (but still 32-bpp direct-RGB) mode would pass `fb_init`'s two
  checks and then silently spill fixed-geometry writes into the next
  scanline instead of being clipped or rejected. Done 2026-10-01: added a
  new paragraph to `docs/architecture.md`'s desktop/window-manager section
  (right after the existing `g_app`/`switch_app` paragraph, before "The
  overlay state machine") with the full trace, and a shorter cross-linked
  bullet to `docs/memory-map.md`'s Notes section pointing at it, since that
  table's own framebuffer row already calls the base address "dynamic"
  without this caveat. Doc-only change, no kernel/boot.s logic touched.
  Verified every new `file:line` citation by reading the exact cited
  line(s) against current source, confirmed the new `architecture.md`
  anchor link resolves, and ran a citation-range + link-resolution check
  across `README.md` + all of `docs/*.md`: 560 citations checked, 0 out of
  range.

## Doc quality (found 2026-10-02, not yet done)
- [x] `docs/shell.md` documented every command's own behavior in detail but
  never explained what `run_command_impl`'s returned `bool` actually
  controls, even though its own `clear` row and the "a command opened an
  overlay" comment it quotes (from `docs/architecture.md`) both depend on
  it. Found 2026-10-02: every unchecked backlog item was still an
  explicitly out-of-scope code/build.py/QEMU-test/repo-structure change
  (re-read `BACKLOG.md` in full to confirm — matches every prior daily
  pass's finding; `git log` showed no non-doc commits since the 2026-10-01
  pass), and the usual `fn`-call-site-vs-every-doc name search across
  `kmain.mx`+`net/*.mx` turned up nothing beyond already-known small-
  accessor false positives, so this pass read `on_key`'s Enter handler
  (`kmain.mx:3551`-`3568`) end to end against `run_command_impl`
  (`kmain.mx:2104`-`2606`), the one control-flow link between the command
  table and the terminal's redraw behavior that no prior pass had traced.
  Found a genuinely surprising, previously-undocumented fact: of
  `run_command_impl`'s roughly 45 dispatch branches, exactly one returns
  `true` (`return true;` occurs once in the whole function, confirmed by
  grep: `kmain.mx:2588`, inside `clear`) — every other branch, including
  every error path, `exec`, `run`, `su`/`sudo` failures, and even the
  unreachable lines after `reboot`/`poweroff`'s `hlt` loops, returns
  `false`. The returned `bool` isn't a general success/failure signal; its
  only real effect is suppressing the post-command `feed()`
  (`kmain.mx:3561`-`3563`) specifically for `clear`, since `clear_screen()`
  already blanked the console and reset `g_row` to `0` itself
  (`kmain.mx:2586`-`2587`) — an unconditional `feed()` right after would
  scroll the freshly blanked screen and misplace the next prompt at row 1.
  Also traced the separate `g_overlay != 0` early-return
  (`kmain.mx:3558`-`3560`) that skips `feed()`/redraw entirely for
  `power`/`lock`/`sleep` in graphics mode, and confirmed it's independent
  of the `bool` (checked first, before the `cleared` branch even runs).
  Done 2026-10-02: added a new "After Enter: feed, redraw, or leave it
  alone" section to `docs/shell.md` right before `$VAR` expansion, covering
  both branches, cited as above. Doc-only change, no kernel logic touched.
  Verified every new `file:line` citation by reading the exact cited
  line(s) against current source, and ran a citation-range check (0 out of
  range) and link-resolution check (0 broken) across `README.md` + all of
  `docs/*.md`.

## Doc quality (found 2026-10-03, not yet done)
- [x] `docs/networking.md`'s "Unverified receive path" section documented
  that the stack checksum-verifies nothing it receives, but never covered
  the mirror-image gap on the send side: none of the buffers the outbound
  path copies through are ever bound-checked either. Found 2026-10-03:
  reconciled a detached-`HEAD`/stale-local-`main` state at the start of
  this pass (two unpushed commits from the 2026-10-01/02 runs sitting on a
  detached `HEAD`, already present on `origin/main` by the time this pass
  fetched — fast-forwarded local `main` to match, same reconciliation
  prior passes have needed, e.g. 2026-09-25/29/30). Then confirmed every
  unchecked backlog item was still an explicitly out-of-scope
  code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in
  full), and a fresh `fn`-call-site-vs-every-doc name search across
  `kmain.mx`+`net/*.mx` (322 functions checked) turned up `net_send` among
  70 unmentioned names — most were small accessors already known to be
  false positives from prior passes, but `net_send` stood out since
  `rtl_transmit` (the actual NIC-level transmit) was already documented
  while the wrapper every real caller actually goes through was not. Read
  `net_send` (`net/netapp.mx:17`-`24`), `httpd_xmit`
  (`net/netapp.mx:153`-`168`), `http_build_response`/`http_strlen`/
  `http_strcopy` (`net/http.mx:9`-`79`), and the three fixed-size buffers
  they write into — `g_net_tx`/`g_net_resp` (`net/netapp.mx:12`/`14`, 1024
  bytes each) and `g_rtl_txbuf` (`net/rtl8139.mx:27`, 2048 bytes) — and
  confirmed none of them take or check a destination size anywhere in the
  chain; only a NUL terminator ends `http_strcopy`'s copy, and both
  `httpd_xmit`'s and `net_send`'s own copy loops write exactly the byte
  count they're given with no bound. Computed the actual margin by reading
  `net_page`'s HTML literal directly (626 bytes, unescaping its `\"`
  sequences) plus `http_build_response`'s fixed header text (102 bytes):
  today's one real response is 728 bytes, landing at byte 781 of
  `g_net_tx`'s 1024 — about 242 bytes of incidental headroom that nothing
  in the code actually enforces. Done 2026-10-03: added a new "The send
  path has no size bound either" section to `docs/networking.md` right
  after "Unverified receive path", with a cross-link from the HTTP table
  row. Doc-only change, no kernel/net logic touched. Verified every new
  `file:line` citation by reading the exact cited line(s) against current
  source, and ran a citation-range check (576 citations, 0 out of range)
  and link-resolution check (61 links, 0 broken) across `README.md` + all
  of `docs/*.md`.

## Doc quality (found 2026-10-04, not yet done)
- [x] `docs/shell.md`'s `mkdir` row only ever listed two possible errors
  (`parent directory does not exist`, `already exists`), but `fs_mkdir`
  (`kmain.mx:1597`-`1607`) overloads its `64` failure return across five
  different causes. Found 2026-10-04: every unchecked backlog item was
  still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure
  change (re-read `BACKLOG.md` in full to confirm — matches every prior
  daily pass's finding), and a fresh `fn`-call-site-vs-every-doc name
  search across `kmain.mx`+`net/*.mx` (322 functions) turned up only
  already-known small-accessor false positives, so this pass read the
  filesystem creation path end to end instead, since `fs_mkdir`/
  `fs_dir_empty`/`fs_ensure_dir` (surfaced by that same search) had not
  been traced line-by-line before. Found a real, reproducible bug in the
  shell's error reporting, not just a doc gap: `fs_mkdir` returns `64` both
  when `fs_parent_of` says the parent is genuinely missing
  (`kmain.mx:1600`-`1602`) *and* whenever it hands a resolved parent to
  `fs_create_full` (`kmain.mx:1533`-`1584`) and that call fails for an
  unrelated reason — name too long, permission denied, file table full, or
  disk full (each its own `return 64` at `kmain.mx:1538`/`1543`/`1549`/
  `1572`) — passed straight through at `kmain.mx:1606`. The `mkdir`
  dispatch (`kmain.mx:2226`-`2238`) can't tell these apart: it always
  prints `mkdir: parent directory does not exist` on `64`, so every one of
  those four unrelated failures prints its own correct message
  immediately followed by a false one. Confirmed a concretely reachable
  case by tracing `can_write`/`dir_mode` (`kmain.mx:2978`-`2986`,
  `:2993`-`2995`): `/etc` (root-owned `0755`, seeded by `fs_ensure_layout`
  before login switches `g_uid` off `0` — same pattern `docs/accounts.md`
  already documented for `hello.txt`) rejects the default `mortuex` user's
  `mkdir` with `permission denied` *and* the false parent-missing message,
  since mode `0755` has no `0002` other-write bit. Contrasted with `write`'s
  otherwise-identical create path (`kmain.mx:2306`-`2316`), which checks
  `fs_parent_of` on its own first and lets `fs_create_full`'s own message
  stand with nothing tacked on — confirming the asymmetry is in
  `fs_mkdir`'s wrapper, not `fs_create_full` itself. Done 2026-10-04: fixed
  the `mkdir` row in `docs/shell.md` and added a new section explaining
  the overload, the four reachable double-message cases, the `/etc`
  example, and the contrast with `write`, all cited; cross-linked to
  `docs/accounts.md`'s existing `hello.txt` section. Left `fs_mkdir`/the
  `mkdir` dispatch itself untouched (kernel logic, out of scope) — added a
  follow-up below for the one-line fix a human can make with a local QEMU
  boot test. Doc-only change. Verified every new `file:line` citation by
  reading the exact cited line(s) against current source, and ran a
  citation-range check (592 citations, 0 out of range) and link-resolution
  check (62 links, 0 broken) across `README.md` + all of `docs/*.md`.

## Code follow-ups (found 2026-10-04, needs a local QEMU boot test)
- [x] `fs_mkdir` (`kmain.mx:1597`-`1607`) returns the same `64` sentinel
  for "parent directory missing" and for every unrelated `fs_create_full`
  failure (name too long, permission denied, file table full, disk full),
  so the `mkdir` dispatch (`kmain.mx:2226`-`2238`) prints a false "parent
  directory does not exist" on top of `fs_create_full`'s own, correct
  message in all four of those cases (see `docs/shell.md`'s new
  `mkdir`-error section for the full trace and a concrete repro: `cd /etc`
  then `mkdir foo` as the default user). A human could give `fs_mkdir` its
  own distinct sentinel (e.g. `66`) for the genuine parent-missing case at
  `kmain.mx:1600`-`1602`, leaving `fs_create_full`'s `64` to mean only
  "create itself failed," and update the `mkdir` dispatch to stop printing
  the parent-missing message for plain `64`. Needs a QEMU boot to confirm
  `mkdir`'s other call sites and messages are unaffected. Found 2026-10-04
  while documenting the shell's error messages.

  DONE (by a human commit, not this docs agent) 2026-11-15: a human already
  made exactly this change — commit `dd76371` ("kernel: report disk errors
  instead of pretending a write worked", merged via `fix/syscall-bounds`)
  gave `fs_mkdir` the suggested `66` sentinel (now `kmain.mx:1886`-`1888`)
  for an `fs_create_full` failure distinct from the genuine parent-missing
  `64`, and left the `mkdir` dispatch unchanged (`kmain.mx:3028`-`3039`,
  which already only checked `64`/`65` — exactly the "stop printing the
  parent-missing message for plain 64" effect this item asked for, since
  `66` now simply doesn't match either check). Found while re-auditing
  `docs/shell.md` against current source for the 2026-11-11 backlog item
  below; rewrote that doc's `mkdir`-error section (now titled "`mkdir`'s
  double error message is fixed; a buffer overflow is not") to describe
  the fixed behavior instead of the bug, and fixed the one other doc that
  linked to it (`docs/fs-design.md`'s `fs_parent_of` paragraph, whose
  anchor target and "sentinel-overload bug" phrasing both needed updating
  since the section it pointed at changed). No code touched by this pass.

## Doc quality (found 2026-10-05, not yet done)
- [x] Syscall 4 (read line, documented in `docs/programs.md`'s syscall ABI
  table) never said what happens when the typed answer is long — a gap next
  to code already covered by this doc, not a rehash. Found 2026-10-05: every
  unchecked backlog item was still an explicitly out-of-scope
  code/build.py/QEMU-test/repo-structure change (re-read `BACKLOG.md` in full
  to confirm — matches every prior daily pass's finding), and the usual
  dead-code `fn`-call-site grep across `kmain.mx`+`net/*.mx` turned up
  nothing new beyond what's already flagged, so this pass read the three
  keyboard-polling line readers side by side (`read_line`, `kmain.mx:1810`-
  `1858`; `print_inline`, `kmain.mx:1788`-`1803`; `kread_line`,
  `kmain.mx:2935`-`2973`) looking for a behavior gap between siblings in the
  same file, the same technique that previously found the `export`-cap and
  `mkdir`-sentinel bugs. Found a real asymmetry: `print_inline` (syscalls 1/2's
  print path) wraps to a fresh line once `g_pcol >= 80` (`kmain.mx:1795`-
  `1798`), and `kread_line` (the shell's `su`/`passwd` reader) sidesteps the
  same problem by capping input at 60 characters (`kmain.mx:2961`) — safely
  under the 80-column console width even with a prompt already on the line —
  but `read_line` (syscall 4's own line reader) has neither: it only caps at
  120 characters (`kmain.mx:1844`), never checks `g_pcol` against 80 at all.
  Traced the concrete effect through `put_cell_at`/`put_index`
  (`kmain.mx:505`-`517`, `499`-`503`): text mode computes a bare
  `row * 80 + col` with no bounds check, so column 80 lands at column 0 of
  the row below instead of scrolling there, silently overwriting whatever
  was drawn on that line; graphics mode just draws the glyph further right
  past the console's edge (`draw_glyph` at `x = 192 + col*8`, `kmain.mx:513`).
  Confirmed this is reachable with the shipped `ask.bin` sample, not just a
  theoretical bound: `exec_file` resets `g_pcol` to `0` right before entering
  a program (`kmain.mx:1921`-`1922`), `ask.mx`'s prompt
  (`"what is your name? "`, `programs/ask.mx:25`) is 19 characters, so typing
  a name of 62 characters or more places the 62nd character at column 80.
  Done 2026-10-05: added a new "Typing a long answer to syscall 4 corrupts
  the row below it" section to `docs/programs.md` right after the syscall
  ABI table, cited as above, and cross-linked a one-line note from the
  `0x009F0100` row in `docs/memory-map.md`. Doc-only change, no kernel logic
  touched. Verified every new `file:line` citation by reading the exact
  cited line(s) against current source and ran a citation-range check (604
  citations, 0 out of range) and link-resolution check (63 links; the one
  flagged anchor, `architecture.md#the-desktop--window-manager` in
  `docs/memory-map.md`, is a pre-existing double-hyphen slug from an em dash
  in that heading, not introduced by this pass and not touched by it) across
  `README.md` + all of `docs/*.md`.

## Code follow-ups (found 2026-10-05, needs a local QEMU boot test)
- [ ] `read_line()` (`kmain.mx:2196`-`2243`, syscall 4's line reader) has no
  80-column wrap check, unlike `print_inline()`'s per-character helper
  `print_prog_byte()` (`kmain.mx:2171`-`2174`, the guard now lives there, not
  in `print_inline()` itself) — see the doc-quality item above for the full
  trace and a concrete repro (`exec ask.bin`, type a name of 62+ characters).
  A human could add the same `if g_pcol >= 80 { feed(); g_pcol = 0; }` guard
  `print_prog_byte` already uses, inside `read_line`'s character-accepted
  branch (`kmain.mx:2229`-`2235`). Needs a QEMU boot to confirm the wrapped
  line still echoes correctly and `ask.bin`'s greeting still reads back the
  full typed name afterward. Found 2026-10-05 while documenting syscall 4;
  citations re-verified against current source 2026-12-07 (all had drifted
  from kmain.mx growing in the intervening Borehole-era passes).

## Doc quality (found 2026-10-06, not yet done)
- [x] `fs_resolve` (path string -> index) has a documented-nowhere counterpart,
  `path_of` (index -> path string, for `pwd`/`$PWD`/the prompt), that writes
  into its output buffer with no length check anywhere in the function.
  Found 2026-10-06: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure change (re-read
  `BACKLOG.md` in full to confirm — matches every prior daily pass's
  finding), and a fresh `fn`-call-site-vs-every-doc name search across
  `kmain.mx`+`net/*.mx` (322 functions checked) turned up `path_of` among the
  usual small-accessor false positives — but unlike those, it's a recursive,
  non-trivial function right next to the already-documented `fs_resolve`, so
  this pass read it in full (`kmain.mx:1425`-`1443`). It recurses up the
  `parent` chain first, then appends the current directory's own name,
  writing straight into whatever buffer the caller passes — no bound
  anywhere. Both call sites hand it the same fixed 128-byte global,
  `g_cwdpath` (`kmain.mx:33`): `cd`'s dispatch (`kmain.mx:2171`) and
  `cwd_init()` (`kmain.mx:2916`-`2931`, which seeds it at login). Computed a
  concrete repro: `fs_create_full` caps each path component at 23 characters
  (`kmain.mx:1535`) but nothing caps nesting depth, so `mkdir`+`cd`, six
  times, each with a full 23-character name (needing only 6 of the 64
  file-table slots, and only write access to your own home directory), walks
  `path_of` into writing a 144-byte path (including its NUL) into the
  128-byte buffer — 17 bytes past the end, with no check anywhere to stop
  it. Did not try to identify which global actually gets clobbered (depends
  on the Mort compiler's C output layout, not something a docs-only pass can
  pin down without a boot test) — documented the overflow itself and its
  repro, not a guess about the blast radius. Done 2026-10-06: added a new
  paragraph to `docs/fs-design.md` right after the existing `fs_resolve`/
  directory paragraph, cited as above, and cross-linked a one-clause pointer
  from `docs/shell.md`'s `cd` row. Doc-only change, no kernel logic touched.
  Verified every new `file:line` citation by reading the exact cited line(s)
  against current source, and ran a citation-range check (608 citations, 0
  out of range) and link-resolution check (64 links; the one flagged anchor,
  `architecture.md#the-desktop--window-manager` in `docs/memory-map.md`, is
  the same pre-existing double-hyphen slug already noted as out of scope by
  the 2026-10-05 pass, untouched by this one) across `README.md` + all of
  `docs/*.md`.

## Code follow-ups (found 2026-10-06, needs a local QEMU boot test)
- [ ] `path_of()` (`kmain.mx:1682`-`1701`) writes a directory's full path into
  its caller's buffer with no length check anywhere in the function — see the
  doc-quality item above for the full trace and a concrete repro (`mkdir`+`cd`
  six levels deep, each directory named with the full 23-character limit,
  overflows the 128-byte `g_cwdpath` global by 17 bytes). A human could add a
  buffer-size parameter (or a hardcoded 128 cap matching `g_cwdpath`, since
  every non-recursive call site targets `g_cwdpath`, `kmain.mx:2973`/`3560`)
  and stop early rather than overflow — needs a QEMU boot to confirm
  deeply-nested `cd`/`pwd` still work up to the new cap and pick a sane
  truncation/error behavior past it. Found 2026-10-06 while documenting
  `path_of`; citation re-verified against current source 2026-12-07
  (`kmain.mx:1425` had drifted to `1682`).

## Doc quality (found 2026-10-07, not yet done)
- [x] The `path_of`/`g_cwdpath` overflow documented 2026-10-06 isn't the only
  one the same unbounded-nesting root cause reaches — the shell prompt copies
  `g_cwdpath` into a second, smaller buffer with the same missing bound.
  Found 2026-10-07: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure change (re-read
  `BACKLOG.md` in full to confirm — matches every prior daily pass's
  finding), and a fresh `fn`-call-site-vs-every-doc name search across
  `kmain.mx`+`net/*.mx` (322 functions checked) turned up nothing new beyond
  already-known small-accessor false positives and functions already fully
  covered by existing docs (confirmed by reading `docs/architecture.md`'s
  Files-app section in full before ruling `files_selected_entry`/`files_up`/
  `files_down` out — their whole behavior, flat-listing quirk included, was
  already documented in depth). Re-read yesterday's `path_of` finding
  looking for an under-traced neighbor instead, and found one right next to
  it: `draw_prompt` (`kmain.mx:709`-`727`), which redraws the shell prompt on
  every command and on login, copies `g_cwdpath` into a local
  `disp: [u8; 64]` (`kmain.mx:710`) via the same unbounded `str_copy`
  (`kmain.mx:739`-`748`), substituting a leading `~` for the home prefix but
  with no length check of its own. Computed the exact threshold: since each
  path component is still capped at 23 characters, nesting three (not six)
  `mkdir`+`cd` directories deep under home, each named with the full 23
  characters, builds a displayed path 73 characters long — 74 bytes with its
  NUL — into the 64-byte `disp`, 10 bytes past the end (verified the
  arithmetic with a small script, not just by eye). That's reachable with
  half the nesting depth the already-documented `g_cwdpath` overflow needs,
  and corrupts stack memory on every subsequent prompt redraw rather than a
  one-time global write. Did not try to identify what actually gets
  clobbered (same Mort-compiler-stack-layout caveat as yesterday's finding,
  not resolvable without a boot test). Done 2026-10-07: added a new
  paragraph to `docs/fs-design.md` right after the existing `path_of`
  paragraph, cited as above, and extended `docs/shell.md`'s `cd` row's
  existing cross-link to cover both overflows. Doc-only change, no kernel
  logic touched. Verified every new `file:line` citation by reading the
  exact cited line(s) against current source, and ran a citation-range
  check (614 citations, 0 out of range) and link-resolution check (64
  links, 0 broken) across `README.md` + all of `docs/*.md`.

## Code follow-ups (found 2026-10-07, needs a local QEMU boot test)
- [ ] `draw_prompt()` (`kmain.mx:939`-`957`) copies `g_cwdpath` into a local
  64-byte `disp` buffer with no length check — see the doc-quality item
  above for the full trace and a concrete repro (`mkdir`+`cd` three levels
  deep under home, each directory named with the full 23-character limit,
  overflows `disp` by 10 bytes). Fixing this needs the same kind of decision
  as the `path_of`/`g_cwdpath` follow-up above (truncate, grow the buffer, or
  cap nesting depth at creation time) — and ideally the same human pass
  should fix both together, since they share one root cause (no depth cap in
  `fs_create_full`/`fs_mkdir`). Needs a QEMU boot to confirm the shell prompt
  still renders correctly at the new cap. Found 2026-10-07 (citation
  re-verified against current source 2026-12-07, `kmain.mx:709` had drifted
  to 939) while documenting
  `draw_prompt`.

## Doc quality (found 2026-10-08, not yet done)
- [x] The last three days' overflow findings (`path_of`/`g_cwdpath`,
  `draw_prompt`/`disp`, `read_line`'s missing 80-column wrap) were all
  reachable only after several `mkdir`+`cd` levels or a long typed answer.
  `fs_parent_of` — read in full once already on 2026-09-18, for an unrelated
  permission-check gap — turned out to have a sharper version of the same
  bug class: reachable in a single command, no nesting at all. Found
  2026-10-08: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure change (re-read
  `BACKLOG.md` in full to confirm — matches every prior daily pass's
  finding), and a fresh `fn`-call-site grep across `kmain.mx`+`net/*.mx`
  (322 functions) turned up nothing new beyond already-flagged small-accessor
  false positives, so this pass looked for other unbounded-write siblings of
  `path_of`/`draw_prompt` by grepping every fixed-size `[u8; N]` stack buffer
  in `kmain.mx` and checking each one's write loop for a bound. Found two in
  one function: `fs_parent_of` (`kmain.mx:1448`-`1490`) writes the path's
  final component into whatever `leaf` buffer the caller passes — via a
  fully unbounded `str_copy` for a bare name with no `/` at all
  (`kmain.mx:1460`), or an unbounded copy loop otherwise
  (`kmain.mx:1463`-`1469`) — and writes everything *before* the last `/`
  into a local `ppath: [u8; 64]` (`kmain.mx:1473`-`1479`), also with no
  bound. Both call sites, `fs_mkdir` (`kmain.mx:1599`) and `write`'s create
  path (`kmain.mx:2308`), pass a 24-byte `leaf` (`kmain.mx:1598`,
  `kmain.mx:2307`). Computed the exact thresholds (verified with a small
  script, not just by eye): a bare name of 24 characters overflows `leaf`
  by 1 byte, growing with every extra character; a parent-path prefix of 64
  characters before the final `/` overflows `ppath` the same way at exactly
  64. `fs_create_full`'s own 23-character name check (`kmain.mx:1534`-
  `1538`), already documented elsewhere in this backlog, runs on `leaf`
  *after* `fs_parent_of` has already returned — too late to prevent either
  overflow. Confirmed both are reachable in one typed line, not just in
  theory: the shell's own input cap is 76 characters (`MAXLINE`,
  `kmain.mx:15`, enforced at `kmain.mx:772`-`774`/`kmain.mx:873`), and
  `mkdir ` + 64 `a`s + `/b` is only 72 characters — no `run <script>`, no
  repeated `mkdir`+`cd`, just one command. Done 2026-10-08: added a third
  paragraph to `docs/fs-design.md`'s directory section (right after the
  `path_of`/`draw_prompt` paragraphs it sits beside), cited as above and
  cross-linked to the existing `mkdir`-sentinel section in `docs/shell.md`;
  extended that `docs/shell.md` section to disambiguate this from the
  already-documented "24+ character name" double-message case (same
  trigger, different bug: a message-ordering glitch vs. an actual
  out-of-bounds write that happens first) and added one-clause pointers to
  the `mkdir`/`write` table rows. Doc-only change, no kernel logic touched.
  Re-ran the citation-range check (628 citations, 0 out of range) and
  link-resolution check (66 links; the one flagged anchor,
  `architecture.md#the-desktop--window-manager` in `docs/memory-map.md`, is
  the same pre-existing double-hyphen slug already noted as out of scope by
  the 2026-10-05/06 passes, untouched by this one) across `README.md` + all
  of `docs/*.md`.

## Code follow-ups (found 2026-10-08, needs a local QEMU boot test)
- [ ] `fs_parent_of` (`kmain.mx:1705`-`1747`) writes a path's final
  component and its parent prefix into fixed-size stack buffers (a 24-byte
  `leaf` at every call site, a local 64-byte `ppath`) with no length check
  anywhere in the function — see the doc-quality item above for the full
  trace and a one-line repro (`mkdir ` + 64 `a`s + `/b`, or a bare 24+
  character name with no `/` at all). A human could add the same kind of
  bound `fs_resolve` already uses per-component (`kmain.mx:1640`, capping
  at 23) to every copy in `fs_parent_of`'s callers, truncating or rejecting
  an over-length component before writing it rather than overflowing —
  ideally as part of the same pass that addresses the `path_of`/`g_cwdpath`
  and `draw_prompt`/`disp` follow-ups above, since all four share the same
  missing-bound root cause in different functions. Needs a QEMU boot to
  confirm `mkdir`/`write` still behave correctly for ordinary names after
  the fix. Found 2026-10-08 while documenting `fs_parent_of`; re-verified
  against current source 2026-12-07 (`kmain.mx:1448`-`1490`/`1383` had
  drifted to `1705`-`1747`/`1640`, and a third `fs_parent_of` call site now
  exists at `kmain.mx:3118`, alongside the original two at `kmain.mx:1879`
  and `kmain.mx:2516` — still a 24-byte `leaf` at every one).

## Doc quality (found 2026-10-09, not yet done)
- [x] `docs/testing.md`'s `test_fs.py`/`test_exec.py` sections described a
  shell layout both scripts stopped testing against the same day: commit
  `265537a` ("Fix test_fs and test_exec for the user/cwd/\$PATH layout",
  pushed earlier today by a separate human/QEMU session, not this docs-only
  agent) rewrote both suites for the already-documented but
  previously-untested-against user/cwd/`$PATH` behavior (`docs/accounts.md`,
  written 2026-08-24, already covered `login_default`/`cwd_init`/
  `fs_populate_bin` in full) — a bare `ls`/`cat seeded.txt`/`rm seeded.txt`
  no longer matches what the scripts type, since the shell now starts in
  `/home/mortuex` as uid 1, `mkfs.py`'s seeded file is root-owned so a plain
  `rm` is a no-op requiring `sudo`, and seeded `.bin` programs move to
  `/bin` on first boot so `exec` needs the full path. Found 2026-10-09 while
  checking `git log`/`git status` per this routine's own process (step 1)
  before hunting for a fresh gap — a non-doc commit landed on `main`
  overnight, so this pass diffed it directly against `docs/testing.md`
  rather than starting from a blind source re-read. Done 2026-10-09: read
  the current `test_fs.py`/`test_exec.py` in full and rewrote both doc
  sections' command sequences and error strings to match exactly (`ls /`,
  `cat /seeded.txt`, `sudo rm /seeded.txt` + the `mortuex` account's
  password, `ls /bin`, `exec /bin/hello.bin`, etc.), citing the new test
  line ranges, the commit, and cross-linking `docs/accounts.md`'s existing
  boot-sequence section and `docs/shell.md`'s `sudo` row rather than
  re-explaining either. Doc-only change (`docs/testing.md`), no kernel/test
  logic touched. Verified every `file:line` citation across `README.md` +
  all of `docs/*.md` (632 citations, 0 out of range) and every markdown
  link (69 links, 0 broken reported by this pass's own checker — the
  2026-10-05/06/08 passes' one flagged double-hyphen anchor in
  `docs/memory-map.md` is a pre-existing slugger-convention quirk, already
  noted out of scope, not touched by this pass).

## Doc quality (found 2026-10-11, not yet done)
- [x] `rm`'s row in `docs/shell.md` listed its error messages but never
  mentioned its single biggest gotcha: it does not free the removed file's
  disk space. Found 2026-10-11: no non-doc commit had landed since
  `265537a`/`924bbd3` (checked `git log`/`git status` per step 1 — nothing
  new to diff against), and every unchecked backlog item was still an
  explicitly out-of-scope code/build.py/QEMU-test change (re-read
  `BACKLOG.md` in full to confirm), so this pass re-read README's own
  Roadmap section for a fresh angle and noticed its "v1 leaks the extent"
  bullet used version language that contradicts a fact this backlog
  already established on 2026-08-08 (MortFS moved to v2). Traced
  `fs_create_full`'s extent allocator (`kmain.mx:1566`-`1576`, bumping
  `next_free_sector` by 128 sectors per file with no version branching)
  and `fs_remove` (`kmain.mx:1735`-`1743`, which only clears `used` and
  decrements `file_count`) to confirm the leak is identical in both the v1
  and v2 on-disk formats — v2 only added the directory/permission/ownership
  metadata documented elsewhere in this backlog, nothing about allocation.
  Also found that `docs/fs-design.md`'s own Section 4.4 (historical design
  prose, kept as-is) had flagged this as a to-do in 2026 drafting ("Reminder
  in help/docs: space is not reclaimed") that was apparently never carried
  into the live `docs/shell.md` once the shell commands got their own
  table. Done 2026-10-11: (1) fixed the stale "(v1 limitation)" framing in
  both `kmain.mx:1735`'s comment and README's Roadmap bullet — one-line
  changes, kept `kmain.mx`'s comment at exactly one line so no citation
  below it shifted (verified: `wc -l kmain.mx` is still 3629 before and
  after); (2) extended `docs/shell.md`'s `rm` row with the real behavior,
  cited to `fs_remove`, the bump allocator, and the kernel's own
  `"disk full (rm does not reclaim; re-run mkfs)"` message
  (`kmain.mx:1571`), cross-linked to `docs/fs-design.md`'s existing
  Section 2.6 for the 255-creates-before-full math on a default 16 MiB
  image. Doc/comment-only change, no kernel logic touched. Re-ran the
  citation-range check (0 out of range) and a from-scratch link-resolution
  check, including the new `fs-design.md#26-deletion--documented-limitation`
  anchor (double hyphen, matching the em-dash-removal slug the memory-map.md
  quirk above also hits) — 70 links, 0 broken.

## Doc quality (found 2026-10-12, not yet done)
- [x] README's "Running programs" section misattributed what seeds a
  program onto the disk: its lead sentence said "`build.py disk` compiles
  them and seeds them onto the image", but the very next thing a reader
  was told to run was `python build.py prog` — and the Note three lines
  below already states `prog` "never touches the disk image". Found
  2026-10-12: `git fetch`/`git log` showed no non-doc commit since
  `265537a`/`924bbd3`/`6da38b8` (confirmed origin/main matched the local
  detached HEAD this session inherited — a stale local `main` ref was the
  only drift, reconciled with no lost work), and every unchecked backlog
  item was still an explicitly out-of-scope code/build.py-behavior/
  QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to
  confirm — matches every prior daily pass's finding). So this pass read
  `build.py` end to end looking for a doc gap in the one top-level command
  (`disk`) that, unlike `build`/`check`/`run`/`window`/`iso`/`run-iso`/
  `prog`, had never been traced against its own README section. Confirmed
  by reading `ensure_disk()` (`build.py:341`-`365`) and `disk()`
  (`build.py:368`-`374`): `ensure_disk()` — called by `run`/`window`
  (via `_run`, `build.py:403`-`405`), `run_iso()` (`build.py:379`), and
  `disk()` itself, every one of them "iff `build/disk.img` is missing" — is
  what actually compiles every `programs/*.mx` via `build_program()` and
  seeds the resulting binaries onto the image via `mkfs.make()`. `prog()`
  (`build.py:331`-`338`) is a different, unrelated command: it only
  (re)writes loose `build/*.bin` files and is never called by `ensure_disk`
  or vice versa (confirmed by grep: `prog`'s body calls only
  `build_program`, never `mkfs`). So a reader who ran `python build.py
  prog` *before* ever creating `build/disk.img` would get loose binaries
  that `exec` cannot see at all — the demonstrated command didn't do what
  the prose immediately above it claimed. Done 2026-10-12: rewrote the
  section's lead paragraph to correctly credit `ensure_disk()` (named,
  cited, and tied to all four commands that trigger it) with the seeding,
  moved `exec hello.bin`/`exec ask.bin` to follow that explanation directly
  rather than the `prog` command, and added a new sentence clarifying what
  `python build.py prog` is actually for (inspecting the compiled binary,
  not seeding the disk) right before the pre-existing Note that already
  said as much — so the paragraph no longer contradicts its own Note three
  lines down. Doc-only change (`README.md`), no kernel/build.py logic
  touched. Re-ran the citation-range check (636 citations, 0 out of range)
  and link-resolution check (70 links, 0 broken) across `README.md` + all
  of `docs/*.md`.

## Doc quality (found 2026-10-13, not yet done)
- [x] `docs/networking.md`'s "What `net` and `httpd` actually do" section
  said `net` "records the leased address and prints it" and that `httpd`
  "requires `net` to have already leased an address", but never named the
  actual formatting/print code behind either — and the function that does
  the formatting, `net_ip_to_str` (`net/netapp.mx:28`-`42`), plus the
  decimal-digit helper it calls, `u32_to_dec` (`net/http.mx:37`-`59`), were
  cited in no doc at all (confirmed by grepping every `.md` file for both
  names and for `g_ipstr`/`ipstr`: zero hits anywhere before this pass).
  Found 2026-10-13: `git log`/`git status` showed no non-doc commit since
  `265537a` (nothing new to diff against), and every unchecked backlog item
  was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure
  change (re-read `BACKLOG.md` in full to confirm, same finding as every
  prior daily pass). So this pass re-read `net/http.mx` (88 lines) end to
  end for a fresh angle on an already-well-covered doc and noticed
  `u32_to_dec` (`net/http.mx:37`-`59`) has a second call site outside the
  file docs/networking.md already traces in detail — `net/netapp.mx:33`,
  inside `net_ip_to_str` — which led to both DHCP-address print sites.
  Done 2026-10-13: expanded the `net` bullet to name `net_ip_to_str`/
  `u32_to_dec`/`g_ipstr` (`net/netapp.mx:15`, 20 bytes — sized the actual
  worst case, `"255.255.255.255"` plus NUL, by hand to confirm no overflow)
  and the exact `DHCP: bound to <ip>` print site (`net/netapp.mx:96`-`100`).
  Expanded the `httpd` bullet with a previously-undocumented, genuinely
  useful fact for anyone trying to actually browse to the server: before
  its serve loop, `net_httpd` reformats the same leased address and prints
  the ready-to-use URL, `httpd: serving on http://<ip>/  (reboot to stop)`
  (`net/netapp.mx:182`-`187`) — and, tracing `g_net_quiet`'s only two call
  sites (`net/netapp.mx:48`/`60`/`97`/`116` guard every `net_dhcp` print;
  `net/settings.mx:541` is the only place that sets it, wrapping a quiet
  `net_dhcp` call from the Settings Ethernet page), confirmed `net_httpd`'s
  print is unconditional because nothing ever calls `net_httpd` itself from
  a quiet/GUI context. Doc-only change (`docs/networking.md`), no kernel
  logic touched. Re-ran the citation-range check (642 citations, 0 out of
  range) and link-resolution check (70 links, 0 broken, unchanged since no
  new links were added) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-10-14, not yet done)
- [x] `docs/testing.md`'s "The harness API" table was the one table in this
  doc set with no `file:line` citations at all — every row named a
  `test.py` function by signature only. Found 2026-10-14: `git fetch`/
  `git log` showed no non-doc commit since `6f2a57d` (nothing new to diff
  against), and every unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure change (re-read
  `BACKLOG.md` in full to confirm, same finding as every prior daily pass).
  So this pass read `test.py` end to end (355 lines, the one source file
  with heavier doc coverage than line-cited detail) looking for a fresh
  angle, and found two things worth fixing together: the table's missing
  citations, and a genuinely undocumented gotcha one level below the
  table's one-line description of `screen_text`'s `memsave`-then-`xp`
  fallback. Traced `_dump_vga_memsave` (`test.py:251`-`271`) in full: it
  returns `None` — silently triggering the `_dump_vga_xp` fallback
  (`test.py:274`-`291`) — in three cases, the first of which the doc never
  named: the dump path (`tempfile.gettempdir()`-based) contains a space,
  checked at `test.py:254`-`255` *before* the `memsave` command even runs,
  because "monitor filename args don't survive spaces" per the function's
  own comment. That's not just a Windows-username edge case — it's
  whatever the host's temp directory happens to be, on every run. Done
  2026-10-14: added `test.py:`-cited line ranges to all five rows of the
  harness API table (`boot`/`type_line`/`screen_text`/`wait_for`/
  `shutdown`, plus `key_name` inline in the `type_line` row), and a new
  paragraph after the table tracing `_dump_vga_memsave`'s three `None`
  conditions and `_dump_vga_xp`'s hand-parsed `xp` fallback — including
  that the fallback `raise`s on a short parse rather than returning `None`
  like its primary counterpart, so a parse failure there fails the test
  outright. Doc-only change (`docs/testing.md`), no test/kernel logic
  touched. Verified every new `file:line` citation by reading the exact
  cited line(s) against current source. Re-ran the citation-range check
  (652 citations, 0 out of range) and link-resolution check (70 links, 0
  broken — the same two pre-existing double-hyphen-slug anchors already
  flagged out of scope by the 2026-10-05/06/08/11 passes, untouched by
  this one) across `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-10-15, not yet done)
- [x] The 2026-10-05 pass's own doc fix (`docs/programs.md`'s "Typing a long
  answer to syscall 4 corrupts the row below it" section) stated that
  `kread_line()` — the shared masked-input reader behind `su`, `sudo`, and
  `passwd` — "sidesteps" the missing-80-column-wrap bug it documented for
  `read_line()`, by capping input at 60 characters, "comfortably under 80
  even with a prompt already on the line." That claim is only true for
  `su`/`passwd`, whose prompts are a fixed length; it does not hold for
  `sudo`, whose prompt length depends on the current username, and no doc
  said so. Found 2026-10-15: `git fetch`/`git log` showed no non-doc commit
  since `2c74aa1` (nothing new to diff against), and every unchecked
  backlog item was still an explicitly out-of-scope code/build.py/
  QEMU-test/repo-structure change (re-read `BACKLOG.md` in full to
  confirm, same finding as every prior daily pass). So this pass re-read
  every fixed-size stack buffer declared in `kmain.mx` for one not yet
  traced for a bound (the same technique that previously found the
  `path_of`/`draw_prompt`/`fs_parent_of` overflows), and noticed `su`'s,
  `sudo`'s, and `passwd`'s `pw: [u8; 64]` buffers (`kmain.mx:2424`,
  `kmain.mx:2447`, `kmain.mx:2465`) all funnel through the same
  `kread_line()` the 2026-10-05 pass had already marked "safe" — worth
  re-checking given that pass's own caveat ("even with a prompt already on
  the line") singled out `su`/`passwd` by name, not `sudo`. Traced `sudo`'s
  prompt byte-for-byte (`kmain.mx:2435`-`2460`): `"[sudo] password for "`
  is exactly 20 characters (confirmed with `len()`, matching the hardcoded
  column 20 the username is printed at, `kmain.mx:2442`-`2444`), followed
  by `": "` (`kmain.mx:2445`), so the password's start column is
  `22 + len(username)` (`kmain.mx:2446`). Confirmed via `acct_find`'s exact
  `streq` match (`kmain.mx:2891`-`2901`) and the already-documented fact
  that `acct_add` has no live caller besides `acct_init` (see the
  `net/dns.mx`-style dead-code entries above) that the *only* username
  reachable at this prompt in a running kernel is the default `mortuex`
  (7 characters) — `root` never reaches it at all, since `g_uid == 0`
  short-circuits `sudo` straight to the command with no password check
  (`kmain.mx:2437`-`2439`). That puts the password's start at column 29,
  so its 52nd character — still well inside `kread_line`'s own
  60-character cap (`kmain.mx:2961`) — lands at column 80 and overflows
  exactly like `read_line()` does, reproducible with any wrong 52+
  character guess, no privileges needed. Done 2026-10-15: added a new
  "`sudo`'s password prompt can overflow past column 79, unlike `su`'s or
  `passwd`'s" section to `docs/accounts.md` right after the existing `su`/
  `sudo` bullets, with the full trace and citations above; added a
  one-sentence caveat to `docs/programs.md`'s existing section narrowing
  its "comfortably under 80" claim to `su`/`passwd` and cross-linking the
  new section; and a one-clause pointer from `docs/shell.md`'s `sudo` row.
  Doc-only change, no kernel logic touched. Verified every new citation by
  reading the exact cited line(s) against current source. Re-ran the
  citation-range check (660 citations, 0 out of range) and a from-scratch
  link/anchor-resolution check, including both new anchors — 63 links
  checked by this pass's own simplified slugger (the two pre-existing
  double-hyphen-slug anchors other passes flagged use a GitHub-specific
  em-dash-removal rule this checker doesn't model and were not touched by
  this change; 0 bad under this run).

## Code follow-ups (found 2026-10-15, needs a local QEMU boot test)
- [ ] `sudo`'s password prompt (`kmain.mx:3255`-`3280`) can overflow past
  column 79 when the current user's name is long enough — reachable today
  with the default `mortuex` account and a 52+ character password guess;
  see the doc-quality item above for the full trace. A human could give
  `kread_line()` (`kmain.mx:3565`-`3602`) the same kind of guard
  `print_prog_byte()` already uses for program output (wrap or stop
  accepting input once the starting column plus typed length would reach
  80), or simplest: have the three `su`/`sudo`/`passwd` call sites pass
  their prompt's starting column so `kread_line` can cap length itself
  instead of using one fixed `60` for all three. Needs a QEMU boot to
  confirm the fix doesn't change the already-correct `su`/`passwd` behavior
  and that a wrapped/capped `sudo`
  password still authenticates correctly. Found 2026-10-15 while
  documenting `sudo`'s prompt; citations re-verified against current source
  2026-12-07 (`kmain.mx:2435`-`2460`/`2935`-`2973` had drifted to
  `3255`-`3280`/`3565`-`3602`).

## Doc quality (found 2026-10-17, not yet done)
- [x] `docs/architecture.md`'s boot-chain section cited `boot.s:48-51` for
  "`_start` does `cli; hlt` in a loop rather than running off into undefined
  memory", but the real `cli` instruction the sentence describes is at
  `boot.s:47`, and line 51 is `.size _start, . - _start` — an assembler
  directive for the linker's symbol table, not part of the hang loop. The
  correct range for `cli; hlt; jmp .Lhang` is `boot.s:47-50`. Found
  2026-10-17: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test follow-up (re-confirmed by scanning
  the full file), and the usual dead-code `fn`-call-site grep across
  `kmain.mx`+`net/*.mx` turned up nothing new (still 322 functions, same
  count as the 2026-08-26 pass), so this pass checked `boot.s`/`idt.s`
  comments against their own code directly — a surface prior citation-drift
  audits hadn't covered, since those focused on `kmain.mx`/`build.py`
  citations. `idt.s`, `runtime.c`, and `linker.ld` were also read in full
  this pass and found accurate; no drift found there. Done 2026-10-17:
  fixed the one-citation range in `docs/architecture.md:40`. Verified by
  reading `boot.s:35`-`51` directly against the doc's exact wording.
  Doc-only change, no kernel/assembly logic touched. Re-ran the
  citation-range check (660 citations across `README.md` + all `docs/*.md`,
  0 out of range — note this particular drift was *in* range and only a
  direct line-content read caught it, same lesson as prior citation-drift
  passes) and the link-resolution check (73 links, 0 broken).

## Doc quality (found 2026-10-18, not yet done)
- [x] `docs/shell.md`'s `memtest` row (and `docs/memory-map.md`'s heap-allocator
  section) stated that `memtest`'s closing `kfree(b); kfree(c)` calls
  "confirm coalescing" — true that they exercise `kfree`'s forward-coalescing
  path, but not true that anything checks the result. Found 2026-10-18: every
  unchecked backlog item was still an explicitly out-of-scope code/build.py/
  QEMU-test/repo-structure follow-up (re-confirmed by scanning the full file),
  and the usual dead-code `fn`-call-site grep turned up nothing new, so this
  pass read `memtest` (`kmain.mx:971`-`1021`) line by line instead and traced
  exactly what its three `pass = false` checks cover: (1) the two allocations'
  writes don't clobber each other, (2) `kfree(a)` + `kmalloc(50)` reuses `a`'s
  slot by first-fit, (3) `b`'s data survived all of that. Traced the heap
  state through the final `kfree(b); kfree(c)` (`kmain.mx:1003`-`1004`) by
  hand: `kmalloc(50)`'s first-fit split of `a`'s freed 112-byte block
  (`kmain.mx:1074`-`1079`) leaves a free 56-byte remainder between `c` and
  `b`; freeing `b` then `c` walks `kfree`'s forward-coalescing loop
  (`kmain.mx:1105`-`1117`) across that remainder and into `b`'s block,
  merging all three into one — so the coalescing code path genuinely does
  run, confirming `docs/memory-map.md`'s existing byte-math trace of this is
  correct. But nothing after that point reads the merged block's size or
  tries an allocation that would only succeed if the merge were correct — the
  printed `PASS`/`FAIL` (`kmain.mx:1016`-`1020`) depends only on the `pass`
  variable, which the three checks above already finished setting before the
  final `kfree` calls run. A coalescing bug that merged into a wrong (but
  still non-hanging) size would still print `PASS`. Done 2026-10-18: reworded
  both docs to say `memtest` *exercises* the coalescing path rather than
  *confirms* it, and spelled out exactly which three checks the PASS/FAIL
  actually reflects. Doc-only change, no kernel logic touched. Re-ran the
  citation-range check (662 citations, 0 out of range) and the link-resolution
  check (73 links, 0 broken — the same two pre-existing GitHub em-dash-slug
  anchors flagged by prior passes' simplified checker, untouched by this
  change).

## Doc quality (found 2026-10-19, not yet done)
- [x] `docs/settings.md`'s "Navigation state machine" section claimed the
  `g_settings_view` field comment (`net/settings.mx:11`) "only lists the
  first three values — a stale leftover from before views 3-5 were added."
  That was false as of this pass: the comment already reads `// 0 sidebar,
  1 personalization, 2 clock, 3 accessibility, 4 hardware, 5 network` — all
  six values. Tracing the history (`BACKLOG.md`'s own 2026-08-13 entry for
  "A `docs/settings.md` reference"), the comment was fixed *in that same
  pass* that first wrote this sentence — the sentence describes the
  pre-fix state and was simply never updated afterward to say so, so it's
  been quietly wrong in the published doc since the day it was written (no
  citation-range or link-resolution script would ever catch a prose claim
  like this; only reading the cited line's actual content does). Found
  2026-10-19: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure follow-up (re-scanned
  the full file to confirm), and the usual `fn`-call-site-vs-every-doc-name
  grep across `kmain.mx`+`net/*.mx` turned up nothing new, so this pass
  instead re-read `net/settings.mx` end to end against `docs/settings.md`
  looking for prose claims (not just citations) that might have drifted —
  this is the first "doc says 'stale'/'wrong' about something source-side
  that's since been fixed" case found in any pass so far, a drift direction
  the standard citation/link checks structurally can't catch. Done
  2026-10-19: rewrote the sentence to state the comment is already correct
  and dates when it was fixed, rather than silently deleting the historical
  note. Doc-only change, no kernel logic touched (did not re-touch
  `net/settings.mx:11`, which needed no further change). Re-ran the
  citation-range check and link-resolution check across `README.md` + all
  of `docs/*.md`: 73 links, 0 broken (citations unchanged by this edit, so
  not re-counted — no `file:line` citation in this fix's own diff).

## Doc quality (found 2026-10-20, not yet done)
- [x] `net/netcfg.mx:3`'s header comment called `net_handle_frame()` "the
  heart of M2" — an internal development-milestone label left over from
  before DHCP (M3) and the rest of the stack existed. Found 2026-10-20:
  every unchecked backlog item was still an explicitly out-of-scope
  code/build.py/QEMU-test/repo-structure follow-up (re-scanned the full
  file to confirm, same as every prior daily pass), so this pass grepped
  the whole tree for the `M1`/`M2`/`M3` milestone shorthand that earlier
  passes (2026-08-01's `net/rtl8139.mx` fix, 2026-08-23's `net/netcfg.mx`
  `g_our_ip`/`net_set_ip` comment fix) had already found and removed
  elsewhere — `net/netcfg.mx:3` was the one surviving hit in the entire
  repo (`net/*.mx`, `docs/*.md`, `README.md`), so "M2" is now an undefined
  term nothing else in the codebase explains or even mentions again. The
  rest of the same comment (`net/netcfg.mx:3`-`8`) already correctly
  describes what the function does — pure frame-in/frame-out dispatch for
  ARP and ICMP, called from the kernel's RX loop (`net_handle_frame`,
  `net/netapp.mx:197`) — and that description matches
  `docs/networking.md:32`'s existing, already-accurate paraphrase of it, so
  only the dangling milestone label needed fixing, not the substance. Done
  2026-10-20: reworded the opening clause to "is the core of the receive
  path" — same meaning, no invented behavior, and the replacement is the
  exact same length so no line numbers shifted (`wc -l net/netcfg.mx`:
  85 lines before and after this edit). Comment-only change, no kernel
  logic touched. Checked every doc for a direct quote of this comment's
  old wording ("heart of M2") before editing: none found, so no `docs/*.md`
  file needed a matching update. `file:line` citations are unaffected
  (file length unchanged); did not re-run the full citation/link scripts
  since this diff touches no citation and adds no link.

## Doc quality (found 2026-10-21, not yet done)
- [x] `switch_app()`'s own header comment (`kmain.mx:2842`, "Switch the
  active app: highlight its tab and redraw its window") claimed behavior
  that doesn't exist — the exact same stale-comment pattern already fixed
  once in `draw_topbar()` (2026-08-05 entry above) and once in
  `net/netcfg.mx` (2026-10-20 entry above), just never caught in this
  third spot. Found 2026-10-21: every unchecked backlog item was still an
  explicitly out-of-scope code/build.py/QEMU-test/repo-structure follow-up
  (re-scanned the full file to confirm, same as every prior daily pass),
  and the usual `fn`-call-site grep across `kmain.mx`+`net/*.mx` (322
  functions, same count as every pass since 2026-08-26) turned up nothing
  new — every zero-caller function it found is already a documented
  dead-code entry (`heap_used`, `fs_create`, `fs_mtime`, `arp_build_request`,
  the `net/dns.mx`/`net/endian.mx`/`net/eth.mx`/`net/icmp.mx`/`net/ip.mx`/
  `net/tcp.mx`/`net/udp.mx` unused helpers, `rtl_send_hello`); `on_tick`/
  `on_exception`/`on_syscall`/`on_key` also show as zero-caller under a
  Mort-source-only grep but are false positives — they're called from
  `idt.s` by their `mort_`-prefixed names (`idt.s:141`/`151`/`172`/`223`),
  confirmed by reading `idt.s`'s `ISR_STUB`/IRQ handlers directly. With that
  avenue exhausted again, this pass re-read `switch_app()`
  (`kmain.mx:2843`-`2854`) itself while cross-checking `docs/testing.md`'s
  existing trace of `draw_tab()`/`draw_topbar()` being unused/tab-less
  (2026-08-31 and earlier passes), and noticed `switch_app`'s own comment
  one line above its `fn` line had never been corrected to match: its body
  only sets `g_app`, calls the tab-less `draw_topbar()`, and redraws the
  one newly active app — it does not and cannot "highlight its tab", since
  nothing in `draw_topbar()` paints tabs at all (confirmed again by reading
  `kmain.mx:465`-`473`). Checked every doc for a direct quote of the old
  wording ("highlight its tab", "Switch the active app") before editing:
  zero hits, so no `docs/*.md` file needed a matching update —
  `docs/architecture.md:210`'s own paraphrase of `switch_app()` ("just sets
  `g_app`, redraws") was already accurate and is what this comment should
  have matched all along. Done 2026-10-21: reworded the comment in place to
  describe the real three-step behavior and name `draw_tab()` as the unused
  helper, kept to one line so the file's line count is unchanged
  (`wc -l kmain.mx`: 3629 lines before and after this edit, confirmed) —
  every `kmain.mx:` citation across `README.md`+`docs/*.md` below this
  point is therefore unaffected. Comment-only change, no kernel logic
  touched. Did not re-run the full citation/link scripts since this diff
  touches no citation and adds no link.

## Doc quality (found 2026-10-22, not yet done)
- [x] `docs/networking.md`'s DNS row named `dns_first_a` (`net/dns.mx:98`)
  as the answer-parsing function but never said which fields of an answer
  record it actually checks before accepting it. Found 2026-10-22: every
  unchecked backlog item was still an explicitly out-of-scope
  code/build.py/QEMU-test/repo-structure follow-up (re-read the full file
  to confirm — matches every prior daily pass's finding), so this pass
  spent most of its time re-verifying existing citations rather than
  hunting dead code again: spot-checked `README.md`'s boot-sequence and
  `docs/accounts.md`'s account-table citations line-by-line against
  current `kmain.mx` (every one — `kmain.mx:25`-`31`, `2864`-`2872`,
  `2874`-`2889`, `2891`-`2901`, `2904`-`2913`, and more — still matches
  exactly), and read `boot.s`, `idt.s`, `runtime.c`, `programs/pstart.s`,
  `programs/prog.ld`, `mkfs.py`, `net/http.mx`, `net/tcp.mx`, and
  `net/dhcp.mx` end to end looking for anything not already covered by
  `docs/architecture.md`/`docs/accounts.md`/`docs/programs.md`/
  `docs/fs-design.md`/`docs/networking.md` — found nothing new in any of
  them (all already documented in as much depth as the source supports).
  `net/dns.mx` was the one file in that list with an actual gap: reading
  `dns_first_a` (`net/dns.mx:98`-`126`) closely, its per-record check at
  `net/dns.mx:110`-`113` loads only TYPE (`net/dns.mx:110`) and RDLENGTH
  (`net/dns.mx:111`) — it never loads the 2-byte CLASS field sitting right
  next to TYPE (at the offset TYPE's load skips past), and never compares
  the record's own NAME (skipped, not inspected, by the
  `dns_skip_name` call at `net/dns.mx:109`) against the question. It
  accepts the first record in answer order with TYPE A and RDLENGTH 4
  (`net/dns.mx:113`-`119`), and skips anything else purely by RDLENGTH
  (`net/dns.mx:120`-`122`), with no CNAME-specific handling anywhere in
  the function — which still resolves correctly through a leading CNAME
  in practice, since a CNAME's RDATA is a domain name and essentially
  never exactly 4 bytes. Confirmed this function (like the rest of
  `net/dns.mx`) is still unreachable at runtime, same as every prior pass
  found (`dns_` has no caller outside its own file). Done 2026-10-22:
  added this to the DNS row in `docs/networking.md`, cited as above.
  Doc-only change, no kernel logic touched. Re-ran the citation-range
  check (665 citations across `README.md`+`docs/*.md`, 0 out of range)
  and link-resolution check (73 links; the 2 that a naive slugifier flags
  — `fs-design.md#26-deletion--documented-limitation` and
  `architecture.md#the-desktop--window-manager` — are both correct
  GitHub-style double-hyphen anchors for headings containing "2.6" and
  "/", confirmed by hand against the actual heading text; 0 genuinely
  broken).

## Doc quality (found 2026-10-23, not yet done)
- [x] No doc anywhere explained that a shell command runs synchronously
  *inside* the keyboard interrupt handler, with CPU interrupts off for the
  whole command — a fact with real, previously-undocumented consequences
  for `net` and `httpd`. Found 2026-10-23: every unchecked backlog item was
  still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure
  follow-up (re-read `BACKLOG.md` in full, then spot-checked a sample of
  already-audited citations across `docs/networking.md`/`docs/shell.md` —
  all still exact, no new drift), and a fresh `fn`-call-site grep across
  `kmain.mx`+`net/*.mx` (the same technique that previously found
  `fs_create`/`draw_tab`/`heap_used`/`font_data.mxinc`/`net/dns.mx`) turned
  up nothing new — every zero/one-caller function is already flagged in an
  existing entry (including `fs_mtime`, already covered by the
  write-only-mtime finding). So this pass instead traced `idt.s`'s gate
  setup end to end: `set_gate` (`idt.s:68`-`76`) writes type byte `0x8E` for
  *every* gate `load_idt` installs — exceptions, keyboard, timer, and
  syscall alike (`idt.s:73`) — present, ring 0, 32-bit **interrupt gate**,
  which clears the CPU's IF flag on entry and only restores it at `iret`.
  `keyboard_isr` (`idt.s:137`-`145`) calls `mort_on_key` *before* sending
  the PIC its end-of-interrupt, with no `sti` anywhere in the stub.
  Confirmed by reading the whole dispatch chain that nothing re-enables
  interrupts between a keystroke and a shell command actually running:
  `on_key()`'s Enter branch calls `run_command()` directly
  (`kmain.mx:3557`) straight into `run_command_impl()`'s dispatch
  (`kmain.mx:2135`-`2140`), and grepping `sti`/`cli` across every `.mx` file
  turns up exactly two hits in the whole kernel — `kmain()`'s one-time boot
  `sti` (`kmain.mx:3625`) and `poweroff()`'s `cli` (`kmain.mx:3259`) — so no
  command execution path re-enables interrupts along the way. Two concrete,
  previously-undocumented consequences follow: `net`'s DHCP busy-wait
  (`net/netapp.mx:77`, `while spins < 30000000`) and Settings' Ethernet
  "Connect" button (which calls the same `net_dhcp()` from its own key
  handler, `net/settings.mx:541`) freeze the top-bar clock and the keyboard
  for the whole wait, since IRQ0/IRQ1 literally cannot be serviced while
  IF is clear; and `httpd`'s serve loop (`net/netapp.mx:193`-`259`, an
  unconditional `while true` with no exit) never lets `keyboard_isr` reach
  its `iret`, so IF never comes back — meaning `net_httpd`'s own printed
  `"(reboot to stop)"` (`net/netapp.mx:182`-`187`) can only mean a physical
  reset, since the shell's own `reboot` command (`kmain.mx:1024`-`1029`)
  needs a keystroke it can now never receive. Done 2026-10-23: added a new
  "A shell command runs inside the keyboard ISR, interrupts off" section to
  `docs/architecture.md`'s execution-model section (grounded as above, with
  both consequences as sub-bullets), and cross-linked a short correcting
  note from `docs/networking.md`'s existing `"(reboot to stop)"` discussion
  rather than duplicating the full mechanism there. Doc-only change, no
  kernel/assembly logic touched. Verified every new `file:line` citation by
  reading the exact cited line(s) directly (not just range-checking,
  learning from the `kmain.mx:1023`-`1028` off-by-one this pass caught in
  its own draft before committing — the real range is `1024`-`1029`) and
  re-ran the citation-range check and link-resolution check across
  `README.md` + all of `docs/*.md`: 0 citations out of range; the only two
  links a naive slugifier flags are the same two pre-existing false
  positives noted in the 2026-10-22 entry above, confirmed by hand; the new
  `architecture.md#a-shell-command-runs-inside-the-keyboard-isr-interrupts-off`
  anchor resolves correctly.

## Doc quality (found 2026-10-24, not yet done)
- [x] README never gave `python build.py disk` its own command-block entry.
  Found 2026-10-24: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py-behavior/QEMU-test/repo-structure follow-up
  (re-read `BACKLOG.md` in full to confirm), and a fresh zero/one-caller
  `fn`-call-site grep across `kmain.mx`+`net/*.mx`+`programs/*.mx` (the
  same technique prior passes used to find `fs_create`/`draw_tab`/
  `heap_used`/`font_data.mxinc`/`net/dns.mx`) turned up nothing new —
  `on_tick`/`on_exception` looked like fresh zero-caller hits at first
  since the grep only covers `.mx`/`.py` text, but both are called from
  `idt.s` under their Mort-compiler-mangled names (`mort_on_tick`,
  `idt.s:151`; `mort_on_exception`, `idt.s:223`) — false positives, not a
  new finding — and every other zero/one-caller function is already
  flagged in an existing entry. So this pass instead diffed `build.py`'s
  `COMMANDS` dict (`build.py:432`-`433`: `build`/`check`/`run`/`window`/
  `iso`/`run-iso`/`disk`/`prog`) against every `python build.py <cmd>`
  invocation actually shown in a README code block. Seven of the eight
  commands have one; `disk` (`disk()`, `build.py:368`-`374` — creates and
  seeds `build/disk.img` via `ensure_disk()` without building the kernel or
  starting QEMU) was only ever named in prose, as one of "`run`, `window`,
  `disk`, or `run-iso`" (the four disk-creating commands, `README.md:116`-
  `117` before this fix), never given its own explained invocation the way
  `check`/`run`/`window`/`iso`/`run-iso`/`prog` all were. Done 2026-10-24:
  added a short paragraph and code block for `python build.py disk` to
  README's "Running programs" section, right after the existing
  `ensure_disk()`-reseed note it naturally follows, citing the real
  function (`build.py:368`-`374`) and quoting the already-exists notice it
  prints instead of overwriting an existing image (`build.py:369`-`372`).
  Doc-only change, no kernel/build.py logic touched. Re-ran the citation-
  range check across `README.md` + all of `docs/*.md`: 0 citations out of
  range. Re-ran the link-resolution check: 0 genuinely broken — the 4
  flagged by the naive slugifier are pre-existing false positives from
  headings containing `/` or backticked `kmalloc`/`kfree` (confirmed by
  hand against the actual heading text, same pattern as the two
  false positives noted in the 2026-10-22/23 entries above):
  `architecture.md#the-desktop--window-manager`,
  `memory-map.md#the-kernel-heap-allocator-kmallockfree` (flagged twice,
  from `docs/settings.md` and `docs/shell.md`), and
  `hardware.md#surfaced-in-settings-netsettingsmx`.

## Doc quality (found 2026-10-25, not yet done)
- [x] `docs/networking.md`'s `httpd` coverage never mentioned that
  `net_httpd` prints a live, incrementing request counter to the console.
  Found 2026-10-25: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure follow-up (re-read
  `BACKLOG.md` in full to confirm), a fresh zero/one-caller `fn`-call-site
  grep across `kmain.mx`+`net/*.mx` (the same technique prior passes used
  to find `fs_create`/`draw_tab`/`heap_used`/`font_data.mxinc`/
  `net/dns.mx`/the `net/endian.mx`+transport-layer cluster) turned up
  nothing new, and a direct line-by-line re-verification of every
  `file:line` citation in the five docs this pass's method hadn't yet
  covered this way (`docs/programs.md`, `docs/memory-map.md`,
  `docs/hardware.md`, `docs/settings.md`, `docs/testing.md` — 161
  citations total, each checked by reading the actual cited source line(s)
  rather than just range-checking) found zero drift. So this pass instead
  read `net/netapp.mx`'s `net_httpd` end to end looking for behavior no
  prior pass had traced, and found one: inside the "serve the page" branch
  (the same `!responded && http_is_get(...)` guard the existing "httpd has
  no reset handling" section already describes), the loop increments a
  `served` counter and prints `served request #<n>` to the console
  (`served = served + 1; feed(); print_string("served request #", g_row,
  10); num_to_str(served, g_numbuf); print_at(g_numbuf, g_row, 16, 11);`,
  `net/netapp.mx:240`-`244`) — confirmed the 16-character label leaves no
  gap before the number (`len("served request #") == 16`, matching the
  `print_at` column exactly). Traced two consequences no prior pass had
  stated: `served` (declared once at `net/netapp.mx:191`, before the loop)
  is a running total across every connection served since `httpd` started,
  not per-connection, since only `responded` (reset to `false` on each new
  SYN, `net/netapp.mx:219`) is per-connection; and because the print goes
  through the same `feed()`/`scroll_up()` console path as ordinary shell
  output, after 24 served requests the one-time startup banner (`httpd:
  serving on http://<ip>/  (reboot to stop)`, already quoted earlier in
  this doc) scrolls off the top of the console with nothing re-printing
  it — a genuinely surprising interaction for anyone reloading the test
  page repeatedly in one session. Done 2026-10-25: added a new "`httpd`
  prints a running request counter, which scrolls its own banner
  off-screen" subsection to `docs/networking.md`, grounded and cited as
  above, between the existing "httpd has no reset handling" section and
  the hardcoded-`g_our_ip` paragraph it already had. Doc-only change, no
  kernel logic touched. Re-ran the citation-range check across `README.md`
  + all of `docs/*.md`: 681 citations, 0 out of range. Re-ran the
  link-resolution check: 0 broken (same pre-existing false-positive
  anchors noted in the 2026-10-22/23/24 entries above, unchanged by this
  pass).

## Doc quality (found 2026-10-26, not yet done)
- [x] `docs/architecture.md`'s build-pipeline section gave `check()` a single
  summarizing clause ("re-parses that ELF's header to confirm it's a valid
  32-bit multiboot image") even though the function validates considerably
  more than that. Found 2026-10-26: every unchecked backlog item was still
  an explicitly out-of-scope code/build.py-behavior/QEMU-test/repo-structure
  follow-up (re-read `BACKLOG.md` in full to confirm), a fresh zero/one-caller
  `fn`-call-site grep across `kmain.mx`+`net/*.mx`+`programs/*.mx` (the same
  technique prior passes used to find `fs_create`/`draw_tab`/`heap_used`/
  `font_data.mxinc`/`net/dns.mx`/the `net/endian.mx` cluster) and the same
  grep's `.py`-file variant (across `build.py`/`mkfs.py`/`test*.py`) both
  turned up nothing new, and `kmain.mx`'s only commit since the last citation
  audit (`ccb6165`, `switch_app`'s stale tab-highlight comment, 2026-10-21)
  was confirmed line-count-neutral (single line swapped for single line) so
  no citation drift followed from it. Read `check()` (`build.py:158`-`190`)
  in full instead: its `require()` closure raises via `sys.exit` rather than
  `assert`, specifically so `python -O` can't silently skip validation
  (`build.py:163`-`166`); it checks the ELF magic bytes, `ELFCLASS32`, and
  `e_machine == EM_386` (`build.py:168`-`171`) before even looking for a
  multiboot header; and the multiboot check itself scans every 4-byte-aligned
  offset in the first 8 KiB (the exact bound+alignment the multiboot spec
  requires) rather than assuming the header sits at offset 0, then validates
  the *whole* 12-byte header — `flags == 0x7` and a wrapping checksum, not
  just the magic word (`build.py:173`-`187`) — cross-checked against
  `boot.s:8`-`11`'s `ALIGN|MEMINFO|GRAPHICS` flag bits, which are exactly
  what `flags == 0x7` requires. Done 2026-10-26: expanded the build-pipeline
  section with a new paragraph covering all of this, grounded and cited.
  Doc-only change, no kernel/build.py logic touched. Verified every new
  `file:line` citation by reading the exact cited line(s) directly against
  current source (not just range-checking) and re-ran the citation-range
  check (686 citations, 0 out of range) and link-resolution check (75
  links, 2 broken — the same two pre-existing false-positive anchors noted
  in the 2026-10-22/23/24 entries above, unchanged by this pass) across
  `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-10-27, not yet done)
- [x] `docs/fs-design.md`'s "Status: implemented" note said `mkfs.py` and
  `build.py disk` integration were built, but didn't say that two specific
  details from Section 5.1's original spec actually shipped stricter (or
  more real) than drafted. Found 2026-10-27: every unchecked backlog item
  was still an explicitly out-of-scope code/build.py-behavior/QEMU-test/
  repo-structure follow-up (re-read `BACKLOG.md` in full, top to bottom, to
  confirm — every remaining `- [ ]` names a kernel/assembly/build.py change
  needing a local QEMU boot), and a fresh zero/one-caller `fn`-call-site
  grep across `kmain.mx`+`net/*.mx` (the same technique prior passes used to
  find `fs_create`/`draw_tab`/`heap_used`/`font_data.mxinc`/`net/dns.mx`/the
  `net/endian.mx` cluster) turned up nothing not already flagged. So this
  pass read `mkfs.py` end to end instead, looking for shipped behavior
  Section 5.1's design prose doesn't fully describe. Found two things: (1)
  Section 5.1 calls the "round-trip self-check" a ~10-line *recommendation*,
  but `make()` actually runs it unconditionally on every image it writes
  (`_self_check`, `mkfs.py:140`-`167`, called at `mkfs.py:132`) — it isn't
  optional infrastructure left for later, it's load-bearing today, exiting
  with `mkfs self-check FAILED: ...` if the re-parsed image doesn't match
  what was meant to be written; (2) Section 5.1's validate bullet says only
  "NAME ≤ 23 ASCII chars", but `make()` also requires the name be *printable*
  (rejecting embedded control characters, `mkfs.py:83`-`86`) and rejects a
  name reused across `--add`/`--add-bin` as a duplicate (`mkfs.py:87`-`89`)
  — neither check is in the original spec. Done 2026-10-27: added a new
  paragraph to `docs/fs-design.md`'s top status note covering both, cited
  to the exact lines above. Doc-only change, no kernel/build.py logic
  touched. Verified both new citations by reading the exact cited lines
  directly against current `mkfs.py`, and re-ran the citation-range check
  (689 citations, 0 out of range) and link-resolution check (75 links, 2
  broken — the same two pre-existing false-positive anchors noted in the
  2026-10-22/23/24 entries above, unchanged by this pass) across
  `README.md` + all of `docs/*.md`.

## Doc quality (found 2026-10-28, not yet done)
- [x] README's "Running programs" quickstart demo block only showed
  `exec hello.bin` and `exec ask.bin`, never `exec count.bin` — the third of
  the three sample programs in `programs/` (`hello.mx`, `count.mx`,
  `ask.mx`), fully documented in `docs/programs.md` (which already
  describes all three as "print-only, multiple prints, and interactive
  input" at `docs/programs.md:181`-`184`, and cites `count.mx:17` alongside
  the other two at `docs/programs.md:96`) but never demoed in the README
  a reader sees first. Found 2026-10-28: every unchecked backlog item was
  still an explicitly out-of-scope code/build.py-behavior/QEMU-test/
  repo-structure follow-up (re-read `BACKLOG.md` in full, top to bottom, to
  confirm — every remaining `- [ ]` names a kernel/assembly/build.py change
  needing a local QEMU boot), and a fresh zero/one-caller `fn`-call-site
  grep across `kmain.mx`+`net/*.mx`+`programs/*.mx` (the same technique
  every prior pass used to find `fs_create`/`draw_tab`/`heap_used`/
  `font_data.mxinc`/`net/dns.mx`/the `net/endian.mx` cluster) turned up
  nothing not already flagged. A direct read of `test.py` end to end (the
  shared test harness, not yet read in full by name in any prior entry)
  also turned up nothing undocumented — `docs/testing.md`'s "harness API"
  section already covers `key_name`'s shift-symbol mapping, the
  `KEY_HOLD_MS`/`KEY_GAP_S` timing requirement, and the `memsave`/`xp`
  screendump fallback, all verified still accurate against current
  `test.py`. Re-read `test_gfx.py` end to end too and re-verified
  `docs/testing.md`'s existing note that its per-app tab-highlight
  assertions (`test_gfx.py:105`-`140`) don't match any current
  `draw_topbar()` behavior (`kmain.mx:467`-`473`, `draw_tab()` still
  unused at `kmain.mx:452`-`462`, `switch_app()`'s call site still
  `kmain.mx:2845`) — still accurate, no new drift. With those avenues
  exhausted, this pass instead diffed README's example commands against
  `programs/`'s actual file listing and found the `count.bin` gap above.
  Done 2026-10-28: added one line to the quickstart's `exec` demo block,
  between `hello.bin` and `ask.bin` (matching their build order from
  `_program_sources()`'s glob and the ordering already used in
  `docs/programs.md:96`'s three-way citation), with a comment taken
  directly from `count.mx`'s own header ("proving more than one program
  builds and runs", `programs/count.mx:1`) rather than inventing new
  wording. Doc-only change (`README.md`'s demo code block), no kernel/
  build.py logic touched. Re-ran the citation-range check across
  `README.md` + all of `docs/*.md`: 690 citations, 0 out of range (this
  change adds no new citation or link, so the link-resolution check was
  not re-run — unchanged from the 2026-10-27 pass's count).

## Doc quality (found 2026-10-29, not yet done)
- [x] `docs/fs-design.md`'s mkfs.py coverage already documented the
  self-check and the stricter-than-spec name validation (2026-10-27 entry
  above) but never looked at `--add`/`--add-bin`'s own `HOST[:NAME]` spec
  parser, `_parse_add` (`mkfs.py:43`-`56`) — a real function with a
  docstring that only states its intent, not its edge cases. Found
  2026-10-29: every unchecked backlog item was still an explicitly
  out-of-scope code/build.py-behavior/QEMU-test/repo-structure follow-up
  (re-read `BACKLOG.md` in full, top to bottom, to confirm — every
  remaining `- [ ]` names a kernel/assembly/build.py change needing a local
  QEMU boot), and a fresh zero/one-caller `fn`-call-site grep across
  `kmain.mx`+`net/*.mx` (the same technique prior passes used to find
  `fs_create`/`draw_tab`/`heap_used`/`font_data.mxinc`/`net/dns.mx`/the
  `net/endian.mx` cluster) turned up only `fs_mtime`, already covered by
  the 2026-09-06 entry — nothing new there. So this pass read `mkfs.py` end
  to end instead (the host-side script, not yet read fully for undocumented
  quirks beyond its CLI/self-check/validation surface, already covered).
  `_parse_add`'s own docstring says only "a colon at index 1 is a Windows
  drive letter (C:\...), not a separator, so only a later colon splits" —
  read as a spec of intent, not a list of what it actually does on
  unusual input. Ran the function directly (not just read it) against a
  handful of specs to confirm two edge cases it does not warn about: (1) a
  one-character `HOST` followed by a colon (e.g. `x:y`) is *not* split —
  `"x:y".rfind(":")` is `1`, and the `idx > 1` guard meant only to exempt a
  Windows drive letter also excludes this, so `--add x:y` tries to open a
  host file literally named `x:y` rather than host `x` seeded as `y`; (2) a
  `HOST` longer than one character that itself contains a colon anywhere
  past index 1 — legal in a Unix filename, not a Windows drive letter — *is*
  split on it, so `--add sub:dir/host.txt` parses as host `sub` / name
  `dir/host.txt`, not a file named `sub:dir/host.txt`. Also traced that
  neither case is reachable from anything `build.py` runs itself:
  `ensure_disk()`'s one call into `mkfs.make()` passes `adds`/`bins` as
  `(host, name)` tuples (`build.py:365`), and `make()`'s loop uses a tuple
  directly without going through `_parse_add` at all (`mkfs.py:82`) — so
  both quirks only matter to someone typing `--add`/`--add-bin` directly at
  the command line with an unusual filename. Done 2026-10-29: added a new
  paragraph to `docs/fs-design.md`'s mkfs.py coverage, right after the
  existing self-check/validation paragraph, cited as above. Considered also
  expanding `_parse_add`'s own docstring in `mkfs.py` (comment-only, in
  scope) but reverted that edit after noticing it would add 3 lines to the
  docstring, shifting every citation to `mkfs.py` below line 48 in this doc
  and possibly elsewhere by +3 — not worth the drift risk for a
  comment-only clarification already covered in the doc; left the source
  untouched. Doc-only change (`docs/fs-design.md`), no kernel/build.py
  logic touched. Re-ran the citation-range check across `README.md` + all
  of `docs/*.md`: 692 citations, 0 out of range. Re-ran the link-resolution
  check: 75 links, 2 broken (the same two pre-existing false-positive
  anchors noted in the 2026-10-22/23/24 entries above — `fs-design.md`'s
  own `#26-deletion--documented-limitation` slug and
  `architecture.md#the-desktop--window-manager` — unchanged by this pass).

## Doc quality (found 2026-10-30, not yet done)
- [x] `docs/settings.md`'s "Read-only sections only display kernel state"
  paragraph and its "Three rows worth calling out as not-quite-live-data"
  follow-up (PS/2 keyboard, Power, Heap) never covered Privacy & security
  (`settings_privacy`, `net/settings.mx:258`-`267`), which turns out to be
  the biggest exception of all. Found 2026-10-30: re-read `BACKLOG.md` in
  full top to bottom (every remaining `- [ ]` is still an explicitly
  out-of-scope kernel/assembly/build.py/repo-structure change needing a
  local QEMU boot), re-ran the zero/one-caller `fn`-call-site grep across
  `kmain.mx`+`net/*.mx`+`programs/*.mx` (nothing new beyond the cluster
  already flagged in prior entries), and checked the two links the
  2026-10-22/23/24/27/29 passes kept logging as "pre-existing false
  positives" — confirmed both really are false positives by computing
  GitHub's own slug rule by hand against the current headers (`## 2.6
  Deletion — documented limitation` and `## The desktop / window manager`);
  nothing to fix there. With those avenues exhausted, read `net/settings.mx`
  end to end looking for a section the existing per-page audits (hardware,
  accounts, architecture) hadn't individually checked against its own doc's
  general claims, and found `settings_privacy()`: of its six displayed
  rows, only "File permissions" reads a real global (`g_fs_ok`, `:261`) —
  "Camera access", "Microphone access", and "Location services"
  (`:262`-`264`) are hardcoded literal strings with no probe behind them at
  all (confirmed by grepping the whole repo for `camera`/`microphone`/
  `location`: zero driver code anywhere). The microphone row is the
  concrete, demonstrable case: it always prints `"No audio device"` even
  when `g_hw_audio` is `true`, which the Hardware page's own "Audio
  controller" row (`net/settings.mx:296`) shows as "Yes" the moment
  `hw_scan_pci()` PCI-detects a real AC'97 controller (`net/hardware.mx:28`)
  — so Settings' own two pages can disagree about whether this machine has
  audio hardware, depending which one you read. Done 2026-10-30: rewrote
  `docs/settings.md`'s "Three rows" paragraph to "Four rows" and added this
  one, cited as above, right where the doc already lists the other
  not-quite-live-data exceptions to its own "read-only means kernel state"
  claim. Doc-only change, no kernel/build.py logic touched. Re-ran the
  citation-range check across `README.md` + all of `docs/*.md`: 694
  citations, 0 out of range (no new links added, so link-resolution count
  is unchanged from the 2026-10-29 pass: 75 links, 2 broken — the same two
  confirmed false positives above).

## Doc quality (found 2026-10-31, not yet done)
- [x] README's "A real bootable ISO" section never mentioned that
  `python build.py run-iso`'s QEMU window behaves differently from
  `run`/`window`'s. Found 2026-10-31: re-read `BACKLOG.md` in full top to
  bottom (every remaining `- [ ]` is still an explicitly out-of-scope
  kernel/assembly/build.py-behavior/QEMU-test/repo-structure change needing
  a local QEMU boot — confirmed again, matching every prior daily pass's
  finding), re-ran the zero/one-caller `fn`-call-site grep across
  `kmain.mx`+`net/*.mx`+`programs/*.mx` (nothing new beyond the cluster
  already flagged in prior entries, including the two accessors inside the
  already-dead `net/dns.mx` — `dns_id`/`dns_ancount`, both unused even by
  the file's own `dns_first_a`, which re-reads `ancount` inline instead of
  calling `dns_ancount` — too thin on its own to be worth a doc change), and
  spot-checked a sample of already-audited citations across
  `docs/networking.md`/`docs/settings.md`/`docs/hardware.md` (all still
  exact, no new drift). With those avenues exhausted, read `build.py` end
  to end instead — the one file whose individual functions (`build`,
  `check`, `iso`, `build_program`, `ensure_disk`, `disk`, `_run`, `run_iso`)
  have each been covered by name in prior passes, but never diffed against
  each other side by side. Found that `_run(fullscreen)` (`build.py:403`-
  `421`, used by both `run` and `window`) always passes `-display
  gtk,zoom-to-fit=on,show-menubar=off` (`build.py:410`-`412`) and adds
  `-full-screen` for `run` specifically (`build.py:413`-`414`), but
  `run_iso()` (`build.py:377`-`384`) passes neither — its QEMU invocation
  is exactly `[qemu, "-cdrom", ISO, "-hda", DISK]` (`build.py:384`), no
  `-display` argument at all — so `run-iso` boots in QEMU's own default
  display backend and window size, menu bar included, and is never
  fullscreen, unlike `run`. Confirmed `test_gfx.py` is unaffected and
  doesn't share this gap: it calls `build.iso()` directly (not
  `run_iso()`) and launches its own separate, already-documented
  `-display none -monitor stdio` headless QEMU invocation
  (`test_gfx.py:63`, cited in `docs/testing.md`). Done 2026-10-31: added a
  new paragraph to README's ISO section, right after the existing boot
  transcript, citing all of the above and cross-linking to
  `docs/testing.md` for the third, headless QEMU path. Doc-only change
  (`README.md`), no kernel/build.py logic touched. Re-ran the
  citation-range check across `README.md` + all of `docs/*.md`: 699
  citations, 0 out of range. Re-ran the link-resolution check: 76 links, 0
  missing targets (the new `docs/testing.md` link added by this pass
  resolves; anchor-level resolution for the two previously-confirmed
  false-positive slugs was not re-verified this pass since neither doc
  touched by this change).

## Doc quality (found 2026-11-01, not yet done)
- [x] `docs/settings.md`'s "Four rows worth calling out as not-quite-live-data"
  paragraph covered row-level exceptions to its own "read-only sections only
  display kernel state" claim (PS/2 keyboard, Power, Heap, Privacy's three
  device rows) but missed two sidebar sections that are exceptions at the
  *whole-section* level. Found 2026-11-01: re-read `BACKLOG.md` in full top
  to bottom (every remaining `- [ ]` is still an explicitly out-of-scope
  kernel/assembly/build.py/repo-structure change needing a local QEMU boot —
  confirmed again), re-ran the zero/one-caller `fn`-call-site grep across
  `kmain.mx`+`net/*.mx`+`programs/*.mx` (same technique as every prior pass;
  turned up nothing beyond the already-flagged cluster), and read `mkfs.py`
  end to end for anything past the `--add`/`--add-bin` parser already
  covered (2026-10-29) — nothing new there either. With those avenues
  exhausted, read `net/settings.mx` end to end section by section (the same
  method the 2026-10-30 pass used to find the Privacy page) and found
  `settings_apps()` (`:248`-`256`) and `settings_update()` (`:300`-`309`)
  read no kernel state at all: every line in both is a `settings_text()` call
  on a literal string constant (Apps' "F1 command shell"/"Install/uninstall:
  Not supported yet"; Update & About's "Version: 1.0 development"/
  "Architecture: x86 32-bit"/etc.) — confirmed by reading every line of both
  functions for a `g_`-prefixed read; the only one found is `g_accent` in
  `settings_update()` (`:302`), which only colors the "MORT OS" heading, not
  any displayed value. This is a sharper exception than Privacy's (which
  still had one real field, `g_fs_ok`): it contradicts
  `settings_diagnostics()`'s own closing line, "All values are read directly
  from kernel state." (`:330`), one screen over in the same sidebar. Done
  2026-11-01: added a new paragraph to `docs/settings.md` right after the
  existing "Four rows" paragraph, cited as above. Doc-only change
  (`docs/settings.md`), no kernel/build.py logic touched. Re-ran the
  citation-range check across `README.md` + all of `docs/*.md`: 698
  citations, 0 out of range. Re-ran the link-resolution check (path-level
  only, not anchor-level): 76 links, 0 broken.

## Doc quality (found 2026-11-02, not yet done)
- [x] `net/netcfg.mx:10`-`16`'s header comment, directly above
  `g_our_mac`'s declaration, misattributed `g_our_ip`'s initializer to
  `g_our_mac`. Found 2026-11-02: re-read `BACKLOG.md` in full (every
  remaining `- [ ]` is still an out-of-scope kernel/assembly/build.py/
  repo-structure change needing a local QEMU boot, matching every prior
  day's finding), re-ran the zero/one-caller `fn`-call-site grep across
  `kmain.mx`+`net/*.mx`+`programs/*.mx` with a small Python script instead
  of ad hoc greps (confirmed the exact same already-flagged cluster —
  `heap_used`, `fs_create`, the `net/dns.mx` quartet, `swap16`/`hton*`/
  `ntoh*`, `arp_build_request`, `mac_eq`/`eth_dst`, `rtl_send_hello`, and
  the four `*_verify` functions plus `icmp_build_echo_request`/
  `tcp_window`/`tcp_payload`/`udp_src_port` — nothing new), wrote a Python
  citation-range checker (every `` `path:N` ``/`` `path:N`-`M` `` in
  `README.md`+`docs/*.md`+`BACKLOG.md` against each source file's real line
  count) instead of doing it by eye — 1252 citations, 0 out of range — and
  a matching link-resolution checker — 76 links, 0 missing — both clean.
  Re-read `docs/hardware.md` (untouched since 2026-09-27, the stalest doc)
  and `docs/testing.md`/`docs/programs.md`/`docs/memory-map.md` end to end
  against current source; all citations and claims still held exactly,
  including the `settings_storage`/`settings_update` 0 KiB heap fields and
  the shell command table's 40-command dispatch chain (re-diffed against
  `run_command_impl`'s actual `if streq`/`starts_with` chain, line by
  line — exact match, nothing added or removed since). With all of that
  turning up nothing new, read every `net/*.mx` file end to end once more,
  file by file, specifically looking at header/declaration comments rather
  than function bodies (the angle not yet tried this way). Found that
  `net/netcfg.mx`'s header comment for `g_our_mac`/`g_our_ip` (added
  2026-08-23 to replace stale "M3 milestone" language, see that date's
  entry above) opens "Our MAC is learned from the card at init (rtl_mac).
  This initializer is QEMU's default SLIRP guest address" — but
  `g_our_mac`'s actual initializer, one line below, is `[0; 6]` (all
  zero); the SLIRP-guest-address fact (`10.0.2.15`) belongs to
  `g_our_ip`'s initializer on the *next* line, not `g_our_mac`'s. Confirmed
  `g_our_mac` really does stay all-zero until `net_dhcp()` runs: `rtl_mac`/
  `net_set_mac` are called nowhere except `net/netapp.mx:55`-`56`, inside
  `net_dhcp()` itself (not at `kmain()` boot), so `g_our_mac` is `[0; 6]`
  both at boot and until the shell runs `net` or Settings' network page
  reconnects. `docs/networking.md:167`-`168` already states the SLIRP-
  address fact correctly, attributed to `g_our_ip` with the right line
  citation (`net/netcfg.mx:18`) — only the source comment itself had the
  misattribution, and it doesn't quote that comment, so this bug never
  reached the docs. Done 2026-11-02: rewrote `net/netcfg.mx:10`-`16` to
  state each global's real initializer and lifecycle separately (kept it
  at exactly 7 lines, so `g_our_mac`/`g_our_ip` stay at `:17`/`:18` and
  `net_handle_frame` stays at `:35`, matching every existing citation to
  this file in `docs/networking.md` and `BACKLOG.md`); added the new
  `net/netapp.mx:55`-`56` citation for where `g_our_mac` is actually set.
  Comment-only change (`net/netcfg.mx`), no kernel logic touched — the
  `let` initializers themselves are untouched. Re-ran both checker scripts
  after the edit: 1252 citations (same count, since this was a comment
  rewrite with no net citation added/removed in `docs/*.md`/`README.md`/
  `BACKLOG.md` — the new citation is inside the fixed comment itself), 0
  out of range; 76 links, 0 missing.

### Follow-ups found but not actioned (still doc-shaped work, left for tomorrow)
- [ ] None found today beyond the fix above — every other avenue checked
  this pass (citation/link automation, `hardware.md`/`testing.md`/
  `programs.md`/`memory-map.md` re-reads, the shell dispatch re-diff, the
  unused-function re-scan) came back clean. If tomorrow's pass also comes
  up empty after re-trying all of the above, the next untried angle is
  reading every remaining `net/*.mx` file's *inline* (mid-function)
  comments the same way this pass read header/declaration comments, since
  that's the one category not yet swept this systematically.

## Doc quality (found 2026-11-03, not yet done)
- [x] `net/tcp.mx:5`'s header comment said the TCP connection state machine
  "lives in the demo" — but there is no entity named "the demo" anywhere in
  the source (confirmed by grepping `demo` across every `*.mx`/`*.py`/`*.md`
  file; the only other hits are an unrelated `rtl8139.mx` comment about
  promiscuous mode and the `crash` shell command's exception-reporting demo).
  Found 2026-11-03 following up on the 2026-11-02 entry's suggested next
  angle (every remaining `- [ ]` item re-confirmed as an out-of-scope
  kernel/build.py/QEMU-test change; read every `net/*.mx` file end to end
  looking at both header and inline comments). The state machine the comment
  means actually lives in `net_httpd` (`net/netapp.mx:176`-`260`) — confirmed
  it's the only caller of `tcp_build`/`tcp_checksum` outside `net/tcp.mx`
  itself (grep for both names), and that no host-test script
  (`test.py`/`test_fs.py`/`test_exec.py`/`test_gfx.py`) touches TCP/DHCP/DNS
  at all — this stack has no Python-side harness, so "the demo" couldn't
  have meant a test script either. `docs/networking.md:30` already
  paraphrases this comment correctly ("that state machine lives inline in
  `net_httpd`"), so the vague wording was source-comment-only and never
  reached the docs. Done 2026-11-03: changed `net/tcp.mx:5` to name
  `net_httpd` directly instead of "the demo"; kept the surrounding
  paragraph's wrapping so lines 3-4 and 6 are untouched and every other line
  in the file's header comment keeps its line number, matching the existing
  `net/tcp.mx:4`-`6`/`:18`/`:38`/`:39`/`:55`/`:76` citations in
  `docs/networking.md`. Comment-only change, no kernel/net logic touched.
  Ran a citation-range checker (1111 `` `path:line` `` citations across
  `README.md`+`docs/*.md`+`BACKLOG.md`, each checked against its target
  file's real line count — one pre-existing false positive, a bare
  `` `count.mx:17` `` mid-sentence cross-reference in `BACKLOG.md:1720`'s
  prose rather than a real citation, not introduced by this pass) and a
  link-resolution checker (66 markdown links across `README.md`+`docs/*.md`,
  0 broken).

### Follow-ups found but not actioned (still doc-shaped work, left for tomorrow)
- [x] The rest of `net/*.mx`'s inline (mid-function) comments are still
  unswept beyond `net/tcp.mx`'s header — this pass only got through reading
  every file once for header/declaration-level issues before finding the
  `net/tcp.mx:5` fix above and stopping (one fix per day). `net/dhcp.mx`,
  `net/dns.mx`, `net/rtl8139.mx`, `net/settings.mx`, and `net/hci_usb.mx`
  (the largest, least-recently-touched files) are the best candidates for
  tomorrow's inline-comment pass. Done 2026-11-04: read `net/dhcp.mx` and
  `net/dns.mx` end to end (both clean — no fix found) and found a real one
  in `net/rtl8139.mx`; see the entry below. `net/settings.mx` and
  `net/hci_usb.mx` are still unswept.

## Doc quality (found 2026-11-04, not yet done)
- [x] `net/rtl8139.mx:56`-`60`'s register-offset table (above `rtl_init`)
  mislabeled I/O port `0x30` as a second, garbled copy of the TX descriptor
  address register ("TSAD0reg 0x20+4*n") when the code at `net/rtl8139.mx:105`
  actually writes `0x30` as `RBSTART`, the receive-ring start address (see
  the "Point the card at our receive ring" comment one line above it). The
  table also listed `0x3E ISR` (interrupt status) even though this driver
  is polled, not interrupt-driven — a grep for `0x3E`/`ISR`/`IMR` across
  `net/rtl8139.mx` turns up nothing but that one comment line — while
  omitting two registers the driver does read/write: `CAPR` at `0x38`
  (`net/rtl8139.mx:159`, returning a received packet to the card) and `RCR`
  at `0x44` (`net/rtl8139.mx:111`, receive-mode configuration). Found while
  sweeping `net/*.mx` inline comments per yesterday's follow-up note (read
  `net/dhcp.mx` and `net/dns.mx` first; both already accurate, no fix
  needed there). Done 2026-11-04: rewrote the four-entry table to list the
  registers the driver actually touches (`IDR0..5`, `TSD0`, `TSAD0`,
  `RBSTART`, `CR`, `CAPR`, `RCR`, `CONFIG1`), each checked against its real
  `outb`/`outw`/`outl`/`inb` call site in this file. Kept the replacement at
  exactly 5 lines (1 header + 4 table rows, same as before) so every
  citation to code below it — `rtl_init` at `net/rtl8139.mx:63`,
  `rtl_poll_rx` at `:128`, `rtl_transmit` at `:174`, `rtl_send_hello` at
  `:196`, all cited from `docs/networking.md` — stayed correct without
  needing a separate fix. Comment-only change, no kernel/net logic touched.
  Ran a citation-range checker (698 `` `path:line` `` citations across
  `README.md`+`docs/*.md`, 0 out of range) and a link-resolution checker (76
  markdown links across the same files, 0 broken).

### Follow-ups found but not actioned (still doc-shaped work, left for tomorrow)
- [x] `net/settings.mx` (623 lines, the largest file in `net/`) and
  `net/hci_usb.mx` (216 lines) are the two `net/*.mx` files still unswept
  for inline (mid-function) comment accuracy — this pass only got through
  `net/dhcp.mx`, `net/dns.mx`, and (finding the fix above) `net/rtl8139.mx`
  before stopping at one fix for the day. Done 2026-11-05: read both files
  in full. Both are clean — `net/settings.mx` has almost no inline
  comments to begin with (just the header block and one note above
  `settings_matches`), and every one of them already matches current
  source (re-verified the `g_settings_view` 0-5 comment against
  `settings_draw`'s actual dispatch, `net/settings.mx:444`-`449`, and the
  `build.py:113`-`121` glue-loop citation in the header against current
  `build.py`); `net/hci_usb.mx` has only two comments (the file header and
  the `net/hci_usb.mx:205` "polling until IRQ support is added" line) and
  both still hold. No fix found in either file.

## Doc quality (found 2026-11-05, not yet done)
- [x] With no inline-comment drift left in `net/settings.mx`/`net/hci_usb.mx`,
  this pass widened the search to re-verifying every citation in
  `docs/hardware.md` against current source (the same file-by-file
  citation audit used on `docs/shell.md`/`docs/architecture.md`/
  `docs/accounts.md`/`README.md` in the 2026-08-27/28/29 passes, which
  explicitly never got to `docs/hardware.md` itself). Found one stale
  citation, the same recurring +4-line drift: `docs/hardware.md:67` said
  `usb_boot_init()` is called from `kmain()` at `kmain.mx:3616`, but the
  real call site (confirmed by reading `kmain.mx:3620` directly, and by
  grep — the only other call to `usb_boot_init` is its own `fn` line in
  `net/hci_usb.mx:195`) is `kmain.mx:3620`. `README.md:50` already has the
  correct `kmain.mx:3620` for the same call site (fixed in the 2026-08-29
  pass), so this was `docs/hardware.md`'s own independent, never-audited
  copy of the same fact drifting out of sync — not a re-regression of an
  already-fixed line. Every other citation in `docs/hardware.md` was
  checked directly against current source (`net/hardware.mx`,
  `net/hci_usb.mx`, `net/audio.mx`, `net/settings.mx`, `kmain.mx`'s boot
  sequence around `init_pit()`/`asm("sti")`) and all were already
  accurate. Done 2026-11-05: fixed the one line (`3616` -> `3620`).
  Doc-only change, no kernel logic touched. Ran a citation-range checker
  (699 `` `path:line` `` citations across `README.md` + all `docs/*.md`,
  0 out of range) and a link-resolution checker (76 markdown links, 0
  broken).

### Follow-ups found but not actioned (still doc-shaped work, left for tomorrow)
- [x] The file-by-file citation-drift audit (2026-08-27 through
  2026-08-29, plus this pass's `docs/hardware.md` sweep) still hasn't
  covered `docs/memory-map.md`, `docs/fs-design.md`, `docs/programs.md`,
  or `docs/networking.md` — each needs the same direct
  read-the-actual-cited-line verification (not just the range-check
  script, which only catches a citation pointing past a file's end, not
  one pointing at the wrong *existing* line). `docs/networking.md` is
  probably the highest-value next target: it's the longest undotted doc
  and cites five different `net/*.mx` files plus `kmain.mx`, so has the
  most surface for exactly this kind of drift. Done 2026-11-06
  (`docs/networking.md` only, per this item's own recommendation to start
  there — `docs/memory-map.md`, `docs/fs-design.md`, and
  `docs/programs.md` are still unaudited by this method and split out as
  a new follow-up below): read every one of `docs/networking.md`'s ~90
  `file:line` citations directly against current source — `net/endian.mx`,
  `net/checksum.mx`, `net/rtl8139.mx`, `net/eth.mx`, `net/arp.mx`,
  `net/ip.mx`, `net/icmp.mx`, `net/udp.mx`, `net/dhcp.mx`, `net/dns.mx`,
  `net/tcp.mx`, `net/http.mx`, `net/netcfg.mx`, `net/netapp.mx`, and the
  `kmain.mx`/`net/settings.mx` call sites in the "What `net` and `httpd`
  actually do" section — rather than just range-checking. Found one real
  drift, the same off-by-one-line pattern as prior passes: the sentence
  "at which point `net_set_ip` records the leased address and prints
  `DHCP: bound to <ip>`" cited `net/netapp.mx:96`-`100`, but the
  `net_set_ip(dhcp_yiaddr(dhcp))` call it names is actually on line 95 (the
  range started one line after the call it was supposed to cover; lines
  96-100 are only the subsequent `net_ip_to_str`/print calls). Caught by
  cross-checking against `net/netcfg.mx:14`-`16`'s own header comment,
  which independently cites the same call as `net/netapp.mx:95` and is
  correct. Fixed by widening the range to `95`-`100`. Every other citation
  in the file — including the detailed body-line citations inside
  `net_dhcp`, `net_httpd`, `dhcp_find_option`, `dns_first_a`, and
  `httpd_xmit` — matched current source exactly. Doc-only change, no
  kernel/net logic touched. Re-ran the citation-range checker (698
  `` `path:line` `` citations across `README.md` + all `docs/*.md`, 0 out
  of range) and the link-resolution checker (88 markdown links, 0
  broken).

## Doc quality (found 2026-11-06, not yet done)
- [x] The file-by-file citation-drift audit still hasn't covered
  `docs/memory-map.md`, `docs/fs-design.md`, or `docs/programs.md` —
  `docs/networking.md`, `docs/hardware.md`, `docs/shell.md`,
  `docs/architecture.md`, `docs/accounts.md`, and `README.md` are now
  done (2026-08-27 through 2026-11-06); these three are what's left.
  Each needs the same direct read-the-actual-cited-line verification,
  not just the range-check script. Found 2026-11-06 while finishing the
  `docs/networking.md` pass. Partial progress 2026-11-07
  (`docs/memory-map.md` only, per this item's own ordering —
  `docs/fs-design.md` and `docs/programs.md` are still unaudited by this
  method and split out as a new follow-up below): read every one of
  `docs/memory-map.md`'s ~45 `` `file:line` `` citations directly against
  current `kmain.mx`/`linker.ld`/`boot.s`/`net/settings.mx` source,
  including the full kernel-heap section this doc added after its own
  2026-08-30 audit (predating that pass, so never checked this way).
  Found one real drift: the "`mem` has no caller wired to `heap_used`"
  paragraph cited `mem` at `kmain.mx:2127` — that line is real (the shell
  dispatch's `if streq(cmd, "mem")` condition) but, unlike `docs/shell.md`'s
  own `mem` row (`kmain.mx:2127, kmain.mx:917` — both the dispatch line
  *and* the function), this doc cited only the dispatch line while
  describing what the function itself does ("reports total RAM from the
  multiboot memory map"), so a reader following the citation lands on a
  one-line `if` and not the 26-line function the sentence is actually
  about. Confirmed `fn mem()` runs `kmain.mx:917`-`942` (closing brace at
  942) by reading it in full. Fixed the citation to `kmain.mx:917-942`.
  Every other citation checked out exactly, including ones that looked
  likely to have drifted: the whole syscall-mailbox field table
  (`kmain.mx:1779`-`1920`), `SECBUF`/`TABCACHE`/`FILEBUF` and all of their
  usage-site citations (`kmain.mx:1698`-`2690`), the `kmalloc`/`kfree`/
  `heap_used`/`heap_init` ranges (`kmain.mx:1031`-`1131`), `memtest`'s
  allocation-size math (`kmain.mx:980-981`, `1066`, `1003-1004`), both
  Settings heap-display citations (`net/settings.mx:233-234`, `320`,
  `325-326` — both exact, byte offsets and all), the boot-stack note
  (`boot.s:33-37`), and all three markdown links/anchors in this doc
  (`programs.md#typing-a-long-answer-to-syscall-4-corrupts-the-row-below-it`,
  `settings.md`, `architecture.md#the-desktop--window-manager`). Doc-only
  change, no kernel logic touched.

## Doc quality (found 2026-11-07, not yet done)
- [x] The citation-drift audit above covered `docs/memory-map.md`;
  `docs/fs-design.md` and `docs/programs.md` are the two docs left in
  the original 2026-11-06 list. Same method: read every `` `file:line` ``
  citation's actual cited line against current source, not just a
  range-check. Found 2026-11-07 while finishing the `docs/memory-map.md`
  pass. Done 2026-11-08: read both docs' citations directly against current
  source — `docs/programs.md` (~55 `kmain.mx`/`build.py`/`programs/*.mx`/
  `programs/*.s`/`*.ld` citations, including every syscall-table range,
  `exec_file`/`exec_enter`/`on_syscall`/`read_line`/`print_inline`/
  `kread_line`/`put_cell_at`/`put_index` and all three `programs/*.mx`
  samples) came back with **zero drift** — every single citation matched
  exactly, down to one-line ranges like the 19-character prompt string
  claim (`programs/ask.mx:25`) and the 60-char `kread_line` cap
  (`kmain.mx:2961`). `docs/fs-design.md`'s live intro section (everything
  above "## 0. Verified language ground rules" — the historical Sections
  0-7 below that are pre-implementation design prose kept as-is per this
  doc's own established convention, not live citations, so left untouched
  same as every prior pass) checked out almost as cleanly: ~45 citations,
  one real one-line drift found. `str_copy`'s range was cited as
  `kmain.mx:739`-`748`, but `fn str_copy` (`kmain.mx:739`-`749`) actually
  closes one line later, at 749 — the cited range stopped at the closing
  brace of its inner `while true` loop and missed the function's own
  closing brace. Fixed to `739`-`749`. While verifying this doc's
  `fs_create` dead-code note, also found and fixed a stale citation in
  the *source comment itself* (not a doc file, but in scope as a source
  comment, same as the `net/rtl8139.mx`/`draw_topbar()` comment fixes in
  earlier passes): `fs_create`'s header comment (`kmain.mx:1587`) pointed
  at `write`'s creation path as `kmain.mx:2302-2311`, but that range now
  lands in the *permission-check* branch above it — the real `if i == 64`
  creation block (resolve parent via `fs_parent_of`, call
  `fs_create_full`) is `kmain.mx:2306`-`2316`, a 4-line shift consistent
  with the same untracked-4-line-insertion pattern the 2026-08-27 pass
  found elsewhere in this file. Fixed the comment to cite `2306-2316`;
  confirmed `wc -l kmain.mx` is still 3629 lines before and after (comment
  text length changed by 0 net characters' worth of lines, so no citation
  below it needed adjusting). Re-ran the citation-range checker (698
  `` `path:line` `` citations across `README.md` + all `docs/*.md`, 0 out
  of range) and the link/anchor-resolution checker (76 links, 0 broken).
  This closes out the `docs/memory-map.md`/`docs/fs-design.md`/
  `docs/programs.md` follow-up list in full — every doc in the repo
  (`README.md`, `docs/architecture.md`, `docs/accounts.md`,
  `docs/shell.md`, `docs/hardware.md`, `docs/networking.md`,
  `docs/memory-map.md`, `docs/fs-design.md`, `docs/programs.md`) has now
  had its citations verified line-by-line against current source, not
  just range-checked.

## Doc quality (found 2026-11-10, done same day)
- [x] The entire old GUI (`g_app`, `switch_app`, `draw_tab`, `draw_topbar`,
  `open_launcher`, the Files/Vex/Settings/Terminal app model, the old
  `restore_desktop`/`draw_clock`) was deleted and replaced by the Borehole
  interface (`ui/borehole.mx`, a single `g_scene` full-screen state
  machine) on 2026-11-08 — the same day as this backlog's last entry above
  — by the merged `feat/gui-remake` branch (`git log`: `95770a7 Borehole:
  delete the old GUI and build the drill-site start screen` through
  `5c51c57 Merge feat/gui-remake: replace the whole GUI with Borehole`,
  with docs updated in the same merge by `84ed1ba Docs: describe the
  Borehole interface and replace the old UI images`). That doc update
  missed one sentence: `docs/architecture.md`'s "What isn't here" section
  still said "no window-manager abstraction beyond the four hardcoded
  `g_app` slots described above" — `g_app` no longer exists anywhere in
  the source (confirmed by grep across `kmain.mx`/`ui/borehole.mx`/
  `net/*.mx`: 0 hits), and nothing "above" in the doc describes it either
  (the section above it, "The Borehole interface", already correctly
  describes `g_scene` instead, added in the same `84ed1ba` commit — so
  this one sentence was the one spot that commit's own rewrite didn't
  reach). Found 2026-11-10 while doing the daily unchecked-item review:
  every currently-unchecked item was an explicitly out-of-scope
  code/build.py/QEMU-test change *except* that this review also re-ran the
  "does this item's cited function still exist" check (grep every
  function name named in an unchecked item against current source) for
  the first time since the GUI rewrite landed, since the daily process
  had not yet accounted for a rewrite this size. Done 2026-11-10: fixed
  the sentence to describe the real model — "no window manager or
  multiple apps — just the single `g_scene` full-screen state machine...
  (`g_scene`, `ui/borehole.mx:38`; the eight `SC_*` scene constants,
  `ui/borehole.mx:10-17`)" — and linked it to the "The Borehole interface"
  section above instead of repeating the description. Also went through
  every other currently-unchecked backlog item and the still-open
  "Code follow-ups" sections, grepping each one's named function/variable
  against current source: nine items (the `draw_tab` wire-or-delete call,
  the `run-iso`-opens-the-launcher item, `test_gfx.py`'s old per-app tab
  assertions, the stale `docs/app-vex.png` screenshot item, both
  `vex_page_home`/`vex_page_about` on-screen-string items, the flat
  Files-app-navigation item, the dead `open_launcher()` guard item, and
  the redundant-`draw_clock()`-in-`restore_desktop()` item) all named code
  that is now confirmed gone, so marked each one `[x]` with an inline
  `OBSOLETE 2026-11-10:` note and its own grep/source evidence rather than
  leaving them as live-looking TODOs for code that no longer exists.
  Every other unchecked item (e.g. `fs_mkdir`'s `64`-sentinel overload,
  `rmdir`'s missing permission check, the mode-bits-never-read items,
  `git rm font_data.mxinc`, the non-Windows `iso()` error message) is
  filesystem/account/build.py code untouched by the GUI rewrite and still
  accurately describes current source — left as-is. Doc/backlog-only
  change, no kernel/build.py logic touched.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The post-rewrite source has a *new* unreferenced function the old
  one never had: `restore_desktop()` in `ui/borehole.mx:1836` (comment:
  "Put the shell back on screen at once, from anywhere: no reveal, so a
  caller outside the keyboard path (the serial console) can draw
  immediately after") has exactly one match for its name in the entire
  `.mx` tree — its own `fn` line (grepped `kmain.mx`, `ui/borehole.mx`,
  every `net/*.mx`) — so despite the comment describing an intended
  serial-console caller, nothing currently calls it. Either the serial
  input path (added in the same window by the merged `feat/boot-tests-ci`
  branch, `7159acd`) is meant to call this and doesn't yet, or the comment
  describes a planned caller that hasn't landed. Found 2026-11-10 while
  grounding the `restore_desktop`-related backlog item above. Needs a
  human to trace the actual serial-input handling path and either wire
  this in or confirm it's for a future change, plus a QEMU/serial boot
  test either way — not a doc fix on its own, but worth a doc note once
  the real answer is known.
- [x] `docs/architecture.md`'s own header already discloses that its
  `kmain.mx:NNN` citations "predate the Borehole remake, which removed
  about 735 lines" and that only function *names* are claimed accurate —
  but that disclaimer was written for the GUI deletion specifically; it
  has not been re-verified line-by-line the way `docs/shell.md`/
  `docs/accounts.md`/etc. were in the 2026-08-27 through 2026-11-08
  passes, which all predate this rewrite. The "Orphaned files" section's
  `font_data.mxinc` citation (`kmain.mx:74`-`331`) is one concrete example
  already known to be off (the real `g_font` declaration is now at
  `kmain.mx:81`, confirmed while writing this entry) — but the disclaimer
  means there could be more. A full re-audit of `docs/architecture.md`'s
  citations against current source (same method as the 2026-08-27/28/29
  passes) is the natural next step. `docs/testing.md` was checked while
  writing this entry and is *not* on this list — its `test_gfx.py` section
  is already headed "the Borehole interface" and makes no mention of the
  old per-app tab assertions, so it was updated along with the rest of the
  Borehole docs commit. `docs/shell.md` and `docs/accounts.md` were not
  checked this pass and still cite pre-rewrite `kmain.mx` line numbers for
  shell-command/account functions that `wc -l kmain.mx` confirms moved
  (the file is 3,809 lines now, versus the ~3,629 these two docs' citations
  were last verified against on 2026-08-27/28) — worth the same
  read-the-actual-cited-line check next. Found 2026-11-10. Done 2026-11-11:
  did exactly the re-audit this item called for, `docs/architecture.md`
  only (left `docs/shell.md`/`docs/accounts.md` for a future pass, per this
  item's own scoping). Read every function/line this doc cites directly
  against current source (not a blanket-offset guess — the drift turned
  out non-uniform, e.g. `g_row`/`g_uid` globals hadn't moved at all while
  `g_gfx` 20 lines later had, because new globals were inserted in between)
  and fixed every stale `kmain.mx`/`build.py` citation (both files drifted;
  `boot.s`/`idt.s`/`linker.ld`/`runtime.c`/`net/netapp.mx`/`ui/borehole.mx`
  citations were all still exact, confirmed by reading each cited line, not
  just range-checking). Removed the now-satisfied header disclaimer.
  Found real behavioral drift, not just renumbering, while grounding each
  citation — all fixed in the doc, all from the merged `feat/boot-tests-ci`
  branch (`7159acd`, same day as this backlog's last real entry before
  the GUI rewrite) adding a serial/COM1 input path:
  (1) `on_key()` (`kmain.mx:3688`) is now a thin `key_event(inb(0x60))`
  wrapper — the scancode-to-ASCII/Enter/history logic the doc attributed to
  `on_key()` actually lives in the new `key_event(sc)` (`kmain.mx:3692`),
  which has a second caller, `serial_service()` (`kmain.mx:735`), so a
  command typed over COM1 runs through the identical function as one typed
  on the keyboard — re-attributed every such citation. (2) `kmain()`'s
  tail is no longer `while true { asm("hlt"); }` — it's a loop
  (`kmain.mx:3800-3808`) that re-enables interrupts every iteration
  (`sti; hlt`, or `sti; nop; cli` when `serial_pending()`), disables them
  again, and calls `serial_service()` to drain buffered COM1 bytes — so the
  doc's "the only two `sti`/`cli` calls in the whole kernel" claim (always
  going to be fragile prose) is now flatly wrong; rewrote it to point at
  the actual sites (`kmain.mx:3682` `poweroff`, `ui/borehole.mx:92`
  `ui_fatal`, plus the loop's own toggle) instead of a count, and corrected
  the Execution model/Kernel entry text to describe the loop precisely
  rather than a one-time boot `sti`. (3) `on_syscall()` (`kmain.mx:2574`)
  now dispatches on far more than the "four calls" the doc enumerated —
  file read/write, process queries, directory listing, and kill have all
  been added — so removed the stale enumeration rather than requantify it
  (an exact current count belongs in `docs/programs.md`, not repeated
  here); flagged in the text that `docs/programs.md` itself may now predate
  some of these and is worth checking directly. (4) Found and fixed a
  correctness bug, not just a stale line number: `exec_file`'s own header
  comment (`kmain.mx:2644`-`2646`) says plainly "the image does not go
  through FILEBUF" — confirmed by reading `fs_read_at` (`kmain.mx:2027`-
  `2056`), which stages through SECBUF only — but this doc said `exec`
  "copies a file's bytes from the disk's FILEBUF straight to the fixed
  load address"; fixed to SECBUF, citing both functions. (5) `read_line`
  and `kread_line` now poll `input_wait()` ("PS/2 or COM1" per its own
  comment, `kmain.mx:3570`), not the keyboard alone, so corrected the
  doc's "polling the keyboard ports directly" claim. Also fixed one
  citation this doc's own prose had wrong independent of the rewrite: "The
  Borehole interface" section's **Keys** paragraph said `on_key()` calls
  `ui_on_key(sc)` first, but that call is in `key_event()` (same split as
  above) — fixed. Verified every citation in the rewritten doc resolves
  in-range with a script; verified every markdown link still resolves.

## Doc quality (found 2026-11-11, not yet done)
- [x] `docs/shell.md` and `docs/accounts.md` still cite pre-`feat/boot-tests-ci`/
  pre-Borehole `kmain.mx` line numbers for shell-command and account
  functions — the same re-audit just done for `docs/architecture.md` above
  (read every cited line directly against current source; the drift is
  non-uniform, not a flat offset) is the natural next target. Likely also
  worth the same check for `docs/fs-design.md` and `docs/networking.md`,
  neither of which has been touched by this method yet (`docs/memory-map.md`
  and `docs/programs.md`, the other two named when this item was written,
  are now done — see the two entries below). Carried over from the
  2026-11-10 entry, which named this as the next step; still true after
  today's `architecture.md` pass.

  Partial progress 2026-11-15: did `docs/shell.md` only — it turned out to
  need far more than renumbering, so splitting the two files across two
  days (rather than doing both shallowly in one) kept today's change
  reviewable. `kmain.mx` had grown by ~800 lines since `docs/shell.md`'s
  citations were last correct (three merges: `ffaca90` added argv/exit-
  status/process/file/kill syscalls, `b91ff0b`/`7e09d35`/`b3c3c4e` added
  the COM1 serial console, `dd76371` added disk-error reporting), so almost
  every citation in the file had drifted. Read every citation directly
  against current source (script-checked range pass, then every multi-line
  range read and verified by hand) and fixed all of them, plus five real
  behavioral findings beyond renumbering: (1) a new `serial` shell command
  (`serial_status`, `kmain.mx:554`-`574`) had no row at all — added one;
  (2) `run_command_impl` now has a `try_migrated_program` pre-dispatch
  (`kmain.mx:2873`-`2886`) that runs `/bin/ls.bin`/`/bin/cat.bin`/
  `/bin/echo.bin` instead of the kernel builtins for `ls`/`cat`/`echo`
  whenever the filesystem is mounted and those binaries are executable
  (true on a normal boot) — `docs/programs.md` already documented this
  from the programs side ("Running one" section) but `docs/shell.md` had
  no mention; added a note and marked those three rows builtin-fallback-
  only; (3) `on_key()` is now a 3-line wrapper around `key_event(sc)`,
  which has a second caller (`serial_service()`) so serial-typed commands
  run through identical handling — the "After Enter" section described
  `on_key` directly and needed rewriting around `key_event`; (4) the old
  `g_overlay` flag that let `power`/`lock`/`sleep` skip the post-command
  prompt redraw no longer exists anywhere in the source (confirmed by
  grep) — replaced by the Borehole `g_scene` state machine — so that bullet
  was deleted rather than renumbered. **Left unverified and worth a
  follow-up**: whether/how the terminal's now-unconditional post-Enter
  `draw_prompt()`/`move_cursor()` (`kmain.mx:3734`-`3737`) interacts with a
  scene `ui_open_lock`/`ui_open_terminate`/`ui_open_sleep` just switched to
  — tracing `ui_reveal`/`ui_start`/the per-tick redraw path in
  `ui/borehole.mx` to confirm the scene's own draw wins was out of scope
  for a docs-only pass already this large. (5) `fs_mkdir`'s double-error-
  message bug (separate backlog item above, "Code follow-ups found
  2026-10-04") turned out to already be fixed in source by a human commit
  — rewrote that section of `docs/shell.md` to describe the fix instead of
  the bug, and checked off that backlog item. Also fixed a link this
  rename broke: `docs/fs-design.md`'s `fs_parent_of` paragraph pointed at
  the old section anchor and called the (now-fixed) bug "the sentinel-
  overload bug in `fs_parent_of`", which was already a bit of a stretch
  (the bug was really in `fs_mkdir`'s return value, not `fs_parent_of`
  itself) — retargeted the link and reworded the clause; did **not**
  re-audit the rest of that paragraph's own `kmain.mx:` citations
  (`fs_parent_of` `kmain.mx:1448`-`1490`, its `leaf`/`ppath` buffer writes,
  both call sites' `leaf` declarations), which predate this pass and are
  still stale (`fs_parent_of` is actually at `kmain.mx:1705`-`1747` now) —
  flagged as a follow-up below rather than scope-creeping into a third
  file. Verified every citation in the rewritten `docs/shell.md` resolves
  in-range with a script, and every markdown link across `README.md` +
  all of `docs/*.md` still resolves (the one break this pass caused, the
  `fs-design.md` anchor above, is the one it also fixed).
  **`docs/accounts.md` is still untouched and still stale** — same
  ~800-line drift window applies. Scouted ahead while cross-referencing
  `docs/shell.md`'s account-related rows, so tomorrow's pass can start from
  real numbers instead of re-deriving them: `acct_init` is now
  `kmain.mx:3534`-`3538` (not `2904`-`2908`), `login_default`
  `kmain.mx:3540`-`3543`, `cwd_init` `kmain.mx:3546`-`3561`, `ensure_home`
  `kmain.mx:3629`-`3642`, `hash_pw` `kmain.mx:3494`-`3502`, `acct_add`
  `kmain.mx:3504`-`3519`, `acct_find` `kmain.mx:3521`-`3531`, `can_write`
  `kmain.mx:3607`-`3615`, `dir_owner`/`dir_mode` `kmain.mx:3618`-`3625`,
  `draw_prompt` `kmain.mx:939`-`957`. The account-table globals themselves
  (`g_uid` `kmain.mx:25`, `g_username` `:27`, `g_acct_name` `:29`,
  `g_acct_uid` `:30`, `g_acct_hash` `:31`) have **not** moved — confirmed by
  direct read, so those five citations in `docs/accounts.md` are already
  correct and need no change. The kmain() init-order citation needs
  updating to `kmain.mx:3781`-`3784` for the four calls this doc walks
  through (the order itself — `acct_init`, `ensure_home`, `login_default`,
  `cwd_init` — is unchanged); the "both run at `kmain.mx:3605`-`3606`,
  ahead of `acct_init()`" sentence about `fs_ensure_layout`/`fs_populate_bin`
  needs `kmain.mx:3779`-`3780`. One real rename, not just a line move:
  `lock_ok` no longer exists in `kmain.mx` at all — it moved to
  `ui/borehole.mx:1675`-`1682` as `ui_lock_ok()` (same logic: hashes the
  typed buffer and compares against `acct_find`'s hash for the *current*
  username) as part of the Borehole rewrite. One real behavioral-comment
  fix still needed: `docs/accounts.md`'s "Password entry everywhere" note
  says `kread_line` "polls the keyboard directly" — it actually calls
  `input_wait()` (PS/2 or COM1), the same fix already made to `kread_line`'s
  own source comment on 2026-11-14 but never carried into this doc.
  `kread_line` itself is now `kmain.mx:3565`-`3602` (not `2935`-`2973`).

  Partial progress 2026-11-16: re-audited `docs/accounts.md` against current source using
  yesterday's scouted line numbers as a starting point, then verified every
  one by direct read rather than trusting the scout (same ~800-line,
  non-uniform drift window as `docs/shell.md`). Fixed all 72 `file:line`
  citations in the file. Found two things beyond renumbering: (1) a real
  rename, not just a moved line — `lock_ok` no longer exists in `kmain.mx`;
  it moved to `ui/borehole.mx:1675`-`1682` as `ui_lock_ok()` in the Borehole
  rewrite (confirmed identical logic: hashes the typed buffer, compares
  against `acct_find`'s hash for the *current* username) — updated both the
  "Where the current user shows up" table and the lock-screen paragraph to
  name the real function and file, with a one-line note on the move; (2) the
  doc's "Password entry everywhere" paragraph still said `kread_line` "polls
  the keyboard directly" — the same stale claim already corrected in
  `kread_line`'s own source comment on 2026-11-14, but never carried into
  this doc — fixed to "reads via `input_wait()` (PS/2 or COM1)". While
  reading `kmain.mx:3486`-`3492`'s header comment for the accounts subsystem
  to ground the hash_pw citation, found the identical stale claim a third
  time, in source this time, not a doc: "Password prompts read the keyboard
  directly (kread_line)" — fixed that comment too (comment-only, no behavior
  change), so the 2026-11-14 fix now actually covers every place that made
  the claim. Also fixed two incidentally-stale `build.py` line numbers in
  this doc's `ensure_disk()`/`hello.txt` citation (`build.py:341`-`365` ->
  `387`-`411`) found while re-verifying it; `mkfs.py:122`-`123` was already
  correct, confirmed by direct read. Verified every citation in the
  rewritten doc resolves in-range with a script (502 citations across
  `README.md` + all of `docs/*.md`, 0 out of range) and every markdown link
  resolves (82 local links, 0 broken). `docs/fs-design.md` and
  `docs/networking.md` are still untouched by this method — the other two
  files this item names — and the existing 2026-11-15 `fs-design.md` item
  below (the `fs_parent_of` citation drift) is the next natural target.

  Done 2026-11-19: `docs/fs-design.md` was finished by the 2026-11-17 entry
  below (full-file re-audit), leaving `docs/networking.md` as the only file
  this item named still untouched — did that one today, closing out the
  item. Read every `net/*.mx` citation in the doc directly against current
  source first (`net/endian.mx`, `net/checksum.mx`, `net/rtl8139.mx`,
  `net/eth.mx`, `net/arp.mx`, `net/ip.mx`, `net/icmp.mx`, `net/udp.mx`,
  `net/dhcp.mx`, `net/dns.mx`, `net/tcp.mx`, `net/http.mx`, `net/netcfg.mx`,
  `net/netapp.mx` — every function/line cited) and found all of them still
  exact: unlike `kmain.mx`, none of `net/*.mx` has changed since this doc was
  last written (confirmed via `git log -- net/`, whose only post-dating
  commit, `95770a7`, deleted the unrelated `net/settings.mx` — already
  handled by an earlier pass). The doc's one and only `kmain.mx:` citation
  had drifted, same `feat/boot-tests-ci`/Borehole window as every other doc:
  `run_command_impl`'s `net`/`httpd` dispatch, cited at `kmain.mx:2135`-
  `2142`, is now at `kmain.mx:2937`-`2944` (confirmed by reading
  `run_command_impl`, `kmain.mx:2901`, directly) — fixed. Beyond
  renumbering, re-checked every grep-backed behavioral claim in the doc
  against current source (dead-code lists, the DHCP-options-discarded
  claim, the `TCP_RST`-never-sent claim, the unverified-receive-path claim)
  and found one real drift, not in `net/`: the "Not covered by automated
  tests" section's "`test.py`, `test_fs.py`, `test_exec.py`, `test_gfx.py`"
  list predates two test scripts the `feat/boot-tests-ci` merge added,
  `test_boot.py` and `test_serial.py` (both already documented in
  `docs/testing.md`), and its claim that a grep for `net`/`httpd`/`rtl`/
  `dhcp` across the test scripts "turns up nothing" is now false:
  `test_gfx.py`'s `phase_machine` (`test_gfx.py:455`-`456`) checks that the
  Machine stratum's menu displays the literal text "Connect with DHCP"
  (`ui_machine_label`, `ui/borehole.mx:1407`) — but only as a screen-text
  assertion that the row exists, never pressing Enter on it, so `net_dhcp()`
  itself is still never called by any test. Rewrote the section to name all
  six current test scripts and this one exception precisely, instead of
  silently going stale again next time a test file gets added. (The "Machine
  stratum calls `net_dhcp()`" cross-reference this doc already made, fixed
  by the 2026-11-08 Borehole-docs pass, needed no change — verified against
  `ui/borehole.mx:1521` directly, still accurate.) Verified every citation in
  the file resolves in-range with a script (504 citations across `README.md`
  + all of `docs/*.md`, 0 out of range) and every markdown link resolves (82
  local links, 0 broken) — repo-wide, not just this file.
- [x] `docs/memory-map.md` is internally inconsistent about whether `exec`
  touches FILEBUF: its address table (line 21) lists `FILEBUF` as used by
  "`cat`/`run`/`exec`", but its own "Why exactly these buffers" section
  (lines 111-115) already says `exec`'s reads go through sectors "without
  touching `FILEBUF`." Reading `fs_read_at` (`kmain.mx:2027`-`2056`, the
  function `exec_file` actually calls) confirms the second claim is right
  and the table row is wrong: `exec` stages through SECBUF only. Found
  2026-11-11 while grounding `docs/architecture.md`'s `exec_file` citation
  against the same function. A small, bounded fix for a future pass: drop
  "`exec`" from that table row's use-list (and double-check its citations,
  which weren't re-verified this pass).

  Done 2026-11-12: fixed the FILEBUF row (dropped `exec`, added a clause
  on the SECBUF row pointing at `fs_read_at`/`exec_file` instead, both
  cited), then went further per this item's own "double-check its
  citations" note and re-audited every citation in the file line-by-line
  against current source (same method as the `architecture.md` pass this
  item references) rather than just the one row — the whole file turned
  out to predate the Borehole rewrite, same as `docs/shell.md`/
  `docs/accounts.md` above: every `kmain.mx:` line past roughly line 900
  was stale by a non-uniform amount (e.g. `heap_init`/`kmalloc`/`kfree`
  moved by +237, `read_line` by +386, `exec_enter` by +750), and two
  citations (`net/settings.mx:233-234`/`325-326`/`320`) pointed at a file
  that no longer exists (`net/settings.mx` was deleted with the rest of
  the old Settings app). Read every cited function/line directly against
  current source and fixed all of them — not a blanket offset; verified
  each with a script-checked range pass plus direct reads of every
  function's actual opening/closing brace line (caught and fixed two
  off-by-one function-end citations, `fb_init` and `fs_read_file`, that
  the range check alone wouldn't have flagged). Beyond renumbering, found
  and fixed one real correctness bug in the doc's own prose, not just
  stale lines: the "boot stack" note claimed `exec_enter` "does a plain
  `call`, not a stack switch, so a program that overflows the stack
  corrupts kernel state" — but `exec_enter`'s actual asm
  (`kmain.mx:2641`) saves the kernel's `%esp` to `0x009F001C`, switches
  `%esp` to `0x00A20000` (the top of the program's own stack range) for
  the `call`, and restores the kernel's `%esp` afterward on return, so
  there *is* a stack switch — a program stack overflow runs into its own
  image/bss region (`0x00A00000`-`0x00A10000`), not kernel state. This
  also contradicts `docs/programs.md`'s own (correct, already-cited)
  "the program's own, not the kernel's" line on the same stack, so the two
  docs had been disagreeing with each other, not just with source.
  Rewrote the Settings-app heap-fields bullet entirely: it now describes
  `ui_compose_machine()`'s single "Heap used" row (`ui/borehole.mx:1441`-
  `1453`) that replaced the old Settings app's two separate fields, cross-
  checked against `docs/settings.md` (already current post-rewrite) to
  confirm the new field name and behavior rather than guessing. The byte-
  math argument underneath (why the field reads `0 KiB` and stays there)
  was still correct and only needed its `kmain.mx:` line citations fixed.
  Re-ran both an in-range citation check and a markdown-link check across
  `README.md` + all of `docs/*.md`: 0 out of range, 0 broken, repo-wide.
- [x] `docs/programs.md`'s syscall table almost certainly predates several
  syscalls `on_syscall()` (`kmain.mx:2574-2634`) now implements — reading
  it in full while grounding `docs/architecture.md`'s syscall paragraph
  this pass showed the dispatch now has at least 15 cases (file read/write,
  process queries, directory listing, kill, in addition to the original
  print/uptime/read-line four), where `docs/architecture.md` previously
  said "four calls." `docs/programs.md` was not opened this pass to check
  which of these it already covers — it may be fully current (it has its
  own "Done" history in this backlog) or just as stale as
  `docs/architecture.md` was. Worth reading `docs/programs.md` against
  `on_syscall()` directly before assuming either way. Found 2026-11-11.

  Done 2026-11-12: read `docs/programs.md`'s syscall table (15 rows, #1-15)
  against `on_syscall()` (`kmain.mx:2574-2634`) case by case, and against
  the four dispatched-to helpers' real signatures (`sys_stat`/`sys_readdir`/
  `sys_fread`/`sys_fwrite`/`sys_procnext`/`sys_kill`, `kmain.mx:2467`-
  `2563`) argument by argument — this item's premise turned out false, not
  true: the table already matches current source exactly (same 15 cases,
  same argument order for every multi-arg syscall), so no table edit was
  needed. This item's own suspicion ("may be fully current... or just as
  stale") is now resolved in favor of current. Did **not** audit this
  file's other `kmain.mx:` line citations (the prose above/below the
  table, e.g. the "Typing a long answer to syscall 4" section) against the
  post-Borehole source — spot checks while working the memory-map.md item
  above show at least `read_line`'s citation there (`kmain.mx:1810-1858`)
  and `put_cell_at`'s (`kmain.mx:505-517`) are stale (real: `2196-2243` and
  `752-759`); a follow-up below covers this.

## Doc quality (found 2026-11-12, not yet done)
- [x] `docs/programs.md`'s prose citations outside the syscall table — the
  "Typing a long answer to syscall 4 corrupts the row below it" section and
  the userland-library table above it — were not checked against current
  source this pass (see the syscall-table item just above, which only
  verified the table itself). At least two are confirmed stale already:
  `read_line()` (`kmain.mx:1810`-`1858`) is now at `kmain.mx:2196`-`2243`,
  and `put_cell_at()` (`kmain.mx:505`-`517`) is now at `kmain.mx:746`-`759`
  — found incidentally while re-grounding `docs/memory-map.md`'s citations
  to the same two functions. `print_inline()`/`kread_line()`/`put_index()`
  and the rest of that section's citations are unverified either way.
  Needs the same read-every-cited-line method as the `architecture.md`/
  `memory-map.md` passes.

  Done 2026-11-13: re-read every citation in the "Typing a long answer to
  syscall 4" section directly against current source (userland-library
  table checked too — every listed function/constant still exists in
  `programs/lib/ulib.mx` by name, no line citations there to drift).
  Fixed the renumbering (`read_line()` `kmain.mx:2196`-`2243`, cap check
  `kmain.mx:2229`; `kread_line()` `kmain.mx:3565`-`3602`, cap check
  `kmain.mx:3590`; `put_index()` `kmain.mx:746`-`749`; `put_cell_at()`
  `kmain.mx:752`-`759`, its `put_index` call site `kmain.mx:758` — this
  item's own guess of one combined `746`-`759` range for `put_cell_at()`
  was close but off, since that range actually spans both functions) and
  found two real correctness drifts beyond renumbering, not just stale
  line numbers: (1) the wrap-at-column-80 check the doc attributed to
  `print_inline()` itself now lives in a helper, `print_prog_byte()`
  (`kmain.mx:2162`-`2177`), that `print_inline()` (`kmain.mx:2179`-`2189`)
  calls per character — and syscall 5's write-bytes loop
  (`kmain.mx:2602`) calls the same helper directly, bypassing
  `print_inline()` entirely, so the doc's "the function syscalls 1 and 2
  print through" framing undersold which syscalls the wrap check actually
  covers; re-attributed. (2) The doc's graphics-mode claim ("`draw_glyph`
  is called at `x = 192 + col * 8`... the glyph keeps marching right past
  the console's drawn edge") describes pre-Borehole-rewrite behavior that
  no longer exists: `put_cell_at()`'s graphics branch now calls
  `ui_put_cell()` (`ui/borehole.mx:581`-`591`), which bounds-checks
  `col >= 80` and silently drops the write instead of drawing anywhere —
  a different failure mode (dropped glyph, not an off-edge one), not just
  a renamed function doing the same thing. Also fixed the `exec_file`
  citation (`kmain.mx:1921`-`1922` -> `2681`-`2682`), `ask.mx`'s prompt
  citation (`programs/ask.mx:25` -> `:5`, confirmed still 19 characters,
  `"what is your name? "`), and corrected "`sys_readline()` starts
  echoing" to name the real function, ulib's `read_line()`
  (`programs/lib/ulib.mx:254`-`256`, wrapping syscall 4) — no such
  function as `sys_readline` exists in the source. Left the
  `docs/accounts.md` cross-link untouched (checked: that anchor still
  resolves). Re-ran an in-range citation check (script, this file's
  citations against the real line counts of every file they reference)
  and a markdown-link-resolution check across `README.md` + all of
  `docs/*.md`: 0 out of range, 0 broken.
- [x] `read_line()`'s own source comment (`kmain.mx:2191`-`2195`) still says
  it reads "by polling the PS/2 controller directly... we read status port
  0x64... ourselves" — but the function body actually calls `input_wait()`
  (`kmain.mx:2202`, commented "PS/2 or COM1"), the same serial-aware input
  path the 2026-11-11 `docs/architecture.md` audit already corrected two
  *other* docs to describe correctly. This is the source comment itself
  drifting, not a doc — in scope for this agent (source comments are
  explicitly allowed) but out of scope for today's pass, which was already
  committed to the `docs/memory-map.md`/`docs/programs.md` items above.
  Found 2026-11-12 while re-grounding `read_line`'s line range for
  `docs/memory-map.md`.

  Done 2026-11-14: rewrote the comment to name `input_wait()`
  (`kmain.mx:682`-`693`) as the actual input path — it polls PS/2 (status
  port `0x64` then data port `0x60`, same as before) and additionally
  checks `serial_read_key()` (`kmain.mx:666`-`679`) for COM1, which the old
  comment never mentioned. Confirmed the gate really does disable
  interrupts (int 0x80 is a `0x8E` 32-bit interrupt gate, `idt.s:73`), so
  that part of the old comment's reasoning still holds. Kept the comment at
  exactly 5 lines so `read_line`'s own line number (`kmain.mx:2196`) and
  every citation to it elsewhere don't drift. While here, found and fixed
  the identical issue in `kread_line()`'s comment (`kmain.mx:3563`-`3564`,
  "Read a line from the keyboard by polling") — it calls the same
  `input_wait()` and is just as PS/2-or-COM1, not keyboard-only; fixed,
  again holding the comment at its original 2-line length so
  `kread_line`'s line number (`kmain.mx:3565`) doesn't move. Spot-checked
  every existing citation to both functions across `docs/*.md` and
  `BACKLOG.md` (`kmain.mx:2196`, `kread_line` at `kmain.mx:3565`, etc.) —
  all still point at the right lines.

## Doc quality (found 2026-11-15, not yet done)
- [x] `docs/fs-design.md`'s "A third, unrelated unbounded write" paragraph
  (the `fs_parent_of` 24+-character buffer-overflow writeup) cites
  `fs_parent_of` at `kmain.mx:1448`-`1490`; the real current location is
  `kmain.mx:1705`-`1747` (confirmed while fixing this paragraph's link to
  `docs/shell.md` today — see that backlog item above). The rest of the
  paragraph's citations are almost certainly stale by the same window and
  were not checked: the `leaf`/`ppath` buffer-write lines (`kmain.mx:1460`,
  `1463`-`1469`, `1473`-`1479`), both call sites' `leaf` declarations
  (`fs_mkdir` `kmain.mx:1599`/`1598`, `write`'s create path
  `kmain.mx:2308`/`2307` — today's `docs/shell.md` pass found these are now
  `kmain.mx:1878` and `kmain.mx:3117`), and `fs_create_full`'s name-length
  check (`kmain.mx:1534`-`1538`, now `kmain.mx:1818`-`1819`). Not fixed
  today — this pass was already scoped to `docs/shell.md`'s own citations
  plus the one link this doc's heading rename broke, and widening into a
  full `fs-design.md` re-audit would have been a second, unrelated item in
  the same day. The rest of `docs/fs-design.md` (the `path_of`/`g_cwdpath`
  and `draw_prompt`/`disp` overflow paragraphs just above this one) was not
  checked either and may have the same drift — worth auditing the whole
  file with the same read-every-cited-line method used on
  `docs/architecture.md`/`docs/memory-map.md`/`docs/programs.md`.

  Done 2026-11-17: widened this into the full-file re-audit the note above
  asked for, since the drift turned out to run through the whole "live"
  prose section (everything above Section 0, which is explicitly historical
  design text and out of scope) — not just the one flagged paragraph.
  Read every function and call site cited with a `kmain.mx:` line number
  directly against current source (46 citations total) and fixed every one
  that had drifted; none of `mkfs.py`'s citations had drifted (`_parse_add`
  `mkfs.py:43`-`56`, name checks `83`-`86`/`87`-`89`, `_self_check` call
  `mkfs.py:132`, its definition `140`-`167`, `VERSION` `mkfs.py:33` — all
  still exact). Confirmed fixes include: the opening status paragraph's
  `ata_init`/`ata_read`/`ata_write` (now `kmain.mx:1425`-`1498`), `fs_init`
  (`kmain.mx:1552`-`1589`), `fs_read_file` (`kmain.mx:1950`), `fs_create_full`
  (`kmain.mx:1816`), `fs_remove` (`kmain.mx:2100`), the `g_run_depth` check
  site (`kmain.mx:1128`, not `895`), and dead-code `fs_create`
  (`kmain.mx:1870`); the v2-metadata paragraph's accessors
  (`kmain.mx:1525`-`1529`), comment block (`kmain.mx:1517`-`1523`),
  `fs_set_meta` (`kmain.mx:1542`-`1549`), `fs_now` (`kmain.mx:1532`-`1539`),
  the `fs_create_full` call site (`kmain.mx:1854`), `write`'s `i != 64`
  branch (`kmain.mx:3104`-`3115`), the `fs_append_line` call
  (`kmain.mx:3127`), and `ls`'s printing loop (`kmain.mx:2998`-`3017`); the
  two stale `bad filesystem` message citations (both now `kmain.mx:2128`,
  not `1755` — the message itself is still the stale-`kernel/`-path source
  bug this doc already flags as out of scope); `fs_resolve`
  (`kmain.mx:1624`), the directory-has-no-extent write
  (`kmain.mx:1840`-`1841`), `fs_ensure_layout` (`kmain.mx:1901`-`1909`), and
  `fs_populate_bin` (`kmain.mx:1925`-`1946`); the `path_of`/`g_cwdpath`
  paragraph's `path_of` (`kmain.mx:1682`-`1701`), `cd`'s dispatch call
  (`kmain.mx:2973`), `cwd_init()` (`kmain.mx:3546`-`3561`), and the
  23-character cap check (`kmain.mx:1818`); the `draw_prompt`/`disp`
  paragraph's `draw_prompt` (`kmain.mx:939`-`957`, moved here from the old
  `709`-`727` by the Borehole rewrite), its `disp` declaration
  (`kmain.mx:940`), the `str_copy` call (`kmain.mx:969`-`979`), the `~`
  substitution (`kmain.mx:944`-`947`), and `g_prompt_len`'s write
  (`kmain.mx:956`); and, in the flagged paragraph itself, the no-slash
  `str_copy` (`kmain.mx:1717`), the slash-case copy loop
  (`kmain.mx:1720`-`1726`), the `ppath` write (`kmain.mx:1730`-`1736`), both
  `leaf` declarations/call sites (`fs_mkdir` `kmain.mx:1878`/`1879`,
  `write`'s create path `kmain.mx:3117`/`3118`), the two `MAXLINE`
  enforcement sites (now `run_range_lines` at `kmain.mx:1106` and
  `key_event` at `kmain.mx:3752`, replacing the old `772`-`774`/`873` —
  named the functions since the Borehole rewrite split/renamed the old
  single-function input path), and the name-length check
  (`kmain.mx:1816`-`1820`). Verified every one of the 46 `kmain.mx:`
  citations in the file resolves in-range with a script, and every
  markdown link in `README.md` + `docs/*.md` still resolves. Left two
  things for later rather than widen further: (1) `fs_create`'s own source
  comment (`kmain.mx:1866`-`1869`) still cites `write`'s creation path at
  the pre-rewrite `kmain.mx:2306`-`2316` — a stale *source* comment, not a
  doc, added as its own backlog item below; (2) Section 0 onward (the
  historical pre-implementation design, explicitly marked as a record of
  what was originally drafted) was deliberately left untouched, same as
  every prior pass on this file.

## Code follow-ups (found 2026-11-17, needs a local QEMU boot test)
- [x] `fs_create`'s own comment (`kmain.mx:1866`-`1869`) cites `write`'s
  creation path at `kmain.mx:2306`-`2316` — stale by the same Borehole-era
  drift as the `docs/fs-design.md` citations fixed above; the real location
  is `write`'s `i == 64` create branch, now `kmain.mx:3116`-`3126`. Pure
  comment-text drift (the comment's claim — that `fs_create` has no call
  sites because `write` always resolves its target directory via
  `fs_parent_of` and calls `fs_create_full` directly — is still accurate,
  confirmed by grep: only the line numbers it cites moved). Safe for a
  human to fix with a one-line edit; left for a boot-tested pass rather
  than touched here to keep today's `docs/fs-design.md` change a pure docs
  diff. Found 2026-11-17 while re-auditing `docs/fs-design.md`'s citations.

  Done 2026-11-18: this was mislabeled "needs a local QEMU boot test" — it's
  a one-line citation fix inside a comment, with zero behavior change
  (confirmed `fs_create` still has no call sites anywhere in the repo via
  `grep -n "fs_create("`, and `write`'s create branch is exactly
  `kmain.mx:3116`-`3126`, re-verified against current source). Source
  comments are explicitly in scope for the docs-only agent per this file's
  own Safety note, so fixed directly: changed `2306-2316` to `3116-3126` in
  the comment above `fs_create` (`kmain.mx:1866`). No other file cites that
  stale range as current (two mentions of `2306`-`2316` elsewhere in this
  file are historical log entries about past fixes, not live docs, and were
  left untouched).

## Doc quality (found 2026-11-20, done same day)
- [x] The 2026-11-11 through 2026-11-19 citation-drift sweep re-audited every
  `docs/*.md` file's `kmain.mx:` citations against the post-Borehole-rewrite
  source line-by-line (`docs/architecture.md`, `docs/shell.md`,
  `docs/accounts.md`, `docs/fs-design.md`, `docs/networking.md` — see those
  entries above), but never checked **README.md's own** `kmain.mx:`
  citations, which predate the same rewrite and use the same functions the
  `docs/accounts.md` pass already re-grounded. Found 2026-11-20: every
  other unchecked backlog item was still an explicitly out-of-scope
  code/build.py/QEMU-test/repo-structure change or a human-decision item
  (confirmed by re-reading `BACKLOG.md` in full), so this pass grepped
  README.md for its own `kmain.mx:` citations (6 of them, across 2
  paragraphs) and read each cited line directly against current source.
  All 6 were stale by the same non-uniform Borehole-rewrite drift already
  found elsewhere: `acct_init` (`kmain.mx:2904` -> `3534`), `login_default`
  (`kmain.mx:2910` -> `3540`), `cwd_init` (`kmain.mx:2916` -> `3546`),
  `can_write` (`kmain.mx:2978` -> `3607`) — all four confirmed against
  `docs/accounts.md`'s already-corrected citations for the same four
  functions (2026-11-16 pass) and independently by reading each `fn` line
  in `kmain.mx`; the boot banner's `print_string` call
  (`kmain.mx:3603` -> `3774`); `run_script(1)`'s call site in `kmain()`
  (`kmain.mx:884` -> `3787` — the old citation didn't even point at
  `run_script`'s own body, which is and remains `kmain.mx:1117`, confirming
  this was always a call-site citation, not a function-definition one); and
  `draw_prompt` (`kmain.mx:709`-`727` -> `939`-`957`, the same move already
  documented in the `docs/fs-design.md` 2026-11-15/17 entries above, just
  never carried into README). The other `kmain.mx:` citation on the USB line
  (`usb_boot_init` called from `kmain()`) was also stale: `kmain.mx:3620` ->
  `3795` (confirmed by reading `net/hci_usb.mx:195`'s `usb_boot_init` call
  site in `kmain.mx` directly; its own definition, `net/hci_usb.mx:195`,
  was already correct and untouched). Every `net/hardware.mx`/
  `net/hci_usb.mx`/`net/audio.mx` citation on that same README line
  (`hw_scan_pci` `net/hardware.mx:12`, the Bluetooth-class check
  `net/hci_usb.mx:155`, `ac97_init` `net/audio.mx:9`,
  `speaker_start`/`speaker_stop` `net/hardware.mx:37`/`47`) was verified by
  direct read and found already exact — `net/*.mx` hasn't changed since
  these were last checked, consistent with yesterday's `docs/networking.md`
  pass finding the same. Done 2026-11-20: fixed all 6 stale `kmain.mx:`
  citations in `README.md` (lines 65, 74, 105, 107, 116). Doc-only change,
  no kernel logic touched. Re-ran the citation-range check across
  `README.md` + all of `docs/*.md`: 573 citations, 0 out of range. Re-ran
  the link-resolution check: 80 local links, 0 broken. This closes out the
  citation-drift sweep's one remaining gap: every doc in the repo that
  cites `kmain.mx`, README included, has now been read line-by-line
  against current post-Borehole-rewrite source at least once.

## Doc quality (found 2026-11-21, done same day)
- [x] Root `ARCHITECTURE.md` — the one-page system overview linked from
  README's own architecture pointer, from `CONTRIBUTING.md`, and cited
  throughout `DECISIONS.md` — had never been covered by any citation-drift
  sweep: it lives outside `docs/`, so it wasn't matched by this backlog's
  own "docs/*.md" grep pattern, and no entry anywhere in this file
  mentions it, `CHANGELOG.md`, `ROADMAP.md`, `CONTRIBUTING.md`,
  `DECISIONS.md` or `BLOCKERS.md` by name (checked by grepping this whole
  file for each). Found 2026-11-21: every other unchecked backlog item was
  still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure
  change or a human-decision item (re-read `BACKLOG.md` in full to
  confirm), so this pass looked for a doc surface no prior sweep had
  touched and found this one. `ARCHITECTURE.md` states its own measurement
  point ("measured on 2026-11-08 at commit `83ae7eb`") and three real
  commits have touched `kmain.mx`/`build.py` since: the COM1 serial console
  (`b91ff0b`/`7e09d35`/`b3c3c4e`), the `argv`/file/process syscalls
  (`ffaca90`), and `build.py`'s glue step growing to also pull in `ui/*.mx`
  (confirmed by reading `build()` directly, `build.py:139-157` — the
  Borehole interface, `ui/borehole.mx`, 1,953 lines, was not counted as
  kernel-image source anywhere in this file, even though it already lists
  `ui/borehole.mx` by name in the Modules table). Read every function this
  file cites directly against current source (not just a range check) and
  found every single `kmain.mx:` line citation stale by a different, non-
  uniform amount — same drift pattern this backlog's earlier
  `docs/shell.md`/`docs/architecture.md`/`docs/accounts.md` passes already
  found and fixed, just never applied here: `mort_kmain` (`:3593` -> real
  `fn kmain` at `:3763`), `on_key` (`:3495` -> `:3688`), `on_tick`
  (`:2617` -> `:3458`), `on_syscall` (`:1864` -> `:2574`), `on_exception`
  (`:2629` -> `:3468`), `run_command`'s call site (`:3557` -> the real path
  is `on_key` -> `key_event` (`:3692`) -> `run_command(g_buf)` at `:3730`,
  so added the missing intermediate hop rather than just moving the
  number), `put_cell_at` (`:505` -> `:752`), the Keyboard/Shell/Heap/ATA/
  MortFS/Accounts/Programs Modules-table ranges (each individually re-
  bounded against the file's own `// ----- section -----` banner comments
  and `fn` lines, since the old ranges no longer line up with any one
  subsystem after the intervening growth), and `build_program`
  (`build.py:274` -> `:319`). Also found two things this file never
  mentioned at all: `proc_init()` (`kmain.mx:2245-2370`, a fixed process-
  record table backing the new `getpid`/process-list/`kill` syscalls) is
  called from `kmain()` but wasn't in the Boot-flow init list or the
  Modules table — added both; and the syscall mailbox actually spans
  `0x009F0000`-`0x009F0800` (2,048 B, bounds-checked by `user_ro_ok`,
  `kmain.mx:2383-2391`) to hold `argv`, not the old `0x180` B line-buffer-
  only figure — and the program's own 64 KiB stack at `0x00A10000`-
  `0x00A20000` (`exec_enter`, `kmain.mx:2640-2641`) has its own Memory-map
  row now, matching what `docs/memory-map.md`/`docs/programs.md` already
  documented for it. Also corrected the main-loop description in Boot
  flow, which still said the plain pre-serial-console `sti` then
  `while true { hlt }` — the real loop (`kmain.mx:3800-3808`) checks
  `serial_pending()` first and takes one interrupt without sleeping when a
  COM1 byte is already waiting, matching what `docs/architecture.md`
  already documents for the same loop. Left the line-count claim in
  `DECISIONS.md` row 16 (`kmain.mx` "3,629 lines... when measured") alone
  — it's an append-only decision ledger quoting a past measurement, the
  same historical-record convention this file's own 2026-08-02/06-08-25
  entries already established, not a live claim to keep in sync. Verified
  every new/changed citation by reading the exact cited line against
  current source (script-checked line-by-line, not range-only) and re-ran
  both repo-wide checks: 599 `file:line` citations across `README.md` +
  `ARCHITECTURE.md` + all of `docs/*.md`, 0 out of range; 89 local links
  across those files plus `CONTRIBUTING.md`, 0 broken. Doc-only change, no
  kernel/build.py logic touched.

### Follow-ups found but not actioned (new, for a future pass)
- [x] `CHANGELOG.md`, `ROADMAP.md`, `CONTRIBUTING.md`, `DECISIONS.md` and
  `BLOCKERS.md` are the other root-level docs no citation-drift sweep has
  ever named in this backlog (confirmed by grepping this whole file for
  each name before today's `ARCHITECTURE.md` pass). `ROADMAP.md` in
  particular is long (281 lines) and cross-references `ARCHITECTURE.md`
  and source directly, so it's the most likely to have its own stale
  citations after the same intervening commits found today — worth the
  same read-every-cited-line treatment next. `DECISIONS.md` and
  `BLOCKERS.md` are shorter and mostly reason/pointer prose rather than
  `file:line` citations, so lower priority. Found 2026-11-21 while scoping
  today's `ARCHITECTURE.md` pass.

  Partial progress 2026-11-22: `ROADMAP.md` turned out not to be a
  citation-drift case like the others — every row below its header is
  tied to a real QEMU boot it ran on 2026-11-08 ("Measured" evidence, not
  just "Read"), which this docs-only, no-QEMU pass cannot honestly
  reproduce. Rewriting its tables' Pass/Fail/Works/Partial/Missing
  judgments without a boot would be exactly the kind of invented,
  unverifiable claim this backlog's rules forbid. Added a dated
  "What's changed since this audit" section instead (grounded only in
  source reads and the repo's own GitHub Actions history, no boot
  needed): confirmed the COM1 serial console, the 15-syscall interface
  (file I/O, exit, argv, process list, kill), nine real `programs/*.mx`
  binaries plus a shared `programs/lib/ulib.mx`, `CONTRIBUTING.md`/
  `CHANGELOG.md`, and a working `.github/workflows/ci.yml` all now exist,
  each contradicting a specific "Missing"/"Fail" line below. Left every
  table, count and `file:line` citation below that note completely
  untouched rather than half-fixing them. Still open: a full re-walk,
  which now needs someone with QEMU to re-run the exit-criteria and
  feature-matrix measurements fresh (same scope as this item, just
  bigger than a doc-only pass can close), plus the `parser.py:449-455`
  citation into the separate `Mort` repo, which this pass didn't check.

  Partial progress 2026-11-24: checked the remaining three
  (`CHANGELOG.md`, `CONTRIBUTING.md`, `DECISIONS.md`, `BLOCKERS.md` —
  four files, not three; grepped all of them for a `file:line`-shaped
  citation first and found none, confirming the 2026-11-21 note that
  these are prose/pointer docs rather than citation-drift candidates).
  `CONTRIBUTING.md`'s factual claims (not citations, but checkable
  against source) all still hold: `MORT_COMMIT`/`MORT_HOME`/`.mort`
  fallback logic (`build.py:19-21,36,62-70`), the six test commands and
  their flags, `QEMU_LIMITS`/`QEMU_BASE` both still `-m 256 -accel
  tcg,tb-size=32` (`test.py:42`, `test_serial.py:50`, matching
  `build.py:470`), `test_boot.py`'s `--no-build` flag (`test_boot.py:812`),
  `.github/workflows/ci.yml` existing, and `boot.s`/`idt.s`/`runtime.c`
  still the only non-Mort files in the image — left untouched.
  `CHANGELOG.md` did have a real staleness bug, not citation-shaped:
  its `## Unreleased` section (COM1 serial console, `build.py boot`,
  `test_boot.py`, CI, `build.py iso`/`run-iso` on Linux, `CONTRIBUTING.md`)
  was still unreleased despite a `boot-tests-ci` git tag
  (`git for-each-ref`: 2026-11-09 13:40:44 +0300, an ancestor of `main`
  per `git merge-base --is-ancestor`) covering exactly that content — the
  tag's own merge commit (`7159acd`, "Merge feat/boot-tests-ci: one-command
  boot, serial boot tests and CI on Linux and Windows") matches it word
  for word. Confirmed nothing has shipped on top of that tag beyond this
  same daily routine's doc/comment-only commits (`git diff --stat
  7159acd..main` touches only `*.md`, `BACKLOG.md`, comment lines in
  `kmain.mx`, and the already-documented `mortnet`/`mpkg-repo` merge —
  zero kernel-logic or `build.py` diff). Done 2026-11-24: added a new
  `## \`boot-tests-ci\` (2026-11-09)` heading in `CHANGELOG.md` right
  below (now-empty) `## Unreleased`, and moved the misfiled content under
  it — matching the existing `` `borehole-gui` (2026-11-08) `` / `` `v1.0.0`
  (2026-11-07) `` heading convention already in the file. Left
  `CONTRIBUTING.md`'s own `Unreleased` pointer (`CONTRIBUTING.md:66`)
  untouched since it's still correct — new changes still land there until
  the next tag. Doc-only change, no kernel/build.py logic touched. Did
  not re-run the citation/link checker scripts since this file has no
  `file:line` citations or links to check. `DECISIONS.md` and
  `BLOCKERS.md` not yet read line-by-line against source this pass —
  still open for a future day.

  Done 2026-11-25: read `DECISIONS.md` (60 lines, 16 decisions) and
  `BLOCKERS.md` (49 lines) in full and checked every checkable factual
  claim in both against current source — neither has `file:line`
  citations (confirmed again), but both make specific, checkable claims
  about source behavior and structure. Verified: the process table is
  `g_proc: [u8; 320]` (`kmain.mx:46`), 8 records of 40 bytes, matching
  decision 8's "64 x 64 B fills exactly 8 sectors" sibling claim for
  MortFS's own 64-byte entries (`fs_entry_addr`'s stride, `kmain.mx:1514`);
  `ps`/`kill` (`programs/ps.mx`, `programs/kill.mx`) go through
  `proc_next`/`kill` library calls that resolve to syscalls 14/15
  (`on_syscall`'s dispatch, `kmain.mx:2631`-`2632`), matching BLOCKERS.md's
  table exactly; its "`stat`, `readdir` and read-file ignore the mode
  bits ... writes do check them" line holds — `sys_stat`/`sys_readdir`/
  `sys_fread` (`kmain.mx:2467`-`2506`) have no `can_write`/`can_read` call
  anywhere, while `sys_fwrite` (`kmain.mx:2508`) calls `can_write` on an
  existing file; its filesystem-limits section's "200 lines of 120
  characters" and extent-reuse-on-replace claims match `programs/ed.mx`'s
  `MAX_LINES`/`LINE_MAX` constants and `sys_fwrite`'s flag-1 branch
  (`kmain.mx:2526`-`2531`, which resets `keep` and checks length against
  the existing extent rather than allocating a new one) exactly. Also
  confirmed DECISIONS.md's program load address/size (`0x00A00000`,
  64 KiB, `kmain.mx:2153`,`2670`, `programs/prog.ld:5`), its ATA/IRQ14
  and RTL8139 claims, and that 6 of
  its 8 cited commit hashes resolve in this checkout
  (`b91ff0b`,`74258f5`,`95770a7`,`5c51c57`,`cb18db2`,`ffaca90`); the
  other two (`ae13232` for the syscall-mailbox decision, `6f57f8c` for
  the RTL8139 decision) don't resolve in this specific checkout, but this
  repo is a shallow clone (`git rev-parse --is-shallow-repository`) with
  only 162 commits reachable, so that's inconclusive rather than a
  confirmed bad hash — left as a note for a pass with full history to
  double-check, not a claimed error. Also checked every `ARCHITECTURE.md`/
  `ROADMAP.md`/`README.md` section name DECISIONS.md points at (e.g.
  "Boot flow", "Syscall ABI", "Two kernel copies", `ROADMAP.md` gaps
  1/3/7/9-12/17) and confirmed each heading/gap exists and matches the
  decision it's cited for. No errors found in either file; no content
  change needed. Doc/backlog-only change, no kernel/build.py logic
  touched.

- [x] **Superseded — see the 2026-12-08 entry below, and now the 2026-12-14
  entry further down: CI is green on both platforms again.** CI on `main`
  was red on Windows again, but not for the reason first recorded here: the
  `test_fs.py` flake from run #31 (2026-11-21) never recurred — runs
  #32-#40 (2026-11-22 to 2026-11-30, 9 runs) all passed both jobs clean.
  The failure that followed, reproducible on every run from #42
  (2026-12-02) through #49 (2026-12-11), was that `qemu-system-i386.exe`
  exited immediately (code 1, zero bytes on COM1) during `build.py
  boot-check` itself — the kernel never reached the shell prompt, so every
  later step failed as a cascade, not independently. Root cause looked
  like the `choco install qemu` step in `.github/workflows/ci.yml` pulling
  Chocolatey's unpinned current `qemu` package, which moved from
  `v2026.8.11` (the build every passing Windows run through #40 used) to
  `v2026.12.1` between run #41 (2026-12-01) and run #42 — full trace in
  the 2026-12-08 entry below. Run #50 (2026-12-13) got a newer Windows
  QEMU build and passed both jobs again — see the 2026-12-14 entry further
  down for the confirming trace. Originally found 2026-11-22 while
  gathering current CI status for the `ROADMAP.md` note above; re-checked
  and corrected 2026-12-08; resolved 2026-12-14.

## Doc quality (found 2026-11-26, not yet done)
- [x] `docs/testing.md` documented `test.py`/`test_fs.py`/`test_exec.py`/
  `test_gfx.py` in detail and `test_boot.py` in its own section, but never
  mentioned `test_serial.py` (943 lines, added in the same `boot-tests-ci`
  merge as `test_boot.py` per `CHANGELOG.md`) anywhere — and the doc's own
  intro (`All four test scripts...`) and quickstart `bash` block in both
  `docs/testing.md` and `README.md` still listed only four commands
  (`test.py smoke`/`test_fs.py`/`test_exec.py`/`test_gfx.py`), omitting both
  `test_boot.py` and `test_serial.py`. Found 2026-11-26: every unchecked
  item in this backlog is an explicitly out-of-scope code/CI change (the
  `help`/`mods`, `read_line`/`sudo`-prompt/`path_of`/`fs_parent_of`
  overflow, and Windows-CI items above), so this pass looked for source
  that outgrew its own docs and found `test_serial.py` had none at all —
  confirmed by grepping every `docs/*.md` + `README.md` for the name
  (one passing mention, `README.md:214`, name-dropped but never explained).
  Done 2026-11-26: read `test_serial.py` in full and added a
  `` `test_serial.py`: the serial console acceptance suite `` section to
  `docs/testing.md` right after the existing `test_boot.py` section,
  covering all 19 sessions in `SESSIONS` (`test_serial.py:902`-`907`) —
  the baseline shell-over-serial checks, line-ending/escape-sequence
  handling, burst/flood/overrun/stall robustness (including a source-level
  grep inside the test itself asserting only `serial_init`/`serial_lsr`
  ever read the LSR port, `test_serial.py:559`-`564`), the two polled-input
  paths (`sudo`'s password prompt, a program's read-line syscall), PS/2
  used alongside serial, and the ISO/Borehole-specific sessions (the
  Surface screen's on-screen UART report, junk bytes, the lock screen
  discarding serial input, and CPU-fault/`shutdown` screens reaching
  serial). Cited every session's `def`-to-next-`def` line range by reading
  it directly in `test_serial.py` (verified each boundary, not guessed),
  plus one kernel-side citation (`serial_status`, `kmain.mx:554`-`574`,
  matching the existing citation already in `docs/shell.md`). Also fixed
  the now-six-scripts undercount: `docs/testing.md`'s intro paragraph and
  "needs `qemu-system-i386`"/ziglang/`build.iso()` paragraph (added that
  `test_boot.py` and `test_serial.py` also compile programs via
  `build._program_sources()`/`build.build_program()`, so also need
  `pip install ziglang` — previously credited to `test_exec.py` alone —
  and that `test_serial.py` also boots via `build.iso()` like
  `test_gfx.py`), the `` ## Not covered by any of the four scripts ``
  heading, and both quickstart `bash` blocks (`docs/testing.md` and
  `README.md`) to list all six invocations. Doc-only change, no
  kernel/build.py/test script logic touched. Verified every new
  `file:line` citation by reading the exact cited line(s) against current
  source (wrote and ran a throwaway citation-range script: 578 citations
  across `README.md`+`docs/*.md`, 0 out of range) and a link-resolution
  script (80 relative links, 0 missing).

## Doc quality (found 2026-11-27, done same day)
- [x] `docs/borehole-concept.md` had never once appeared in this backlog
  (confirmed by grepping this whole file for `borehole-concept.md` before
  today's pass: zero hits, versus 19-70 hits each for every other doc under
  `docs/`), despite being linked from `README.md` (twice), `docs/architecture.md`,
  `docs/settings.md` and `ARCHITECTURE.md` — it was the one doc file that had
  never gotten a dedicated audit pass. Found 2026-11-27: every unchecked
  backlog item was still an explicitly out-of-scope code/build.py/QEMU-test
  change (`help`/`mods`, the `read_line`/`path_of`/`draw_prompt`/
  `fs_parent_of`/`sudo`-prompt overflow chain, the dead `restore_desktop()`
  and Windows CI items — re-read the whole file to confirm), so this pass
  read `docs/borehole-concept.md` in full (107 lines, written as a pre-code
  design spec) and checked every specific, checkable claim in it against
  `ui/borehole.mx` directly: the four strata's letters/rock/order
  (`g_kind[0..3] = 0,1,2,3` at both `:680` and `:761`, matching M=sandstone/
  O=limestone/R=shale/T=granite); the base rock colours in `ui_rock()`
  (`:280`-`:307`, exact hex match to the Palette table); the core palette
  constants (`BONE`/`BRIGHT`/`VERM`/`SHAFT`/`GALLERY`/`INK`, `:19`-`:28`,
  exact hex match); the surface's default selection (`g_surf_sel: u32 = 2`,
  `:43`, i.e. R, so Enter gives a shell immediately); the `M`/`O`/`R`/`T`
  direct-select scancodes in `ui_surface_key` (`:743`-`:746`); the carved
  (x8) vs. stencil (x4) letter scales (`ui_big_glyph`/`ui_big_text` call
  sites at `:692`-`:693` and `:695`/`:712`/`:1580`); the console/core
  10x20 px field-notes grid (`CON_CW`/`CON_CH` `:35`-`:36`, and
  `ui_core_text`'s `col * 10`/`row * 20` at `:1275`, both matching the
  claimed 80x10=800, 25x20=500 math); the 100 Hz PIT (`kmain.mx:3449`)
  driving `ui_tick()`'s once-a-second clock redraw and bit-travel/spark
  logic (`ui/borehole.mx:1881`-`1904`); the row-by-row, direction-aware
  reveal (`ui_reveal`/`ui_reveal_step`, `:507`-`:532`) and its keypress-
  cancels-it behaviour (`ui_reveal_done()`, called unconditionally at the
  top of `ui_on_key`, `:1910`); and the eight Machine actions (DHCP,
  disconnect, PCI rescan, speaker toggle/test, AC97 init, volume, test
  tone — `ui_machine_label`, `:1406`-`1415`). All of it matched the doc
  exactly — no drift found anywhere in this pass. Did find one real,
  previously-undocumented gap while tracing every `sc == 1` (Esc) call
  site for the Navigation table's "climb back up one level" row: four of
  them (`ui_objects_key:1195`, `ui_core_key:1342`, `ui_machine_key:1548`,
  `ui_terminate_key:1619`) actually match `sc == 1 || sc == 14`, i.e.
  Backspace works too — an intentional, consistently-applied second key
  the doc never mentioned. Confirmed it is deliberately scoped to those
  four non-text-entry scenes only: the shell's own climb-out
  (`ui_on_key`'s `SC_SHELL` branch, `:1914`) checks only `sc == 1`, since
  Backspace there is a real line-edit key (consistent with "every
  printable key goes to the shell"), and the lock screen's own
  `sc == 14` (`ui_lock_key:1696`-`1702`) deletes the last password
  character rather than climbing out (and has no `sc == 1` handling of
  any kind, i.e. Esc does nothing there, matching "sealed"). Done
  2026-11-27: added a note after the Navigation table in
  `docs/borehole-concept.md` stating Backspace climbs back exactly like
  Esc in Objects, a core sample, the Machine and Terminate, citing all
  four sites, and that it is deliberately not a second way out of the
  shell or the lock screen for the reasons above. Doc-only change, no
  kernel/build.py logic touched. Verified the four new citations against
  current source and re-ran the citation-range check (580 citations
  across `README.md` + all of `docs/*.md`, 0 out of range) and the
  link-resolution check (87 relative links, 0 broken).

## Doc quality (found 2026-11-28, done same day)
- [x] `docs/hardware.md` had two stale `file:line` citations, both for facts
  other docs already cite correctly — the kind of drift this backlog has
  hit before (`30bab26`, 2026-11-05, fixed this exact same `usb_boot_init()`
  call-site citation once already; it has since drifted again as `kmain.mx`
  grew). Found 2026-11-28: every unchecked backlog item was still an
  explicitly out-of-scope code/build.py/QEMU-test change (`help`/`mods`,
  the `read_line`/`path_of`/`draw_prompt`/`fs_parent_of`/`sudo`-prompt
  overflow chain, the dead `restore_desktop()` and Windows-CI items — re-read
  the whole file to confirm), and `docs/hardware.md`/`docs/settings.md` were
  the two docs with the fewest backlog mentions (20 and 22, versus 28-105 for
  every other `docs/*.md`/`README.md`), so this pass read `docs/hardware.md`
  in full against `net/hardware.mx`, `net/hci_usb.mx`, `net/audio.mx`,
  `net/rtl8139.mx`, `build.py`, and `kmain.mx` line by line. Every claim and
  every citation checked out except two: (1) "`usb_boot_init()` runs once
  from `kmain()` (`kmain.mx:3620`)" — the real call site is `kmain.mx:3795`
  (confirmed by reading the line: `usb_boot_init();  // own UHCI and
  enumerate connected root ports before IRQs`); `README.md:74` already cites
  the correct `3795` for the same fact, so `docs/hardware.md`'s own
  independent copy had drifted out of sync again since the 2026-11-05 fix.
  (2) "`build.py`'s glue loop compiles every `net/*.mx` file into the same
  translation unit as `kmain.mx` (`build.py:113`-`121`)" — lines 113-121 are
  `build.py`'s `WELCOME_TXT`/`STARTUP_TXT` module-text constants, unrelated
  to the glue loop; the real loop is `build.py:143`-`157` (the `for sub in
  ("net", "ui")` / `os.listdir` loop through the `with open(... kmain.mx)`
  read), which is exactly the range `docs/architecture.md:56` and
  `ARCHITECTURE.md:137` already cite for this same fact. Done 2026-11-28:
  fixed both citations in `docs/hardware.md` to `kmain.mx:3795` and
  `build.py:143`-`157`, the latter noted inline as matching the citation
  already used elsewhere. Doc-only change, no kernel/build.py logic touched.
  Wrote a throwaway citation-range script (576 citations across `README.md`
  + all of `docs/*.md`, 0 out of range) and link-resolution script (80
  relative links, 0 broken) and ran both after the edit.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The `usb_boot_init()` call-site citation has now drifted twice from
  the same root cause: `kmain.mx` keeps growing above the cited line as
  unrelated code is added earlier in the file, and each doc with its own
  copy of the fact (`docs/hardware.md`, `README.md`) has to be caught and
  fixed independently rather than drifting together. Not a doc fix on its
  own — just a note that this specific citation (and likely others that
  point deep into `kmain.mx`, the largest and most frequently edited file)
  is worth a citation-range re-check on every pass that covers either
  `docs/hardware.md` or `README.md`'s hardware paragraph, not just once.

## Doc quality (found 2026-11-29, done same day)
- [x] `ed` (`programs/ed.mx`, 247 lines) — a complete, working line editor shipped
  as one of the standalone programs — had zero usage documentation anywhere in
  the repo: a grep of every `docs/*.md` + `README.md` for `\bed\b` turned up
  exactly two hits, both passing name-drops (`docs/programs.md:52`, "`ps`,
  `kill` and `ed` are programs only"; `docs/testing.md:48`, listing it among
  commands `test_boot.py`'s `ioerror` session exercises) — no command table, no
  limits, nothing on what `w`/`q`/`q!` do. Found 2026-11-29: every unchecked
  item in this backlog was still an explicitly out-of-scope code/build.py/
  QEMU-test/repo-structure change (re-read the whole file to confirm: the
  `help`/`mods` gap, the `read_line`/`path_of`/`draw_prompt`/`fs_parent_of`/
  `sudo`-prompt overflow chain, `rmdir`'s missing permission check, the dead
  `fs_create`/`font_data.mxinc`/`usb_boot_init`-citation-drift items, and the
  Windows CI flake), so this pass looked for source that outgrew its own docs
  the same way the 2026-11-26 `test_serial.py` pass did, and found `ed`: it's
  invoked like any other program (`programs.md`'s existing name-lookup/argv
  rules already cover that) but its own command language was never written
  up anywhere outside the file's own header comment. Read `programs/ed.mx` in
  full and traced every command's exact bounds check before writing anything
  down: `i`'s own range check (`v > g_count + 1`, lines 219-225) differs from
  `d`/`c`'s shared `line_arg()` (`v > g_count`, lines 172-179) by one, so `i`
  can target one past the last line (append-by-insert) while `d`/`c` cannot —
  confirmed by reading both code paths side by side, not assumed from the
  header comment's one-line summaries. Also traced `load()` (lines 47-98) far
  enough to find it refuses to open (exits 1, never reaching the edit loop at
  all) any file over 200 lines or with a line over 120 characters — not a
  read-only fallback, a hard failure — and `save()` (lines 100-137) to confirm
  it writes `FW_REPLACE` then `FW_APPEND` in 512-byte chunks, one line at a
  time. Checked whether the 128-sector (64 KiB) per-file extent `fs_create_full`
  allocates (`kmain.mx:1844`-`1852`) could make `w` hit `ENOSPC` before `ed`'s
  own 200×120-character (~24 KiB) buffer limit — it can't: 64 KiB is well
  over double the buffer's max, so this isn't a real gotcha and wasn't written
  up as one. Done 2026-11-29: added a new "`ed`: the line editor" section to
  `docs/programs.md` (between "Processes: what actually exists" and "Writing a
  new one") — usage, the load-time size limits and what happens past them, a
  command table for `l`/`a`/`i N`/`c N TEXT`/`d N`/`w`/`q`/`q!`, the `i`-vs-
  `d`/`c` range-check asymmetry, and what's deliberately absent (no line
  ranges, no search/replace, no undo, no multi-file) — and linked to it from
  the existing `docs/programs.md:52` name-drop. Doc-only change, no kernel
  logic touched. Verified every new `file:line` citation by reading the exact
  cited line(s) against current source, and wrote and ran a throwaway
  citation-range script (527 citations matched across `README.md` +
  `docs/*.md`, 0 out of range) and a heading-slug-aware link-resolution script
  (83 links including the new `#ed-the-line-editor` anchor, 0 broken).

## Doc quality (found 2026-12-01, done same day)
- [x] Every prior citation-range check in this backlog ("578 citations across
  `README.md`+`docs/*.md`", etc.) only ever scanned `README.md` and
  `docs/*.md` — never `ARCHITECTURE.md`, `ROADMAP.md`, `DECISIONS.md`,
  `BLOCKERS.md` or `CHANGELOG.md` themselves, even though those root-level
  files are full of their own `file:line` citations. Found 2026-12-01:
  widened the throwaway citation-range script to also walk those five
  root files (643 citations total, up from the ~580-citation scope prior
  passes used) and re-ran it. It found exactly one out-of-range citation,
  and it was real: `ROADMAP.md`'s "Language features the OS needs" table,
  row "`asm()` operand binding, outputs and clobbers", cited
  `` `parser.py:449-455` `` to back "Grammar takes one string" — but
  `parser.py` does not exist anywhere in this repo (confirmed: `find` from
  the repo root turns up nothing). Traced why: `build.py`'s own comment
  (`build.py:19`-`21`) says the Mort compiler "lives in its own repo" and is
  fetched into `.mort/` at a pinned commit (`MORT_COMMIT`, currently
  `69c7052bf6aa2b35b7eaac4eaca46e59eb8e9ae8`, `build.py:36`) from
  `https://github.com/0xmortuex/Mort` (`build.py:33`) — this citation was
  the one place in the whole docset pointing at a file in that separate
  repo, with none of this backlog's usual "which repo" context, unlike the
  "Kernel copy drift" section a few dozen lines below it in the same file,
  which always spells out `Mort/kernel/...` explicitly. Done 2026-12-01:
  cloned `0xmortuex/Mort` read-only at the exact pinned commit
  (`69c7052b`) and read the cited function directly — `_asm_stmt`
  (`mort/parser.py:449`-`454`, note the real path is `mort/parser.py`, not
  bare `parser.py`) expects `LPAREN`, one `STRING` token, `RPAREN`, `SEMI`
  and nothing else, confirming "Grammar takes one string" is accurate at
  that commit. Fixed the citation in `ROADMAP.md` to name the Mort compiler
  repo explicitly, give the correct `mort/parser.py:449-455` path, and say
  it's pinned by `build.py`'s `MORT_COMMIT` (not a hard-coded hash, which
  would just drift again the next time the pin is bumped) rather than
  silently reading like an in-repo citation. Doc-only change (one table
  cell in `ROADMAP.md`), no kernel/build.py logic touched, no files from
  the `Mort` repo copied into this one. Re-ran the widened citation-range
  script after the edit: 643 citations across `README.md` + `docs/*.md` +
  `ARCHITECTURE.md`/`ROADMAP.md`/`DECISIONS.md`/`BLOCKERS.md`/
  `CHANGELOG.md`, 0 unexplained (the one citation into the external `Mort`
  repo is now clearly labeled as such, so it reads as intentional rather
  than broken).

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The widened citation-range script (`README.md` + `docs/*.md` +
  `ARCHITECTURE.md`/`ROADMAP.md`/`DECISIONS.md`/`BLOCKERS.md`/
  `CHANGELOG.md`) is worth keeping as the standard scope for every future
  citation-range pass in this backlog, not just the narrower
  `README.md`+`docs/*.md` scope used before 2026-12-01 — it is how today's
  only finding was caught, and nothing suggests the five root files were
  checked any more recently than the rest.

## Doc quality (found 2026-12-02, done same day)
- [x] `programs/tests/sysbounds.mx` — a real test program `test_exec.py` builds,
  seeds and runs on every `test_exec.py` pass (`test_exec.py:148`-`150`,
  `:265`-`272`) — had no mention anywhere in `docs/`: a grep of every
  `docs/*.md` + `README.md` for `sysbounds` turned up nothing. Found
  2026-12-02: every unchecked item in this backlog was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure change (re-read the
  whole file to confirm, matching every prior daily pass's finding), so this
  pass looked for source that outgrew its own docs the same way the `ed` and
  `test_serial.py` passes did, and found `sysbounds.mx`: `docs/testing.md`'s
  `test_exec.py` section already describes the sample programs `test_exec.py`
  execs but never mentions this second, distinct program it also builds and
  runs. Read `programs/tests/sysbounds.mx` in full and traced its 29
  `report()` calls against `test_exec.py`'s `SYSBOUNDS_EXPECTED` table
  (`test_exec.py:103`-`116`) and the kernel-side bounds check it exercises
  (`user_ok`/`user_ro_ok`/`user_str_ok`, `kmain.mx:2374`-`2410`) before
  writing anything down — confirmed `EFAULT` is errno 14 and `ENOENT` is
  errno 2 against `programs/lib/ulib.mx:30`-`41`, and confirmed
  `build._program_sources()` only lists `programs/*.mx` directly
  (`os.listdir` filtered by `.mx`, not a recursive walk), so
  `programs/tests/sysbounds.mx` is correctly never bundled onto a real
  `prog`/`iso` image the way its own header comment
  (`programs/tests/sysbounds.mx:1`-`4`) says. Done 2026-12-02: added a new
  paragraph to `docs/testing.md`'s `test_exec.py` section documenting what
  `sysbounds.mx` does, why it lives outside `programs/*.mx`, and how its
  cases map to the kernel's pointer bounds check, and added a one-sentence
  cross-reference back to it from `docs/programs.md`'s existing `-EFAULT`
  paragraph. Doc-only change, no kernel/build.py logic touched. Verified
  every new `file:line` citation by reading the exact cited lines against
  current source, computed the new link's heading-slug anchor by hand
  against GitHub's slugging rule and confirmed it with a throwaway script,
  and wrote and ran a throwaway citation-range script (657 citations across
  `README.md` + `docs/*.md` + `ARCHITECTURE.md`/`ROADMAP.md`/`DECISIONS.md`/
  `BLOCKERS.md`/`CHANGELOG.md`, only the already-known-and-labeled external
  `Mort`-repo citation out of range) and a heading-slug-aware
  link-resolution script (89 links, 0 broken) after the edit.

## Doc quality (found 2026-12-03, done same day)
- [x] `serial_service()`'s COM1-to-shell path was documented in
  `docs/architecture.md`'s IRQ1 bullet ("a command typed over the serial
  line runs through the exact same function as one typed on the keyboard")
  but that sentence skipped the one case where it doesn't: `serial_refused()`
  (`kmain.mx:697`-`702`). Found 2026-12-03: every unchecked item in this
  backlog was still an explicitly out-of-scope code/build.py/QEMU-test/
  repo-structure change (re-read the whole file to confirm, matching every
  prior daily pass's finding), so this pass read `ui/borehole.mx`'s lock and
  sleep screens in full (`ui_compose_lock`/`ui_lock_key`/`ui_open_lock`,
  `:1630`-`1710`; `ui_compose_sleep`/`ui_open_sleep`, `:1712`-`1732`) looking
  for behavior the 112-line `docs/borehole-concept.md` — short next to
  `ui/borehole.mx`'s 1953 lines — hadn't caught, and traced every caller of
  `serial_refused()` and `g_scene`'s `SC_LOCK`/`SC_SLEEP`/`SC_TERMINATE`
  values from there. Confirmed in `serial_service()` (`kmain.mx:714`-`738`)
  that while a graphics build is showing the lock, sleep or terminate
  screen, each waiting COM1 byte is popped and discarded rather than queued
  — the escape-sequence decoder is reset (`kmain.mx:722`-`724`) instead of
  running `serial_decode()`/`key_event()` on it — so nothing typed over the
  serial line while the screen is sealed can run once it's unsealed, and
  that this gate is serial-only: `ui_on_key()` still runs the lock screen's
  own keyboard password entry regardless of `g_scene`. Also confirmed the
  opposite case, that accepted serial input surfaces the shell
  (`ui_show_scene(SC_SHELL, false)`, `kmain.mx:728`-`729`) out of Objects,
  the Machine screen or a core sample, but the `if g_scene != SC_SHELL`
  check there can never be reached while locked/asleep/terminating, since
  `serial_refused()` already returned true for those three scenes. Done
  2026-12-03: added a paragraph to `docs/architecture.md`'s IRQ1 bullet,
  right after the sentence it extends, citing as above and cross-referencing
  `docs/accounts.md` for the lock screen's own password check. Doc-only
  change, no kernel/build.py/UI logic touched. Verified every new
  `file:line` citation by reading the exact cited lines against current
  source, and wrote and ran a throwaway citation-range script (651
  citations across `README.md` + `docs/*.md` + `ARCHITECTURE.md`/
  `ROADMAP.md`/`DECISIONS.md`/`BLOCKERS.md`/`CHANGELOG.md`, only the
  already-known-and-labeled external `Mort`-repo citation out of range) and
  a heading-slug-aware link-resolution script (77 links, 0 broken) after
  the edit — both narrower counts than the prior pass's own throwaway
  scripts report, which just reflects a different regex, not a different
  file set; neither script flagged anything this pass touched.

## Doc quality (found 2026-12-04, done same day)
- [x] `docs/hardware.md`'s note on the Machine stratum's "Raise audio volume"
  row only described the steady-state cycle (`(g_audio_volume + 25) % 125`
  through `ac97_set_volume`'s `>100` clamp, "cycles through
  0/25/50/75/100") but never checked what the *first* press after boot
  actually produces. Found 2026-12-04: every unchecked item in this
  backlog was still an explicitly out-of-scope code/build.py/QEMU-test/
  repo-structure change (re-read the whole file to confirm, matching every
  prior daily pass's finding), so this pass picked one already-documented
  numeric claim per major doc and re-derived it from source rather than
  trusting the prose, the same technique the 2026-08-13 pass used when it
  first caught the volume-clamp detail. Re-deriving this one found a gap
  that pass missed: `g_audio_volume` defaults to `70` (`net/audio.mx:5`),
  not a multiple of 25, and nothing rounds it onto the 25-step grid before
  cycling starts — confirmed `g_audio_volume` is set in exactly three
  places (`net/audio.mx:5`/`29`/`35`, plus the read at `ui/borehole.mx:1431`
  and the cycle computation at `ui/borehole.mx:1530`; grepped
  `kmain.mx`/`net/*.mx`/`ui/*.mx` to confirm no fourth site). So the
  Machine stratum's "Raise audio volume" row reads `70` the moment the
  kernel boots, the first press computes and stores `(70+25)%125 = 95`
  unclamped (a value the row never shows again), and only the *second*
  press (`(95+25)%125 = 120`, folded to `100` by the clamp) locks the
  value onto the `0/25/50/75/100` grid for every press after that —
  verified by walking the full recurrence in a throwaway script:
  `70, 95, 100, 0, 25, 50, 75, 100, 0, 25, ...`. Done 2026-12-04: rewrote
  the paragraph in `docs/hardware.md`'s "Surfaced in the Machine stratum"
  section to state the real one-time `70 -> 95 -> 100` lead-in before the
  cycle, cited as above, and added a one-clause pointer from
  `docs/settings.md`'s "Raise audio volume" row to it. Doc-only change, no
  kernel logic touched. Verified every new `file:line` citation by reading
  the exact cited line(s) against current source, hand-computed the new
  cross-doc anchor against GitHub's slug rule and confirmed it with a
  throwaway script, and ran a citation-range script scoped to
  `README.md` + `docs/*.md` + `ARCHITECTURE.md`/`ROADMAP.md`/`DECISIONS.md`/
  `BLOCKERS.md`/`CHANGELOG.md` (566 `file:line` citations matched this
  pass's narrower regex, 0 out of range) and a link-resolution script (96
  links; two pre-existing flagged anchors in `docs/shell.md`/
  `docs/programs.md` are the same kind of GitHub-slug mismatch prior
  passes' own scripts have flagged before — not touched by this change —
  and the new anchor this pass added was not among them).

## Doc quality (found 2026-12-07, done same day)
- [x] `ROADMAP.md`'s "What's changed since this audit" note (added 2026-11-22)
  explicitly left the rest of the document's citations untouched, but its own
  ranked-gap item 8 ("Fix known memory-safety bugs") is not part of the frozen
  2026-11-08 "Measured" snapshot that note protects — it is a forward-looking
  pointer into five still-open `BACKLOG.md` items, and both its `BACKLOG.md:`
  line numbers and its `kmain.mx:` "Files:" line numbers had drifted badly:
  `kmain.mx` has grown from the 3,629 lines this item was written against to
  3,809 today, and `BACKLOG.md` itself has grown from 2,145 lines at the
  audited commit (`git show 83ae7eb:BACKLOG.md | wc -l`) to well over 3,400
  today. Found 2026-12-07: every other unchecked item in this backlog
  was still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure
  change (re-read the whole file to confirm, matching every prior daily
  pass's finding), so this pass picked a fresh angle — checking a forward
  reference *into* this backlog, rather than a citation *out* to source —
  and traced `fs_parent_of`/`path_of`/`draw_prompt`/`read_line`/`sudo` (the
  five functions ROADMAP.md's item 8 names) to their current locations by
  reading each one directly: `draw_prompt` `kmain.mx:939`-`957` (was `709`-
  `727`), `path_of` `kmain.mx:1682`-`1701` (was `1425`-`1443`), `fs_parent_of`
  `kmain.mx:1705`-`1747` (was `1448`-`1490`), `read_line` `kmain.mx:2196`-
  `2243` (was `1810`-`1858`), `sudo`'s password prompt `kmain.mx:3255`-`3280`
  (was `2435`-`2460`). While re-verifying each function's own open `BACKLOG.md`
  item against current source (not just updating the ROADMAP.md pointer),
  found two more drifted citations *inside* those items themselves: the
  `read_line`/`sudo` items each pointed at a wrap-guard they attributed to
  `print_inline()` (`kmain.mx:1795`-`1798` and, for `kread_line`, `kmain.mx:
  2935`-`2973`) — tracing `print_inline()` (`kmain.mx:2179`-`2189`) showed the
  `if g_pcol >= 80 { feed(); g_pcol = 0; }` guard itself has since moved into
  a helper it calls, `print_prog_byte()` (`kmain.mx:2171`-`2174`), so both
  items named the wrong function, not just a stale line number; and the
  `fs_parent_of` item's "24-byte `leaf` at both call sites" is now inaccurate
  on the count, not just the citation — a third call site exists
  (`kmain.mx:3118`, alongside the original two at `kmain.mx:1879` and
  `kmain.mx:2516`), added by one of the file-I/O-syscall passes after this
  item was written, still a 24-byte `leaf` there too. Done 2026-12-07: fixed
  all five items' own citations in place, corrected the `print_inline`/
  `print_prog_byte` attribution in both, corrected the call-site count in
  `fs_parent_of`'s, and fixed `ROADMAP.md`'s item 8 (`BACKLOG.md:1086,969,
  1021,917,1339` and `kmain.mx:939,1682,1705,2196,3255`, both lists verified
  against the files as they stand right now), adding a one-clause note there
  that these specific numbers are expected to drift again as both files grow
  and should be re-derived from the named functions rather than trusted
  blindly. Did not touch any kernel logic, `build.py`, or any other part of
  `ROADMAP.md` (its frozen "Measured" tables are exactly as the 2026-11-22
  note left them). Did not check off any of the five `BACKLOG.md` items
  themselves — the underlying overflow bugs are untouched and still need a
  human with a local QEMU boot, exactly as before; only their citations
  changed. Verified every corrected `kmain.mx:` citation by reading the
  exact cited lines directly against current source (not a range check),
  and confirmed the five items' current `BACKLOG.md:` line numbers by
  grepping their own opening lines after editing.

## Doc quality (found 2026-12-08, done same day)
- [x] The CI-status note above (originally added 2026-11-22, describing
  run #31) had gone stale without anyone updating it: `main` is still red
  on `windows-latest` today, but for a different, more serious reason, and
  the note no longer matched reality. Found 2026-12-08: every unchecked
  item in this backlog was still an explicitly out-of-scope code/
  build.py/QEMU-test/repo-structure change (re-read the whole file to
  confirm, matching every prior daily pass's finding), so this pass
  re-checked the one item here that cites a *live* external fact — CI
  status — rather than source, since nothing says those stay fixed once
  written. Pulled every CI run via `gh api repos/0xmortuex/MortOS/
  actions/runs` and its per-run `/jobs` and `/logs` endpoints and read the
  actual Windows job logs, not just conclusions:
  - Runs #32-#40 (2026-11-22 to 2026-11-30,
    https://github.com/0xmortuex/MortOS/actions/runs/46444583444 is #40)
    all passed both jobs clean — the run #31 `test_fs.py` flake this note
    first described never recurred in those 9 runs.
  - Run #41 (2026-12-01, commit `eb54247`,
    https://github.com/0xmortuex/MortOS/actions/runs/46673344948) failed
    on `windows-latest` at a *different* step, "Graphics test
    (`test_gfx.py`)" — `76 passed, 3 failed`, all three in the same
    group: `FAIL: deep: Esc reselects the directory just left, 18 levels
    up`, `FAIL: deep: exactly one bed is marked at every level`, `FAIL:
    deep: Enter acts on the reselected directory`. Chocolatey's `qemu`
    package was still `v2026.8.11` here (build `20260811`), the same
    build run #40 used successfully, so this looks like its own
    pre-existing flake in the deep-directory-navigation gfx test, not
    connected to what follows — left as a fresh, unactioned finding
    rather than folded into the item below.
  - Run #42 (2026-12-02, commit `58dfef5`,
    https://github.com/0xmortuex/MortOS/actions/runs/46908367682): the
    `choco install qemu` step pulled `v2026.12.1` (build `20261201`,
    Chocolatey has no version pin in `.github/workflows/ci.yml`) — the
    *first* run to get a `v2026.12.x` QEMU. `windows-latest` now failed at
    the very first boot step, "Build and boot to the shell"
    (`build.py boot-check`): `boot-check FAILED: no shell prompt on COM1
    within 60 s (QEMU exit: 1); COM1 so far:` — the COM1 text is empty,
    i.e. `qemu-system-i386.exe` produced no serial output at all and
    exited immediately with code 1 (`build.py:494`-`520` is the
    `boot_check()` function that prints this). Every step after that one
    failed too, but only because `.github/workflows/ci.yml` runs each
    later step under `if: ${{ !cancelled() }}` and each one's own
    `build.py`/pytest invocation re-builds and re-boots the kernel the
    same way — this is one failure cascading, not several independent
    ones.
  - Run #43 (2026-12-03, commit `6e8543e`,
    https://github.com/0xmortuex/MortOS/actions/runs/47132607817):
    Chocolatey tried to fetch `v2026.12.2`'s installer
    (`qemu-w64-setup-20261202.exe` from `qemu.weilnetz.de`) and the
    download itself failed with a TLS trust error — QEMU was never
    installed. An unrelated infra flake (transient CDN/TLS issue), not
    counted as evidence either way.
  - Run #44 (2026-12-04, commit `b0bce65`,
    https://github.com/0xmortuex/MortOS/actions/runs/47359154824):
    `v2026.12.2` installed successfully this time, and `windows-latest`
    failed with the identical `boot-check FAILED ... QEMU exit: 1;
    COM1 so far:` (empty) as run #42.
  - Run #45 (2026-12-07, commit `a1c12fa`, the current `main` HEAD,
    https://github.com/0xmortuex/MortOS/actions/runs/47848738033):
    `v2026.12.5` (build `20261205`) installed, and `windows-latest` failed
    the same way again.

  So three different `v2026.12.x` Windows QEMU builds (`.1`, `.2`, `.5`)
  have now each failed the exact same way on first boot, while the one
  `v2026.8.11` run in this window (#41) got past boot-check fine, and
  `ubuntu-latest`'s apt-pinned `qemu-system-x86` (`1:10.2.1+ds-1ubuntu3.4`
  in every run checked, confirmed in run #45's "Install QEMU and xorriso
  (Linux)" log) has passed every single run in this whole window with no
  exceptions. `git log --oneline eb54247..a1c12fa` (the four commits that
  triggered runs #42 through #45: `58dfef5`, `6e8543e`, `b0bce65`,
  `a1c12fa`) is all `docs:`-only — none touch `build.py`, `boot.s`,
  `idt.s` or `kmain.mx`'s boot path — so nothing in this repository
  changed to cause this; the evidence points at a regression (or a new
  incompatibility with this project's specific `qemu-system-i386.exe
  -display none -m 256 -accel tcg,tb-size=32 -monitor none -serial
  file:...` invocation, `build.py:470`, `:500`-`502`) introduced in a QEMU
  Windows build somewhere between `20260811` and `20261201`. Rewrote the
  stale item above in place to point here instead of re-describing run
  #31, and recorded the three-flavors-of-failure trace (version-pin
  regression, an unrelated deep-gfx-nav flake, an unrelated download
  flake) so a human doesn't have to re-derive it from the Actions UI.
  Doc/backlog-only change — did not touch `.github/workflows/ci.yml`,
  `build.py`, or any kernel source; pinning the `choco install qemu`
  version is exactly the kind of `build.py`/CI-config change this agent
  leaves for a human, per `BACKLOG.md`'s own safety rule. Did not run the
  citation-range or link-resolution scripts this pass — every citation
  added here is either a `kmain.mx`/`build.py` line already cited
  elsewhere in this file or a GitHub Actions run URL, neither of which
  those scripts check, and no `docs/*.md`/`README.md` file was touched.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] Run #41's three `test_gfx.py` "deep" failures (see above) are a
  distinct, seemingly pre-existing flake in the deep-directory-navigation
  reselection test, unrelated to the QEMU-version regression this pass
  focused on — it happened on the known-good `v2026.8.11` build. Worth a
  human re-running `test_gfx.py` a few times locally (or re-running CI
  once Windows boots again) to see if it's reproducible or was a one-off
  timing flake, before deciding whether it needs a fix.

## Doc quality (found 2026-12-09, done same day)
- [x] `ps` (`programs/ps.mx`, 43 lines) — a complete program that lists the
  process table — had no usage documentation anywhere in the repo beyond a
  passing name-drop: `docs/programs.md:52` lists it as "programs only"
  alongside `kill` and `ed`, but unlike `kill` (which gets its own paragraph
  under "Processes: what actually exists") `ps` had no description of its
  `-a` flag, its output columns, or what the default (no-argument) run
  actually shows. Found 2026-12-09: every unchecked item in this backlog was
  still an explicitly out-of-scope code/build.py/QEMU-test/repo-structure
  change (re-read the whole file to confirm, matching every prior daily
  pass's finding), so this pass looked for source that outgrew its own docs
  the same way the `ed` and `sysbounds.mx` passes did, and checked the two
  remaining "programs only" names from `docs/programs.md:52` since `ed` was
  already fixed on 2026-11-29 — `kill` turned out already documented, `ps`
  did not. Read `programs/ps.mx` in full and traced its exact output byte
  for byte: the header string (`programs/ps.mx:15`), the fixed column widths
  each row writes with `put_u32_w`/`put_pad` (PID 5, STATE 7, STATUS 8, UID
  4, then NAME with no padding), and the one non-obvious detail — a running
  process's STATUS field is a hardcoded `"       -"` literal (seven spaces
  and a dash, `programs/ps.mx:31`) rather than a computed value, sized to
  land in the same 8-column field `put_u32_w(proc_status(r), 8)` fills for
  an exited one. Cross-checked the "exactly two rows by default" claim
  against `proc_init()` (`kmain.mx:2257`-`2262`, the kernel's permanent slot
  0 record, state fixed at `1`/running, never touched again) and the
  existing "one permanent kernel record, the running program, and up to 7
  exited records" description already in this same doc file — confirmed `ps`
  itself always occupies the "running program" slot while its own syscall
  loop runs, so a plain `ps` with no disk history ever shows is the kernel
  plus itself. Also checked the usage-error branch (`programs/ps.mx:7`-`11`):
  any argument other than exactly `-a`, or more than one argument, prints
  `usage: ps [-a]` and exits 2. Done 2026-12-09: added a paragraph to
  `docs/programs.md`'s "Processes: what actually exists" section, right
  after the existing `kill` paragraph, covering `ps`'s header, column
  widths, the hardcoded running-status string, the default-vs--a row counts,
  and the usage-error case. Doc-only change, no kernel/build.py logic
  touched. Verified every new `file:line` citation by reading the exact
  cited lines against current source (not a range check), and wrote and ran
  a throwaway citation-range script (630 citations across `README.md` +
  `docs/*.md` + `ARCHITECTURE.md`/`ROADMAP.md`/`DECISIONS.md`/`BLOCKERS.md`/
  `CHANGELOG.md`, 0 out of range among those it could resolve — the external
  `Mort`-repo citation isn't a local file so it's silently skipped rather
  than flagged, same net effect as prior passes' explicit label) and a
  heading-slug link-resolution script (87 links; the same two pre-existing
  flagged anchors in `docs/shell.md`/`docs/programs.md` noted by the
  2026-12-04 pass showed up again, untouched by this change, and the link
  this pass's new paragraph sits near was not among them since the
  paragraph adds no new links or anchors).

## Doc quality (found 2026-12-10, done same day)
- [x] `docs/programs.md:50`-`53` states that `ls`, `cat` and `echo` "exist
  both as programs and as shell builtins" and that the builtin is "only the
  fallback" implying the two are interchangeable, but never actually
  compared their behavior. Found 2026-12-10: every unchecked item in this
  backlog was still an explicitly out-of-scope code/build.py/QEMU-test/CI
  change (re-read the whole file to confirm), so this pass went looking for
  source that had outgrown its own docs, same method as the `ps`/`ed`
  passes, and checked the one claim in `docs/programs.md` that had never
  been verified rather than just asserted: whether the builtin fallbacks
  really are full equivalents of the programs. They are not. Traced each
  builtin's exact dispatch condition in `run_command_impl` against its
  matching program: `cat`'s builtin (`kmain.mx:3068`-`3091`) and `echo`'s
  (`kmain.mx:3435`-`3439`) both match only `starts_with(cmd, "<name> ")`
  with no `streq(cmd, "<name>")` case, so a bare `cat`/`echo` on a machine
  that falls back to them (no disk, or a disk image predating
  `/bin/cat.bin`/`/bin/echo.bin`) falls through to `unknown command`
  (`kmain.mx:3443`-`3444`) instead of the program's own no-argument
  behavior (`programs/cat.mx:22`-`25`: prints `usage: cat <file>...`, exits
  2; `programs/echo.mx:3`-`14`: prints a blank line, exits 0) — confirmed by
  reading `try_migrated_program` (`kmain.mx:2873`-`2887`, which does gate on
  `streq(cmd, "cat")`/`streq(cmd, "echo")` to decide whether to *try* the
  program, a separate, earlier check from the builtin's own dispatch
  condition it falls through to on failure). `ls`'s builtin
  (`kmain.mx:2976`-`3027`) does have the matching `streq` case, but — like
  `cat` — treats everything after `"ls "` as one unsplit path (builtins
  slice the raw command string directly, e.g. `(cmd as u32 + 4) as *u8` for
  `cat`, rather than using the `argc`/`argv` word-splitting a program gets),
  so `ls /bin /home` resolves the literal nonexistent path `/bin /home`
  (traced through `fs_resolve`, `kmain.mx:1624`-on: it splits only on `/`
  and NUL, so the embedded space stays inside one path component) and
  prints `not found: /bin /home`, rather than listing both directories
  under their own `<dir>:` headers the way `programs/ls.mx:50`-`53` does
  for more than one argument. Done 2026-12-10: added a "The builtin
  fallbacks are not full equivalents" subsection to `docs/programs.md`
  right after the existing `ls`/`cat`/`echo` paragraph, covering all three
  gaps with the citations above. Doc-only change, no kernel logic touched
  (the behavior was traced statically from `fs_resolve`'s own split logic
  and the dispatch `streq`/`starts_with` conditions, not from a QEMU boot,
  since none of it depends on timing or hardware). Verified every new
  `file:line` citation by reading the exact cited lines against current
  source, re-ran the repo-wide citation-range script (unchanged from
  2026-12-09: 0 out of range) and the heading-slug link script (0 new
  broken links; the same two pre-existing flagged anchors from prior passes
  are untouched).

## Doc quality (found 2026-12-11, done same day)
- [x] The "two pre-existing flagged anchors in `docs/shell.md`/`docs/programs.md`"
  that the 2026-12-04, 2026-12-09, and 2026-12-10 passes each re-noted as a
  known, untouched link-check finding without ever resolving it. Found
  2026-12-11: every unchecked item in this backlog was still an explicitly
  out-of-scope code/build.py/QEMU-test/repo-structure change (re-read the
  whole file to confirm, matching every prior daily pass's finding), so this
  pass finally tracked down what those three passes' own throwaway scripts
  were actually flagging, instead of re-noting it a fourth time. The two
  flagged links are `docs/shell.md`'s link to `docs/fs-design.md` using
  anchor `fs-design.md#26-deletion--documented-limitation` and
  `docs/programs.md`'s link to `docs/testing.md` using anchor
  `testing.md#test_execpy--running-compiled-programs` —
  both anchors have a double hyphen where the target heading has an em dash
  flanked by spaces (`### 2.6 Deletion — documented limitation`,
  `` ### `test_exec.py` — running compiled programs ``). Wrote a from-scratch
  link-resolution script (GitHub-heading-slug rules: strip markdown
  formatting and punctuation, lowercase, then replace *each* space character
  with a hyphen) and ran it first with a naive `re.sub(r'\s+', '-', text)`
  space-collapsing step, which is what reproduced the "flagged" result these
  three passes kept seeing — but that collapsing step is wrong: GitHub's own
  anchor slugs do not collapse runs of hyphens (confirmed against this
  repo's own established, working convention — e.g. `docs/fs-design.md`'s
  real heading slug for "2.6 Deletion — documented limitation" already
  renders as the double-hyphen `26-deletion--documented-limitation`, which
  is exactly the anchor both links use, and every prior pass that *wrote* a
  new em-dash-heading link in this backlog used the same double-hyphen form
  and it worked). Fixing just that one collapsing bug in the checker script
  and re-running it across every `.md` file in the repo: 0 broken links.
  Net finding: both flagged anchors were correct all along; the three prior
  passes' own ad hoc verification scripts had the bug, not the docs. No doc
  or source file needed a change for this half of the pass. Re-ran the
  corrected link-resolution script one more time after this pass's own
  change below to confirm it still reports 0 broken links across `README.md`
  + all of `docs/*.md`.
- [x] `draw_text_abs` (`kmain.mx:445`-`456`) is dead code with a stale
  comment claiming an active purpose it no longer has. Found 2026-12-11
  while looking for a second, more substantive finding after closing out the
  anchor investigation above: re-ran the "grep every `fn` for call-site
  count" technique this backlog has used repeatedly (`fs_create`,
  `font_data.mxinc`, `net/dns.mx`, the `net/*.mx` unused-function cluster,
  `draw_tab`/`draw_topbar`) across every `.mx` file plus `boot.s` this time —
  previous passes using this technique predate the Borehole GUI rewrite
  (2026-11-10), so a fresh sweep was overdue. It turned up `draw_text_abs`:
  defined once, zero other occurrences of the name anywhere in the tree
  (`kmain.mx`, every `net/*.mx`, `ui/borehole.mx`, every `programs/*.mx`).
  Its own comment said it draws text "for desktop chrome" — chrome (window
  titles, the top bar) that the Borehole rewrite deleted wholesale, per this
  backlog's existing "OBSOLETE 2026-11-10" entries for `draw_tab`/
  `open_launcher`/`switch_app`. Confirmed `draw_glyph` itself (the function
  `draw_text_abs` wraps) is still very much alive, called directly by
  `ui/borehole.mx` (e.g. `ui/borehole.mx:578`) without going through this
  wrapper — so Borehole replaced the role, it didn't just lose the caller.
  Done 2026-12-11: rewrote the comment in place (`kmain.mx:445`, one line
  before and after so no citation below it shifted — verified `wc -l
  kmain.mx` is still 3809 lines before and after) to state it's unused and
  why, with the real replacement (`ui/borehole.mx` calling `draw_glyph`
  directly) named instead of the stale "desktop chrome" claim. Added a
  matching paragraph to `docs/architecture.md`'s existing "Orphaned files"
  section (previously only `font_data.mxinc`), citing the same grep result
  and the live `draw_glyph` call site. Comment/doc-only change, no kernel
  logic touched. Verified both new citations against current source and
  re-ran the corrected link-resolution script (0 broken) and a citation-
  range script scoped to `README.md` + `docs/*.md` (1366 `file:line`
  citations checked repo-wide including this backlog's own historical ones;
  0 out of range among `README.md`/`docs/*.md` — the only out-of-range/
  missing-file hits are in this file's own pre-rewrite historical entries,
  e.g. stale `net/settings.mx:` citations from before that file was deleted,
  which is this document's own established convention of leaving historical
  citations as they were, not a live-doc defect).

### Follow-ups found but not actioned (new, for a future pass)
- [ ] `git rm`-ing the `draw_text_abs` function body (`kmain.mx:445`-`456`,
  now confirmed dead and documented above) is safe for a human to do without
  a QEMU boot test — deleting an uncalled function changes no behavior — but
  is left undone here since removing code (as opposed to fixing a comment
  about it) is outside this docs-only pass's scope. Same category as the
  already-open `git rm font_data.mxinc` item above.

## Doc quality (found 2026-12-13, done same day)
- [x] `docs/borehole-concept.md`'s "Navigation" section cited `ui_objects_key`,
  `ui_core_key`, `ui_machine_key` and `ui_terminate_key` at `ui/borehole.mx:1195`,
  `:1342`, `:1548` and `:1619` for the claim that Backspace climbs back up exactly
  like Esc in those four screens — all four citations had drifted from later edits
  to `ui/borehole.mx` (the real `fn` lines are `1188`, `1333`, `1541` and `1613`).
  Found 2026-12-13: every unchecked item in this backlog was still an explicitly
  out-of-scope code/build.py/QEMU-test/CI/repo-structure change (re-read the whole
  file to confirm, matching every prior daily pass's finding), so this pass grepped
  every `ui/borehole.mx:` citation across `README.md`/`docs/*.md`/`BACKLOG.md` (the
  same citation-drift class the 2026-12-11 pass found in `kmain.mx` comments) and
  checked each one against the current file. Only `docs/borehole-concept.md`'s four
  key-handler citations had drifted; every other `ui/borehole.mx:` citation in
  `README.md`/`docs/accounts.md`/`docs/architecture.md`/`docs/hardware.md`/
  `docs/memory-map.md`/`docs/networking.md`/`docs/programs.md`/`docs/shell.md`
  (18 more citations, checked by reading the exact cited line in each case, not
  just a range check) still lands on the function or statement it names. While
  fixing the citation, re-verified the underlying claim itself is still true by
  reading all four key handlers (`ui_objects_key` `ui/borehole.mx:1188`-`1196`,
  `ui_core_key` `:1333`-`1346`, `ui_machine_key` `:1541`-`1549`, `ui_terminate_key`
  `:1613`-`1625`): each still has `if sc == 1 || sc == 14 { ... }` (scancode 1 is
  Esc, 14 is Backspace) driving the identical climb-out call the bare Esc case
  would. Also checked the doc's contrasting claim that the lock screen's Backspace
  "deletes the last character typed" rather than climbing out: `ui_lock_key`
  (`ui/borehole.mx:1684`-`1708`) has a separate `sc == 14` branch (`:1695`-`1700`)
  that decrements `g_lock_len` and redraws the field, with no climb-out call —
  confirmed accurate, and added this citation to the doc since it previously had
  none. Done 2026-12-13: fixed all four drifted line numbers in place and added
  the `ui_lock_key` citation backing the existing contrast sentence. Doc-only
  change, no kernel/build.py logic touched (the behavior was read statically from
  the scancode dispatch, not from a QEMU boot). The edited sentence adds no new
  markdown links or headings, so no link-resolution re-check was needed.

## Doc quality (found 2026-12-14, done same day)
- [x] The CI-status thread tracked since 2026-11-21 above (`main` red on
  `windows-latest` from an upstream QEMU-version regression, most recently
  detailed in the 2026-12-08 entry above) is resolved: CI is green on both
  platforms again as of the latest run. Found/confirmed 2026-12-14: every
  unchecked item in this backlog was still an explicitly out-of-scope
  code/build.py/QEMU-test/repo-structure change (re-read the whole file to
  confirm, matching every prior daily pass's finding), so this pass
  re-checked the one tracked *live* external fact in this backlog — CI
  status — the same way the 2026-11-22 and 2026-12-08 passes did, since
  nothing says a red CI stays red once written. Pulled every run via `gh
  api repos/0xmortuex/MortOS/actions/runs` (branch `main`) and each run's
  per-job and per-job-log endpoints:
  - Runs #46-#49 (2026-12-08 to 2026-12-11, commits `3d387c9`/`317def5`/
    `2d32f1b`/`dced94b`) all failed `windows-latest` the identical way the
    2026-12-08 entry already described: Chocolatey's `qemu` package stayed
    at `v2026.12.5` (build `20261205`) across all four runs, and each one's
    "Build and boot to the shell" step printed `boot-check FAILED: no shell
    prompt on COM1 within 60 s (QEMU exit: 1); COM1 so far:` (empty) before
    every later step failed as the same cascade; `ubuntu-latest` passed all
    four runs cleanly.
  - Run #50 (2026-12-13, commit `3c6e471`,
    https://github.com/0xmortuex/MortOS/actions/runs/49124170331):
    Chocolatey pulled `v2026.12.11` (build `20261211`, installer
    `qemu-w64-setup-20261211.exe` from `qemu.weilnetz.de`) — the first
    Windows QEMU build newer than the three (`.1`/`.2`/`.5`) the
    2026-12-08 entry already confirmed broken — and both jobs passed in
    full, every step through `test_gfx.py`, on both platforms.
  This narrows the regression window the 2026-12-08 entry left open:
  broken on Windows in QEMU `v2026.12.1` through at least `v2026.12.5`,
  fixed by `v2026.12.11`. No CI run in this repository's history used a
  Windows QEMU build between `.5` and `.11`, so the exact upstream fix
  commit stays unknown — not something a docs-only pass can narrow further
  without triggering extra CI runs, which is outside this agent's scope.
  `git log --oneline dced94b..3c6e471` is a single `docs:` commit, so
  nothing in this repository caused the change either way, consistent with
  the 2026-12-08 entry's own conclusion that this was an upstream QEMU
  Windows regression, not a MortOS bug. Done 2026-12-14: checked off the
  original 2026-11-21 tracking item above (it was pointing at a now
  outdated "CI is red" claim) with a note forward to this entry, rather
  than editing the 2026-12-08 entry's own prose, since that entry is a
  direct account of that day's `gh api` output and shouldn't be rewritten
  to describe a later day's runs. Doc/backlog-only change — did not touch
  `.github/workflows/ci.yml`, `build.py`, or any kernel source. Did not
  re-run the citation-range/link-resolution scripts: no `file:line`
  citation or markdown link was added or changed, only GitHub Actions run
  IDs and QEMU version strings, which those scripts don't check.

### Follow-ups found but not actioned (new, for a future pass)
- [x] `ROADMAP.md`'s "What's changed since this audit" CI bullet
  (`ROADMAP.md:37`-`42`) still names run #31 (2026-11-21) as the latest
  known CI status, which has been superseded twice over in `BACKLOG.md`
  since (the 2026-12-08 entry and this 2026-12-14 entry) without
  `ROADMAP.md` itself being updated to point at either. Worth rewriting
  that bullet to defer to `BACKLOG.md`'s own CI-status thread instead of
  repeating a run number that will keep going stale — the same way
  `ROADMAP.md`'s own "has not been re-walked" note already defers to
  `BACKLOG.md` for the memory-safety bugs (ranked gap 8). Done 2026-12-15:
  rewrote `ROADMAP.md:37`-`47` to drop the hardcoded run #31/`test_fs.py`
  claim entirely and instead point at `BACKLOG.md`'s CI-status thread by
  name ("search that file for \"CI-status thread\""), summarizing the
  thread's latest entry (`BACKLOG.md:3791`-`3838`, 2026-12-14: green on
  both platforms again, after an upstream QEMU-on-Windows regression in
  Chocolatey builds `v2026.12.1`-`.5` that the thread traced and confirmed
  fixed by `v2026.12.11`, run #50, 2026-12-13). Re-verified the cited
  `BACKLOG.md:3791`-`3838` range still holds that exact entry (re-read it
  in full) and that the run #50 URL in that entry matches what I quoted.
  Doc-only change (`ROADMAP.md`), no kernel/build.py/CI-config logic
  touched. Did not re-run the repo-wide citation-range/link-resolution
  scripts: the only citations touched are `BACKLOG.md:` line numbers and
  a GitHub Actions run URL, neither of which those scripts check, and no
  `docs/*.md`/`README.md` file or markdown link was touched.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake (first
  noted as a fresh, unactioned finding in the 2026-12-08 entry's own
  follow-up above) has not recurred in any run since — runs #46-#50 all
  show `test_gfx.py` passing in full wherever it ran — but five runs over
  eleven days isn't enough to call it fixed rather than just rare. Still
  worth a human keeping an eye on it rather than closing the question
  outright.

## Doc quality (found 2026-12-16, done same day)
- [x] `docs/architecture.md`'s "Borehole interface" section described
  `restore_desktop()` right after the sentence "Lock and Sleep return to
  whichever scene opened them (`g_return_scene`)" — reading the two
  sentences together left the strong impression that `restore_desktop()`
  is how Lock/Sleep exit. Found 2026-12-16: every unchecked backlog item
  was still an explicitly out-of-scope code/build.py/QEMU-test change
  (re-read the whole file to confirm, matching every prior daily pass's
  finding — citation-range script also re-run fresh this pass: 675
  citations across `README.md`+`docs/*.md`+`ARCHITECTURE.md`/`ROADMAP.md`/
  `DECISIONS.md`/`BLOCKERS.md`/`CHANGELOG.md`, 0 out of range beyond the
  already-known, already-labeled external `mort/parser.py` citation; link
  check also re-run fresh, 96 relative links, 0 broken beyond the two
  already-known double-hyphen em-dash anchors noted in earlier entries),
  so this pass went back to the still-open "dead `restore_desktop()`"
  Code follow-up (tracked since 2026-11-10) to re-verify it's still
  accurate before leaving it untouched again, and re-read the actual
  Lock/Sleep exit paths while there. They don't call `restore_desktop()`
  at all: a correct password in `ui_lock_key` (`ui/borehole.mx:1688`) and
  any key on the sleep screen, via `ui_on_key`'s `SC_SLEEP` branch
  (`ui/borehole.mx:1935`), both call `ui_show_scene(g_return_scene,
  false)` instead — which can land on any scene, not just the shell
  gallery. `restore_desktop()` (`ui/borehole.mx:1836`-`1843`) always sets
  `g_scene = SC_SHELL` unconditionally, so even if something did call it,
  it couldn't implement "return to whichever scene opened them" — it's a
  different mechanism for a different, currently-nonexistent caller.
  Re-confirmed by a fresh grep across every `kmain.mx`/`ui/borehole.mx`/
  `net/*.mx` line: `restore_desktop` still has exactly one match, its own
  `fn` line — same finding as 2026-11-10, still true five weeks later.
  Done 2026-12-16: rewrote the two sentences in `docs/architecture.md` to
  name the real exit mechanism and both its call sites, then describe
  `restore_desktop()` as the separate, still-unreferenced function it is,
  with a pointer to this file's own open Code follow-up rather than
  guessing at an answer. Doc-only change (`docs/architecture.md`), no
  kernel/build.py logic touched. Verified both new `ui/borehole.mx`
  citations (`:1688`, `:1935`) and the `restore_desktop()` range
  (`:1836`-`1843`) by reading the exact lines against current source, and
  re-ran both checker scripts after the edit: 678 citations (3 added), 0
  out of range beyond the one already-known external citation; 96 links,
  0 broken beyond the two already-known anchors.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The underlying code question this pass left untouched is still
  open: is `restore_desktop()` (`ui/borehole.mx:1836`-`1843`) a serial-
  console hook that was meant to land alongside the `feat/boot-tests-ci`
  serial-input work and didn't, or just a comment describing a plan that
  never got picked up? A human would need to trace the serial-input
  handling path (added by `7159acd`) and either wire this in or delete it
  as dead code, plus a QEMU/serial boot test either way — not a doc fix
  on its own. Same item first opened 2026-11-10; still true 2026-12-16.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake (tracked
  since the 2026-12-08 entry) still has not recurred in any run since —
  unchanged this pass, not re-checked today beyond noting it's still the
  one open monitoring item in this file.

## Doc quality (found 2026-12-17, done same day)
- [x] `ROADMAP.md`'s frozen 2026-11-08 feature matrix still carried a fully
  stale row: "Processes and threads | Missing | Read: no task structures.
  One synchronous program. Measured: `ps` gives `unknown command`"
  (`ROADMAP.md:97`, line number before this pass's edit). Found 2026-12-17:
  every unchecked backlog item above was still an explicitly out-of-scope
  code/build.py/QEMU-test change (re-read the whole file to confirm,
  matching every prior daily pass's finding), so this pass went looking for
  a feature-matrix row the existing "What's changed since this audit"
  section (`ROADMAP.md:12`-`53`) hadn't yet caught up to, the same technique
  that produced several of that section's own bullets. The "Programs" bullet
  there already flags `ps`/`kill` as real `/bin` programs and the stale
  "Editor: Missing" row, but never mentioned the separate "Processes and
  threads" row two lines below it in the matrix, even though the same
  `ps`-gives-`unknown command` claim it quotes is exactly as stale. Read
  `kmain.mx`'s process code in full to ground the fix: a real 8-record
  process table (`g_proc`, `kmain.mx:46`) now exists, populated by
  `proc_init` (`kmain.mx:2257`-`2262`, the kernel's permanent pid-1 record),
  `proc_start` (`kmain.mx:2265`-`2297`) and `proc_finish`
  (`kmain.mx:2312`-`2317`), read by `ps` through syscall 14 (`sys_procnext`,
  `kmain.mx:2545`-`2561`) and ended by `kill` through syscall 15
  (`sys_kill`, `kmain.mx:2563`-`2569`) — already documented in full by
  `docs/programs.md`'s "Processes: what actually exists" section and
  `BLOCKERS.md`'s "Process model" section, and summarized in
  `ARCHITECTURE.md:109`, so none of this was new research, just an
  unflagged cross-reference the ROADMAP amendment section had missed. Still
  true and unchanged: no scheduler, no preemption, and at most one program
  alive at a time (confirmed by re-reading `BLOCKERS.md`'s "not real, and
  not pretended" paragraph). Done 2026-12-17: added a new bullet to
  `ROADMAP.md`'s "What's changed since this audit" section naming the row
  and both stale halves, citing every function above plus the three docs
  that already cover the real behavior — following the section's own
  established convention of amending via a new dated bullet rather than
  editing the frozen table itself (same convention used for the CI bullet,
  2026-12-15 entry above). Doc-only change (`ROADMAP.md`), no kernel/
  build.py logic touched. Verified every new `kmain.mx:` citation by
  reading the exact lines against current source (not range-checked only)
  and re-ran the repo-wide markdown-link resolution check across
  `README.md` + all of `docs/*.md` + `ROADMAP.md`/`ARCHITECTURE.md`/
  `BLOCKERS.md`/`CHANGELOG.md`/`DECISIONS.md`: 0 broken relative links. This
  bullet adds no new link, so no citation-range script was needed beyond
  the manual line-by-line read.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The underlying code question left open from 2026-11-10/2026-12-16 is
  still open: is `restore_desktop()` (`ui/borehole.mx:1836`-`1843`) an
  intended serial-console hook that never got wired in, or dead code? Not
  re-investigated this pass; carried forward unchanged.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.

## Doc quality (found 2026-12-18, done same day)
- [x] `docs/settings.md` had **zero** `file.mx:line` citations — every other
  file under `docs/` has dozens (`docs/accounts.md` 70, `docs/shell.md` 141,
  `docs/networking.md` 87, down to `docs/testing.md`'s smallest at 6), but
  `settings.md` had none at all, despite describing real functions and
  globals throughout (`ui_compose_machine()`, `ui_machine_run()`,
  `ui_clock_text()`, `rtc_reg()`, `g_heap_brk`, `g_our_ip`, etc.) — a direct
  miss against this file's own rule that "every factual claim in a doc must
  be grounded in the actual source (cite `file:line`)". Found 2026-12-18:
  every unchecked backlog item above was still an explicitly out-of-scope
  code/build.py/QEMU-test change (re-read the whole file to confirm,
  matching every prior daily pass's finding), so this pass measured
  citation density across every file in `docs/` with a quick grep count
  looking for the next uncovered angle, rather than re-running the
  citation-range/link-resolution checks cold again — `settings.md` stood
  out immediately. Read every function and global the file names in
  `ui/borehole.mx` (`ui_compose_machine` `:1441`-`1492`, `ui_ram_mib`
  `:1367`-`1383`, `ui_machine_uptime` `:1494`-`1497`, `ui_init`'s resolution
  check `:1865`-`1868`, `ui_fatal` `:87`-`96`, `ui_machine_run`
  `:1518`-`1531`, `ui_machine_key` `:1541`-`1549`, `ui_clock_text`
  `:545`-`558`, the `M`-key dispatch `:743` and `:1845`-`1849`) and
  `kmain.mx` (`g_ticks` `:16`, `g_disk_ok` `:23`, `g_fs_ok` `:24`,
  `g_heap_base` `:75`, `g_heap_brk` `:77`, `rtc_reg` `:3646`-`3648`,
  `fs_now` `:1532`-`1538`), plus the `net/*.mx` globals and functions behind
  every Actions-table row (`net/netapp.mx`, `net/netcfg.mx`,
  `net/rtl8139.mx`, `net/hci_usb.mx`, `net/hardware.mx`, `net/audio.mx`) to
  verify each existing claim against current source before citing it — all
  checked out accurate, no drift found, this was purely a missing-citation
  gap. Done 2026-12-18: added a `file:line` citation next to every claim in
  `docs/settings.md`, following this repo's established format (single
  line in parens, or a `` `:N`-`M` `` range for a cited function/block), and
  wrote precise sub-ranges (e.g. `ui_init`'s two-line resolution check,
  not its whole body) where the claim covers only part of a function.
  Doc-only change (`docs/settings.md`), no kernel/build.py logic touched.
  Verified every new citation by reading the exact lines against current
  source (not range-checked only), and wrote a throwaway Python check
  (not committed) that walked every `file.mx:line` citation across
  `README.md` + all of `docs/*.md` + `ROADMAP.md`/`ARCHITECTURE.md`/
  `BLOCKERS.md`/`CHANGELOG.md`/`DECISIONS.md`: 626 citations, 0 out of
  range (the known external `mort/parser.py` citations use a different
  `path:N-M` format inside one backtick pair and aren't matched by either
  this check or the stricter one past passes used, so they're excluded
  from both the same way). A second throwaway check resolved all 88
  relative markdown links the same way: 0 newly broken, reproducing the
  same two already-known double-hyphen em-dash anchors noted in the
  2026-12-16 entry and no others.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The underlying code question left open from 2026-11-10/2026-12-16 is
  still open: is `restore_desktop()` (`ui/borehole.mx:1836`-`1843`) an
  intended serial-console hook that never got wired in, or dead code? Not
  re-investigated this pass; carried forward unchanged.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.

## Doc quality (found 2026-12-19, done same day)
- [x] `docs/programs.md`'s syscall ABI section already stated the path-length
  rule ("up to 63 characters, with each component up to 23") but named no
  function and cited no line — a miss against this file's own grounding
  rule, and a loose end `docs/fs-design.md`'s `fs_parent_of` overflow
  writeup (2026-10-08 entry above) left unexplained: that overflow needs an
  over-length path to reach `fs_parent_of` at all, so why does it hit the
  shell's `mkdir`/`write` but apparently never the syscall-level `write
  file`/`stat`/`readdir`/`read file` calls programs use for the exact same
  operations? Found 2026-12-19: every unchecked backlog item above was
  still an explicitly out-of-scope code/build.py/QEMU-test change (re-read
  the whole file to confirm, matching every prior daily pass's finding),
  and a fresh `fn`-call-site-vs-every-doc name search across
  `kmain.mx`+`net/*.mx` (472 functions checked this time, including
  `programs/`/`ui/borehole.mx`) turned up mostly already-known
  small-accessor false positives, but one real miss: `path_check`
  (`kmain.mx:2414`-`2435`), a 21-line function with actual logic (not a
  one-line accessor), referenced by name in zero docs despite enforcing the
  exact rule `docs/programs.md` already states in prose. Traced it in full:
  it runs first in all four path-taking syscall handlers — `sys_stat`
  (`kmain.mx:2467`-`2475`), `sys_readdir` (`kmain.mx:2477`-`2494`),
  `sys_fread` (`kmain.mx:2496`-`2506`), `sys_fwrite`
  (`kmain.mx:2508`-`2543`) — at `kmain.mx:2468`/`2478`/`2497`/`2509`, each
  returning its `-ENAMETOOLONG` (36) or `-EFAULT` (14) immediately on a
  nonzero result, before `fs_resolve` or `fs_parent_of` ever run. Its own
  header comment names exactly why: "Bounds match the kernel's fixed path
  buffers (fs_parent_of: 64 and 24 bytes)" (`kmain.mx:2412`-`2413`) — the
  same 64-byte `ppath`/24-byte `leaf` buffers the 2026-10-08 overflow
  writeup already covers. Grepped every call site of `fs_parent_of`
  (exactly three, confirmed by grep, not an undercount): `fs_mkdir`
  (`kmain.mx:1879`, no `path_check` anywhere upstream — reached straight
  from the shell's `mkdir ` dispatch, `kmain.mx:3028`-`3029`), `write`'s
  create path (`kmain.mx:3118`, same — shell's `write ` dispatch,
  `kmain.mx:3092`-`3093`, calls `fs_parent_of` directly with no validation
  of its own), and `sys_fwrite` (`kmain.mx:2516`, reached only after its own
  `path_check` call at `kmain.mx:2509` has already returned `0`). So the
  split is exactly as suspected, and deliberate rather than an oversight in
  one direction or the other: the syscall file API validates length before
  ever touching the filesystem layer, and the shell's `mkdir`/`write`
  commands were simply never given the same guard. Done 2026-12-19: added a
  citation to `path_check` to `docs/programs.md`'s existing path-length
  sentence, and a new paragraph to `docs/fs-design.md` right after the
  `fs_parent_of` overflow paragraph it explains, cross-linked both ways.
  Doc-only change (`docs/programs.md`, `docs/fs-design.md`), no
  kernel/build.py logic touched — `path_check` and `fs_parent_of` were read,
  not edited. Verified every new citation by reading the exact lines
  against current source (not range-checked only), and wrote a throwaway
  Python link-resolution check (not committed) over `README.md` + all of
  `docs/*.md`: 0 broken relative links, including the two new ones added
  this pass.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The underlying code question left open from 2026-11-10/2026-12-16 is
  still open: is `restore_desktop()` (`ui/borehole.mx:1836`-`1843`) an
  intended serial-console hook that never got wired in, or dead code? Not
  re-investigated this pass; carried forward unchanged.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.
- [x] `path_check` (`kmain.mx:2414`-`2435`) is itself worth a second look by
  a human with a local QEMU boot test: it rejects a path over 63 total/23
  per-component characters with `ENAMETOOLONG`, but `user_str_ok`
  (`kmain.mx:2394`-`2410`, called first, `kmain.mx:2415`) only checks that
  the string lies in a permitted range and is NUL-terminated *within* it —
  not investigated how long a string it tolerates before giving up, so
  there may be a second, larger bound (or none) interacting with the
  63-character one in a way this pass did not trace. Doc-only risk, not a
  known bug — flagged for a future pass to either grounded-document or rule
  out, not acted on today. **Resolved 2026-12-20** (see entry below): there
  is a second, larger bound, and it never weakens `path_check`'s own limit.

## Doc quality (found 2026-12-20, done same day)
- [x] Closed the open question above (carried from 2026-12-19): read
  `user_str_ok` (`kmain.mx:2394`-`2410`) in full. It gates `path_check` by
  requiring the pointer to fall in one of the two ranges a syscall pointer
  may ever point into — `0x00A00000`-`0x00A20000` (128 KiB, the program's
  image/bss/stack) or `0x009F0100`-`0x009F0800` (1,792 bytes, the line
  buffer/argv area), both already named in `docs/programs.md`'s
  pointer-bounds paragraph — then scans forward byte by byte for a NUL,
  stopping (and returning `false`) at that range's end if it never finds
  one (`kmain.mx:2396`-`2399` for the range checks, the loop itself
  `kmain.mx:2404`-`2408`). So its bound is real and finite (131,072 or
  1,792 bytes depending which range `p` is in), not unbounded and not a
  fixed constant — but both figures are larger than `path_check`'s own
  63-character limit, so for any string that actually reaches
  `path_check`'s component-counting walk, that walk's own 63-character
  check fires first; `user_str_ok`'s only visible effect is on a pointer
  into the 128 KiB range whose buffer is never NUL-terminated at all, where
  it scans up to the full 131,072 bytes before giving up and returning
  `-EFAULT` (14) — a bounded but comparatively long scan, not a second,
  smaller `ENAMETOOLONG` cutoff. Verified the two range constants and the
  loop logic by reading `kmain.mx:2394`-`2410` directly (not summarized
  from memory) and cross-checked both ranges' sizes and names against
  `docs/programs.md`'s existing pointer-bounds paragraph (lines 146-151)
  to confirm consistent terminology before writing the new text. Done
  2026-12-20: added a paragraph to `docs/fs-design.md` right after the
  existing `path_check`/`fs_parent_of` paragraph it extends, with the new
  `kmain.mx:2394`-`2410`, `kmain.mx:2396`-`2397`, and `kmain.mx:2398`
  citations, cross-linked to `docs/programs.md`'s pointer-bounds table.
  Doc-only change (`docs/fs-design.md`), no kernel/build.py logic touched —
  `user_str_ok` and `path_check` were read, not edited. Verified every new
  citation by reading the exact lines against current source (not
  range-checked only), and wrote a throwaway Python citation-range check
  (not committed) over `README.md` + all of `docs/*.md` +
  `ROADMAP.md`/`ARCHITECTURE.md`/`BLOCKERS.md`/`CHANGELOG.md`/
  `DECISIONS.md`: 640 `file.mx:line`/`file.s:line`/`file.py:line` citations
  checked, 0 out of range. A second throwaway check resolved all 75
  relative markdown links across `README.md` + `docs/*.md`: 0 broken,
  reproducing the same already-known double-hyphen em-dash anchor noted in
  past entries and no new breakage.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The underlying code question left open from 2026-11-10/2026-12-16 is
  still open: is `restore_desktop()` (`ui/borehole.mx:1836`-`1843`) an
  intended serial-console hook that never got wired in, or dead code? Not
  re-investigated this pass; carried forward unchanged.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.

## Doc quality (found 2026-12-21, done same day)
- [x] `docs/architecture.md`'s "console seam" paragraph documented that
  `put_cell_at`'s graphics branch keeps shell text in `g_cells` regardless of
  which scene is on screen, but never mentioned that the same `put_cell_at`
  call also mirrors every cell to COM1 — unconditionally, with no scene gate
  at all — so the serial side of "the console seam" had no doc anywhere,
  despite `serial_mirror`, the function that does it, having real,
  non-trivial logic (row/column tracking, backspace-based resync, a control-
  byte substitution) that no doc named by that function. Found 2026-12-21:
  every unchecked backlog item above was still an explicitly out-of-scope
  code/build.py/QEMU-test change (re-read the whole file to confirm,
  matching every prior daily pass's finding), so this pass ran the usual
  `fn`-name-vs-every-doc search across `kmain.mx`+`net/*.mx`+`ui/borehole.mx`+
  `programs/**/*.mx` (474 functions checked) and, among the usual small-
  accessor false positives, found a cluster worth reading in full: `serial_
  putc`/`serial_newline`/`serial_mirror`/`enable_cursor` (`kmain.mx:576`-
  `623`). Traced `serial_mirror`'s only caller, `put_cell_at`
  (`kmain.mx:752`-`759`): it calls `serial_mirror(row, col, ch)` at
  `kmain.mx:753`, *before* branching on `g_gfx`, so every cell write reaches
  COM1 whether or not graphics mode is active. Cross-checked that against
  `ui_put_cell` (`ui/borehole.mx:581`-`590`), which keeps every cell in
  `g_cells` unconditionally but only calls `ui_cell_draw` — the actual pixel
  paint — when `g_scene == SC_SHELL && !g_wipe_on` (`:588`-`589`): the scene
  gate decides only what gets drawn, never what gets mirrored to serial. Net
  effect, previously undocumented: a COM1 session can run shell commands and
  read their full output while the display shows the surface, Objects, a
  core sample, or the lock screen — none of which pause or redirect the
  mirror. Also read `clear_screen`/`scroll_up`/`move_cursor`
  (`kmain.mx:793`-`801`, `:805`-`824`, `:896`-`906`) end to end looking for a
  matching serial branch and found none in any of the three — only
  `put_cell_at` and `feed()` (`kmain.mx:827`-`835`) ever touch
  `g_ser_row`/`g_ser_col` (`kmain.mx:51`-`52`) — so `clear` has no effect on
  COM1 at all; the next mirrored cell just resyncs to its own row/column with
  nothing marking where a clear happened. Done 2026-12-21: added a new
  paragraph to `docs/architecture.md` right after the existing "console
  seam" paragraph it extends, naming `serial_mirror`'s resync algorithm (new
  row -> CRLF via `serial_newline`, `kmain.mx:598`-`602`; column change ->
  padding spaces or backspaces; any byte below 32 or equal to 127 ->
  substituted with `?`, `kmain.mx:617`-`618`) and the scene-independence
  finding above, all cited. Doc-only change (`docs/architecture.md`), no
  kernel/build.py logic touched — every function named was read, not edited.
  Verified every new `file:line` citation by reading the exact lines against
  current source line-by-line (not range-checked only; caught and fixed one
  of my own draft citations this way — `feed()`'s closing brace is
  `kmain.mx:835`, not `:836`, a blank line, before committing) and re-ran a
  throwaway link-resolution check over `README.md` + all of `docs/*.md` +
  `ROADMAP.md`/`ARCHITECTURE.md`/`BLOCKERS.md`/`CHANGELOG.md`/`DECISIONS.md`:
  0 broken relative links (this pass added none). Also noticed in passing,
  but did not act on since it's a separate, smaller issue: `BLOCKERS.md`'s
  "Compiler checked" line cites an absolute local path
  (`` `C:\Claude code free\Mort` ``) specific to the file's original human
  author's own machine, rather than the reproducible pinned-commit citation
  `ROADMAP.md:135` already uses for the identical fact (`build.py`'s
  `MORT_COMMIT`, `build.py:36`) — left as a follow-up below rather than
  risking two unrelated edits in one commit.

### Follow-ups found but not actioned (new, for a future pass)
- [x] The underlying code question left open from 2026-11-10/2026-12-16 is
  still open: is `restore_desktop()` (`ui/borehole.mx:1836`-`1843`) an
  intended serial-console hook that never got wired in, or dead code? Not
  re-investigated this pass; carried forward unchanged. (Worth noting: this
  pass established that COM1 output already reaches the shell seamlessly
  through `put_cell_at`/`serial_mirror` with no scene gate at all, regardless
  of what `restore_desktop()` does or doesn't do — so whatever gap
  `restore_desktop()` was meant to fill, it is not shell-output mirroring,
  which was never missing.) Resolved 2026-12-23: it is confirmed dead,
  superseded code, not an unwired hook. `restore_desktop()`'s own comment
  (`ui/borehole.mx:1834`-`1835`) says it exists for "a caller outside the
  keyboard path (the serial console)" to put the shell up at once, no
  reveal. Grepped for what actually brings the shell up for serial input:
  `serial_service()` (`kmain.mx:714`-`742`), the idle-loop function that
  runs waiting COM1 input through the shell from whatever scene is on
  screen, matches that description exactly — but at its one scene-switch
  site (`kmain.mx:729`) it calls `ui_show_scene(SC_SHELL, false)`, not
  `restore_desktop()`. `ui_show_scene` (`ui/borehole.mx:1802`-`1811`) is
  the same function Lock and Sleep use to return; it composes the shell
  and then runs the normal animated reveal (`ui_reveal` at
  `ui/borehole.mx:1810`), so serial-triggered scene switches already pay
  the reveal-wipe cost `restore_desktop()`'s comment says to skip.
  Re-grepped `restore_desktop` across every `*.mx` file (confirmed still
  exactly one match, its own `fn` line) to rule out a second, newer call
  site before writing this up. Doc-only change: added a paragraph to
  `docs/architecture.md` right after the existing `restore_desktop()`
  sentence, naming `serial_service()`/`ui_show_scene()` as the actual
  mechanism and citing all four ranges above; no kernel logic touched or
  proposed, since the finding is "already superseded," not "needs
  wiring up." Verified every new `file:line` citation by reading the
  exact lines against current source (not range-checked only) and
  re-ran a throwaway link-resolution check over `README.md` + all of
  `docs/*.md` + `ROADMAP.md`/`ARCHITECTURE.md`/`BLOCKERS.md`/
  `CHANGELOG.md`/`DECISIONS.md`: 0 broken relative links (this pass
  added none).
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.
- [x] `BLOCKERS.md`'s "Compiler checked" line (just above the Language gaps
  table) cites `` `C:\Claude code free\Mort` `` — an absolute path on the
  file's original author's own machine, meaningless to any other reader and
  unverifiable from this repo. `ROADMAP.md:135` already states the identical
  fact (the Mort compiler commit this repo's language-gap claims were
  checked against) in a reproducible form: the pinned
  [Mort compiler](https://github.com/0xmortuex/Mort) repo at the commit
  `build.py`'s `MORT_COMMIT` constant names (`build.py:36`), currently
  `69c7052`. A future pass could reword `BLOCKERS.md`'s line to match — small
  enough to do alongside its own next content change, or standalone. Found
  2026-12-21 while looking for fresh doc gaps. Done 2026-12-22: reworded
  `BLOCKERS.md:32` to the same reproducible form `ROADMAP.md:135` already
  uses — "the pinned [Mort compiler](https://github.com/0xmortuex/Mort) repo
  at the commit `build.py`'s `MORT_COMMIT` names (`build.py:36`), currently
  `69c7052`" — in place of the stale local path. Verified `build.py:36` is
  still `MORT_COMMIT = "69c7052bf6aa2b35b7eaac4eaca46e59eb8e9ae8"` (matches
  the `69c7052` short form both files already quote) and grepped the repo's
  `*.md` files for the old path string to confirm no other copy remains.
  Comment/doc-only change (`BLOCKERS.md`), no kernel/build.py logic touched.

## Doc quality (found 2026-12-24, done same day)
- [x] README's own "Roadmap" section (not the root `ROADMAP.md` audit file)
  still read "More syscalls (file I/O from programs, spawn) and a richer
  program ABI" as an unstarted wishlist item, but two of its three parts
  have already shipped: `on_syscall` (`kmain.mx:2574`-`2633`) now dispatches
  15 syscalls, not 4, and file I/O (`sys_stat`/`sys_readdir`/`sys_fread`/
  `sys_fwrite`, numbers 9-12), `argc`/`argv` (7-8), `exit` (6), a process
  list and `kill` (14-15) are all live and already documented in full in
  `docs/programs.md`'s syscall table. Found 2026-12-24: every unchecked
  item above was still an explicitly out-of-scope code/build.py/QEMU-test
  change or one of the two standing monitoring follow-ups (re-read the
  whole file to confirm, matching every prior daily pass's finding), so
  this pass re-read `git log --oneline -30 -- kmain.mx net/ programs/
  ui/` for source commits a docs pass might not have caught up with yet
  and found three real ones since the last time this bullet was touched
  (`ffaca90` "syscalls for argv, exit status, files, processes and kill",
  `91b1b30` "add ls, cat, echo, ps and kill as separate executables",
  `8a8b1b4` "document the syscall ABI and add the Mort userland library")
  — `docs/programs.md` was already updated in that same commit, but
  README's older, separate Roadmap bullet was never revisited against it.
  Confirmed by direct read that only the third part, spawn, is still
  missing: grepped `spawn` across `kmain.mx`/`net/*.mx`/`programs/**/*.mx`
  (zero hits), then traced why — `exec_file` has exactly two call sites,
  both in the shell's own command dispatch (`kmain.mx:2825`, `kmain.mx:3173`),
  never from `on_syscall`, and the process table is built so that only one
  record is ever `running`: `g_proc_cur` (`kmain.mx:47`) is the slot of the
  one running program (0 means none), and `proc_start` (`kmain.mx:2265`-
  `2297`) always assigns the slot it just marked running into `g_proc_cur`
  at its last line. So a running program has no way to launch a second one.
  Done 2026-12-24: rewrote the bullet to state plainly what shipped (with
  the real syscall numbers and a link to `docs/programs.md`'s already-
  accurate syscall table) and to keep only the genuine remaining gap,
  spawn, cited to the exact functions and lines that make it still
  impossible. Doc-only change (`README.md`), no kernel/build.py logic
  touched — every function named was read, not edited. Verified every new
  `kmain.mx:` citation by reading the exact lines against current source
  (not range-checked only) and re-ran the repo-wide citation-range check
  across `README.md` + all of `docs/*.md` + `ROADMAP.md`/`ARCHITECTURE.md`/
  `BLOCKERS.md`/`CHANGELOG.md`/`DECISIONS.md`: 741 `file.mx:line`/
  `file.s:line`/`file.py:line` citations, 0 out of range. A second check
  resolved all 93 relative markdown links: 0 newly broken, reproducing the
  same already-known double-hyphen em-dash anchor (`docs/testing.md`'s
  `test_exec.py` heading) noted in past entries and no other breakage.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.

## Doc quality (found 2026-12-25, done same day)
- [x] `docs/programs.md`'s `ed` section already documented *that* `w`'s
  first chunk uses `FW_REPLACE` and the rest `FW_APPEND`, but not what
  happens if the save fails partway through — and the answer is a real
  data-loss path, not just an unflagged corner case. Found 2026-12-25:
  every unchecked item above was still an explicitly out-of-scope code/
  build.py/QEMU-test change or the one standing monitoring follow-up
  (re-read the whole file to confirm, matching every prior daily pass's
  finding), so this pass ran the usual `fn`-name-vs-every-doc sweep across
  `kmain.mx`+`net/*.mx`+`ui/borehole.mx`+`programs/**/*.mx` (463 functions
  checked) and, among the usual small-accessor/internal-helper false
  positives (most of `ui/borehole.mx`'s undocumented names are Objects-app
  drawing internals already covered at the conceptual level by
  `docs/borehole-concept.md`, not per-function), found one worth reading
  in full: `fs_append_bytes` (`kmain.mx:2059`-`2096`), a second, separate
  append primitive from `fs_append_line` (the shell `write` command's own
  function, already documented in `docs/fs-design.md`) — grepped its one
  caller, `sys_fwrite` (`kmain.mx:2508`-`2543`), the `write file` syscall
  behind `ed`'s `w`. Traced `FW_REPLACE`'s exact sequence: `sys_fwrite`
  sets the entry's size to 0 and calls `fs_sync()` (`kmain.mx:2532`-
  `2539`) to commit that truncation to disk *before* any new byte is
  written, with an "undo" (`kmain.mx:2536`) that only fires if that very
  sync fails — once it succeeds, the truncation is already on disk. The
  new content is then written by `fs_append_bytes`, which has its own,
  separate `fs_sync()` and "undo" (`kmain.mx:2092`-`2095`), but that undo
  only restores the size field to what it was when `fs_append_bytes`
  started, which for a replace is already 0. So a disk failure on any
  sector write (`kmain.mx:2069`/`2086`) or that second sync returns `EIO`
  to `ed`'s `save()` (`programs/ed.mx:111`-`114`, `:129`-`132`), which
  prints the error and stops — but the file is already empty on disk, not
  restored to what `w` was asked to save over. Confirmed `ed` really does
  reach this: `save()` (`programs/ed.mx:100`-`137`) sets `flags = FW_REPLACE`
  (`programs/ed.mx:103`) for its first `fs_write` call and switches to
  `FW_APPEND` only after that call returns (`programs/ed.mx:116`), so the
  first chunk of every `w` is a replace, every time, including on files
  that already have content. Also checked the `FW_APPEND` chunks: since
  `FW_APPEND` never zeroes the size first, a disk failure there only loses
  the lines written in that chunk, not the file's prior contents — the
  data-loss risk is specific to the first, `FW_REPLACE`, chunk. Done
  2026-12-25: added a paragraph to `docs/programs.md` right after the
  existing `w`-chunking paragraph it extends, with all citations above,
  and linked it to a new follow-up below for a human to decide whether `w`
  should hold the truncation until the replacement content is confirmed
  written (e.g. only truncate after the first chunk's data write succeeds,
  or buffer-then-swap) — a `kmain.mx` behavior change, out of scope for
  the docs-only agent, and one that needs a QEMU boot test (ideally with
  `test_fs.py`'s existing blkdebug fault injection, `docs/testing.md:47`,
  aimed at `ed`'s save path specifically) to verify any fix doesn't change
  `w`'s behavior on a successful save. Doc-only change
  (`docs/programs.md`), no kernel/build.py logic touched — `sys_fwrite`,
  `fs_append_bytes`, and `ed.mx`'s `save()` were read, not edited.
  Verified every new citation by reading the exact lines against current
  source (not range-checked only — caught `kmain.mx:2092`-`2095` needing a
  direct line-by-line read since the enclosing `fs_sync()` block's first
  line and the file's own re-synced size-assignment line look alike) and
  ran the repo-wide citation-range check across `README.md` + all of
  `docs/*.md` + `ROADMAP.md`/`ARCHITECTURE.md`/`BLOCKERS.md`/
  `CHANGELOG.md`/`DECISIONS.md`: 17 files, 0 out of range. A second check
  resolved all 89 relative markdown links across `README.md` + all of
  `docs/*.md`: 0 broken, including the new `../BACKLOG.md` link this pass
  added.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] `sys_fwrite`'s `FW_REPLACE` path (`kmain.mx:2508`-`2543`) truncates
  a file to 0 bytes and commits that to disk via its own `fs_sync()`
  (`kmain.mx:2532`-`2539`) before writing any replacement content via
  `fs_append_bytes` (`kmain.mx:2059`-`2096`) — so a disk I/O failure during
  the write half (reachable from `ed`'s `w`, `programs/ed.mx:100`-`137`)
  leaves the file permanently empty instead of restoring its prior
  contents, because `fs_append_bytes`'s own "undo" only restores the size
  field to what it already was (0) when it started, not to the file's
  pre-save size. A human could make the truncation conditional on the new
  content landing first — e.g. write the replacement bytes to the file's
  existing extent first and only zero any leftover tail, or hold the old
  size in a spare field until the write succeeds — but it's a `kmain.mx`
  behavior change needing a QEMU boot test (ideally exercising
  `test_fs.py`'s existing blkdebug fault injection, `docs/testing.md:47`,
  against `ed`'s save path specifically) to confirm a fix doesn't change
  `w`'s behavior on a successful save. Found and documented (the risk, not
  a fix) 2026-12-25 in `docs/programs.md`'s `ed` section.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.

## Doc quality (found 2026-12-26, done same day)
- [x] `docs/shell.md`'s "Line editing" section opens by calling `key_event`
  "the input handler behind both the keyboard IRQ and the serial console"
  and then describes Up/Down command-history recall right after — easy to
  read as meaning history recall works the same way from either input
  path. It doesn't. Found 2026-12-26: this session's prior turn had
  already recovered and pushed a leftover unpushed commit from 2026-12-25
  (the `ed`/`FW_REPLACE` data-loss doc), so this pass started fresh — the
  usual re-read of every unchecked `BACKLOG.md` item confirmed each is
  still either an explicitly out-of-scope code/build.py/QEMU-test change
  or the one standing `test_gfx.py` monitoring follow-up, so this pass ran
  the usual `fn`-name-vs-every-doc sweep across `kmain.mx`+`net/*.mx`+
  `ui/borehole.mx`+`programs/**/*.mx` (430 functions checked). Past the
  usual `ui_*` Borehole-drawing-internal and small-accessor false
  positives, `serial_decode`/`serial_read_key`/`serial_pump`/`serial_pop`
  stood out as real COM1-input functions mentioned only once in passing
  in `docs/architecture.md` (the lock/sleep/terminate input-refusal
  paragraph) despite being the whole byte-to-key path for the serial
  console. Read `serial_decode` in full (`kmain.mx:628`-`663`) against
  `key_event`'s Up/Down dispatch (`kmain.mx:3692`-`3709`) and found a real
  gap, not a drift: `key_event` only calls `history_up`/`history_down`
  after seeing the raw byte `224` (`0xE0`, the PS/2 extended-scancode
  prefix) set `g_ext`, but `serial_decode`'s own bounded return set — `0`,
  `14`, `28`, or `2`-`57`/`258`-`313` (verified by reading every `return`
  statement in the function, `kmain.mx:629`-`662`) — can never produce
  `224`. Traced why: a real terminal's arrow keys arrive over COM1 as an
  ANSI escape sequence (`ESC [ A`/`ESC [ B`), and `serial_decode`'s own
  escape-sequence state machine (`g_ser_esc`, `kmain.mx:629`-`642`)
  recognizes and fully discards that three-byte sequence — `ESC` itself
  returns `0` after arming `g_ser_esc = 1` (`kmain.mx:643`-`646`), `[`
  returns `0` after advancing to `g_ser_esc = 2` (`kmain.mx:631`), and the
  final letter resets the state and also returns `0`
  (`kmain.mx:637`-`639`) — so none of the three bytes ever reaches
  `key_event`, `g_ext` is never set over COM1, and `history_up`/
  `history_down` are consequently unreachable from any serial connection,
  regardless of the terminal emulation on the other end. Confirmed this
  isn't a known/flagged behavior anywhere else: grepped all of
  `docs/*.md` + `README.md` for `serial_decode`/`g_ser_esc`/`history_up`/
  `history_down` together and found no existing statement of the
  asymmetry. Done 2026-12-26: added a grounded paragraph to
  `docs/shell.md`'s "Line editing" section, right after the existing
  history-recall paragraph it extends, with every citation above.
  Doc-only change (`docs/shell.md`), no kernel/build.py logic touched —
  `serial_decode`, `key_event`, and `serial_read_key` were read, not
  edited. Verified every new citation by reading the exact cited line(s)
  against current source, and ran the repo-wide citation-range check
  (script-based: resolves every `` `file:line` `` citation in `README.md`
  + all of `docs/*.md` against the cited file's real line count) — 0 out
  of range — plus the link-resolution check across the same files — 0
  broken.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The Up/Down-history-over-serial gap documented 2026-12-26 is a
  genuine, if minor, missing feature, not just a doc gap: a human could
  make `serial_decode` recognize the two arrow-key CSI final bytes (`A`
  = `65`, `B` = `66`) in its `g_ser_esc == 2` branch (`kmain.mx:636`-`642`)
  and return a sentinel the caller maps to the same `g_ext`+`72`/`80`
  sequence `key_event` already expects from PS/2, rather than always
  discarding them. Out of scope for the docs-only agent (a `kmain.mx`
  behavior change) and needs a QEMU boot with a real `-serial stdio`
  session to confirm Up/Down then recalls history over serial without
  breaking plain character input or the existing CRLF handling. Found and
  documented (the gap, not a fix) 2026-12-26 in `docs/shell.md`'s Line
  editing section.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.

## Doc quality (found 2026-12-27, done same day)
- [x] `docs/programs.md`'s `ps` section (added 2026-09-?? era, most
  recently touched 2026-10-?? for the STATUS-column note) documented every
  column `ps` prints except NAME, and silently let a reader assume NAME is
  just the path passed to `exec`. It isn't. Found 2026-12-27: re-read every
  still-unchecked `BACKLOG.md` item first — each is still either an
  explicitly out-of-scope `kmain.mx`/`build.py` behavior change needing a
  QEMU boot test, or the one standing `test_gfx.py` monitoring follow-up —
  so this pass ran the usual sweep, this time narrowed to functions in
  `kmain.mx` that feed data a userland program (`programs/*.mx`) prints
  verbatim, cross-checked against `docs/programs.md`. `ps.mx:39`
  (`putln(proc_name(r))`) prints the process record's name field raw, and
  that field is populated once, at process-start time, by `proc_start`
  (`kmain.mx:2265`-`2297`) — not copied from the `exec`ed path unmodified.
  Read `proc_start` in full: it skips past the last `/` in the path
  (`find_last_slash`, `kmain.mx:2300`-`2309`), copies at most 23 bytes, and
  breaks out of the copy loop the instant the remaining tail from the
  current position is exactly `.bin` (`streq`, `kmain.mx:2284`, which only
  returns true on a full match including both strings' NUL terminators, so
  this can only fire once, at the real suffix, never on an earlier `.bin`
  substring). Verified with the actual shipped names: `/bin/ask.bin` ->
  leaf `ask.bin` -> NAME `ask`; a hypothetical name with no `.bin` suffix
  keeps it, directory stripped only. Also checked the one record never
  built via `proc_start`: slot 0, pid 1, set directly by `proc_init`
  (`kmain.mx:2257`-`2262`) to the literal string `"kernel"`, confirmed by
  reading `proc_init` and confirming `proc_start`'s only call site
  (`kmain.mx:2683`, inside `exec_file`) never touches slot 0. Grepped
  `docs/*.md` + `README.md` for `proc_start`/`find_last_slash` first and
  found no existing statement of this. Added a grounded paragraph to
  `docs/programs.md` right after the existing `ps` paragraph (before the
  `ed` section), with every citation above. Doc-only change
  (`docs/programs.md`); no `kmain.mx`/`programs/*.mx`/`build.py` logic
  touched — `proc_start`, `find_last_slash`, `streq`, `proc_init`, and
  `ps.mx` were read, not edited. Verified every new citation by reading
  the exact cited line(s) against current source, then ran a script-based
  citation-range check (resolves every `` `file:line` `` citation in
  `README.md` + all of `docs/*.md` against the cited file's real line
  count): 709 citations, 0 out of range. Also ran a link-resolution check
  (92 relative markdown links across the same files): 0 broken.
- [ ] Also confirmed while grounding this: `main` (the local branch) was
  found 2 commits behind `origin/main` at the start of this run — the
  2026-12-25 and 2026-12-26 daily commits existed locally (this session's
  detached HEAD was ahead of them) but had never reached GitHub. Fast-
  forwarded `main` to the local tip and pushed both before starting
  today's doc work; `origin/main` now matches. No code/doc content was
  lost, but worth a human checking why a prior run's `git push origin
  main` didn't land — e.g. the daily session ended, or lost its worker,
  before the push step ran. Not a documentation item; flagged here only
  so it isn't missed if it happens again.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The Up/Down-history-over-serial gap documented 2026-12-26 is still
  open (see the 2026-12-26 entry above for the full finding) — unchanged
  this pass, carried forward unchanged.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.

## Doc quality (found 2026-12-28, done same day)
- [x] Neither `docs/shell.md` nor `docs/architecture.md` explained how the
  kernel tells a genuinely empty file apart from a failed disk read when
  both make `fs_read_file` return the same value. Found 2026-12-28: every
  still-unchecked item was confirmed once more to be an explicitly
  out-of-scope `kmain.mx`/`build.py`/QEMU-test change or one of the two
  standing monitoring follow-ups (re-read the whole file first, as every
  recent pass does), so this pass ran the usual `fn`-name-vs-every-doc
  sweep (`kmain.mx` + `net/*.mx` + `ui/borehole.mx` + `programs/**/*.mx`
  against `README.md`/`ARCHITECTURE.md`/`ROADMAP.md`/`BLOCKERS.md`/
  `DECISIONS.md`/`CHANGELOG.md`/`CONTRIBUTING.md`/`docs/*.md`, 474
  functions checked, 161 never named in any doc). Most were the usual
  `ui_*`-drawing-internal and small-accessor false positives already seen
  in prior passes, but `fs_read_failed` stood out: a function named almost
  identically to the already-documented `g_fs_read_failed` boot-time global
  (`docs/shell.md`'s existing `fs_guard` paragraph), yet a different,
  per-call check. Read it and its three call sites in full. `fs_read_file`
  (`kmain.mx:1950`-`1966`) returns the file's byte size, but returns `0`
  both for a file whose recorded `size_bytes` is genuinely `0`
  (`kmain.mx:1953`-`1955`) and for an `ata_read` failure partway through a
  non-empty file's sectors (`kmain.mx:1960`-`1962`) — the two cases are
  indistinguishable from the return value alone. `fs_read_failed(i, got)`
  (`kmain.mx:1796`-`1798`) resolves this by re-reading the entry's own
  `size_bytes` field (offset 28 via `fs_entry_addr`, `kmain.mx:1513`): only
  `got == 0` *with* a nonzero stored size counts as a failure. `cat`'s
  builtin (`kmain.mx:3083`-`3087`) and `run` (`kmain.mx:1140`-`1144`) both
  call it right after their own `fs_read_file(i)`, both report `i/o error:
  disk read failed` on a true positive. Then checked whether the Borehole
  core-sample view, which reads a file the same way (`ui_open_core`,
  `ui/borehole.mx:1306`-`1316`), shares `fs_read_failed` or needs the same
  fix independently — it needs it independently: `ui_open_core` has its own
  inline copy of the identical check (`want != 0 && g_core_size == 0`,
  `ui/borehole.mx:1310`-`1312`, `want` being the pre-read `size_bytes`),
  never calling into `kmain.mx` at all, since the Borehole UI and the shell
  builtins compile into the same translation unit but don't share helpers
  across that boundary. `docs/architecture.md`'s Objects section already
  stated the *symptom* ("reports a failed read on the slab rather than
  showing an empty one") without the mechanism; `docs/shell.md`'s `fs_guard`
  paragraph documented the boot-time `g_fs_read_failed` global but not this
  separate per-call function. Done 2026-12-28: added a new paragraph to
  `docs/shell.md` right after the existing `fs_guard` one, explicitly
  flagging the near-identical name as a different check, with the citations
  above, cross-linked to `docs/architecture.md`; extended the
  `docs/architecture.md` Objects-section sentence with `ui_open_core`'s own
  mechanism and citations, cross-linked back to `docs/shell.md`. Doc-only
  change (`docs/shell.md`, `docs/architecture.md`); no kernel/UI logic
  touched — `fs_read_file`, `fs_read_failed`, `fs_entry_addr`, the `cat`/
  `run` call sites, and `ui_open_core` were read, not edited. Verified every
  new citation by reading the exact cited line(s) against current source
  (shown above), then ran a script-based citation-range check (resolves
  every `` `file:line` `` citation in `README.md` + all of `docs/*.md`
  against the cited file's real line count): 646 citations, 0 out of range.
  Also ran a link-resolution check across the same files: 0 broken.

## Doc quality (found 2026-12-29, done same day)
- [x] `docs/programs.md`'s syscall ABI section described the 40-byte `stat`/
  `readdir` record format but never mentioned that `stat("/")` (or `stat(".")`
  while the cwd is root) returns a record that was never read from the file
  table at all — the root directory isn't a table entry. Found 2026-12-29:
  re-read `BACKLOG.md` in full first (every unchecked item is still an
  explicitly out-of-scope `kmain.mx`/`build.py`/QEMU-test change, or one of
  the two standing monitoring follow-ups above, unchanged), then ran the
  usual `fn`-name-vs-every-doc sweep (484 functions across `kmain.mx` +
  `net/*.mx` + `ui/borehole.mx` + `programs/**/*.mx`, 157 never named in any
  doc). Most were `ui_*` drawing internals, small net/*.mx bit-field
  accessors, and other already-covered-by-conceptual-citation false
  positives (same pattern noted in earlier passes), but `ent_fill`
  (`kmain.mx:2446`-`2465`) stood out: its own header comment flags a
  `i == 255` special case for "the root directory", and reading it plus its
  only two call sites (`sys_stat` `kmain.mx:2467`-`2475`, `sys_readdir`
  `kmain.mx:2477`-`2494`) and `fs_resolve` (`kmain.mx:1624`-`1678`, which
  returns sentinel `255` for `/` or for `.` at a root cwd) confirmed a real,
  previously-undocumented behavior: `stat` on the root synthesizes its
  40-byte record (`name = "/"`, type directory, size 0, mode `0x1ED`/0755,
  uid 0) instead of reading `fs_type`/`fs_mode`/`fs_uid`, which would read
  past the table's 64 real entries for index 255. Cross-checked the
  hardcoded `0x1ED`/uid-0 constants against `dir_mode`/`dir_owner`
  (`kmain.mx:3618`-`3625`, already documented in `docs/accounts.md`'s
  permission-bits section) — identical values, same root-is-implicit
  convention. Also confirmed `readdir`'s own loop only ever calls `ent_fill`
  with a real `0`-`63` index (`kmain.mx:2487`), so the synthetic record is
  reachable through `stat` only. Done 2026-12-29: added a new "`stat("/")`
  returns a record with no table entry behind it" subsection to
  `docs/programs.md` right after the existing 40-byte record-format
  paragraph, with every citation above, cross-linked to
  `docs/accounts.md#what-the-permission-bits-actually-do`. Doc-only change
  (`docs/programs.md`); no kernel logic touched — `ent_fill`, `sys_stat`,
  `sys_readdir`, `fs_resolve`, and `dir_mode`/`dir_owner` were read, not
  edited. Verified every new citation by reading the exact cited line(s)
  against current source (shown above), then ran a script-based
  citation-range check (resolves every `` `file:line` `` citation in
  `README.md` + all of `docs/*.md` against the cited file's real line
  count): 653 citations, 0 out of range. Also ran a link-resolution check
  (91 relative markdown links across the same files, the new anchor link
  included): 0 broken.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The Up/Down-history-over-serial gap documented 2026-12-26 is still
  open — unchanged this pass, carried forward unchanged.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.

## Doc quality (found 2026-12-30, done same day)
- [x] `docs/architecture.md`'s interrupt-vector section claimed
  `default_isr` (the catch-all handler for vectors 32-255, `idt.s:157`-
  `162`) "can never run" in "normal operation", reasoning only from
  `remap_pic`'s initial PIC mask (`0xFC` master/`0xFF` slave, `idt.s:131`,
  `:133`, which unmasks only IRQ0/IRQ1) — found 2026-12-30: re-read
  `BACKLOG.md` in full first (every unchecked item still either an
  explicitly out-of-scope `kmain.mx`/`build.py`/QEMU-test/repo-structure
  change, a recurring monitoring placeholder, or a historical record of an
  already-resolved follow-up elsewhere in the file), then ran the usual
  `fn`-name-vs-every-doc sweep (474 functions across `kmain.mx` +
  `net/*.mx` + `ui/borehole.mx` + `programs/**/*.mx`, 155 never named in
  any doc — same `ui_*`/net-accessor false-positive pattern as prior
  passes). While checking one candidate (`serial_pump`/`serial_lsr`,
  already conceptually covered, so not the day's item) against
  `docs/architecture.md`'s nearby interrupt-vector section for a
  cross-reference, the "can never run" claim didn't square with
  `kmain.mx`'s own COM1 header comment two screens above it ("IRQ4 goes to
  `default_isr`, which only needs to wake the idle loop's `hlt`",
  `kmain.mx:464`-`465`): that only makes sense if IRQ4 *can* reach
  `default_isr`. Traced it: `serial_init()` (`kmain.mx:478`-`501`)
  programs COM1, and only once its loopback self-test passes
  (`kmain.mx:487`-`496`) does it widen the master PIC mask with a direct
  port write, `outb(0x21, inb(0x21) & 0xEF)` (`kmain.mx:499`), unmasking
  IRQ4 — the exact line `remap_pic`'s mask doesn't account for, since that
  write happens later, from a different function. Checked which boot paths
  guarantee this: `build.py`'s `boot`/`boot-check` and `test_serial.py` all
  pass `-serial ...` to QEMU unconditionally (`build.py:489`, `:500`,
  `test_serial.py:94`), so COM1 is present and (barring an actual hardware
  fault the loopback test exists to catch) `g_serial_ok` goes true on
  those paths; `run`/`run-iso`/`window` pass no `-serial` flag at all
  (`build.py:430`, `:458`), so whether COM1's self-test passes there
  depends on QEMU's unconfigured default — not verified here, no QEMU
  available to boot either path. Done 2026-12-30: rewrote the paragraph in
  `docs/architecture.md` right after the `default_isr`/`load_idt` sentences
  to state the IRQ4 unmask and its precondition, split the "can never run"
  claim into what's actually guaranteed (the `-serial`-passing paths) vs.
  not (the three that don't), and named `default_isr` as COM1's real
  receive signal on the guaranteed paths — the idle loop's `sti; hlt`
  wakes on it, then goes drain the UART via `serial_pump()`/
  `serial_service()` outside interrupt context, since `default_isr`'s own
  body never touches the UART. Doc-only change (`docs/architecture.md`);
  no kernel/`idt.s`/`build.py` logic touched — `serial_init`, `remap_pic`,
  `default_isr`, `load_idt`, and the `boot`/`boot-check`/`run`/`run-iso`/
  `window` QEMU invocations were read, not edited. Verified every new
  citation by reading the exact cited line(s) against current source
  (shown above), then ran a script-based citation-range check (every
  `` `file:line` `` citation in `README.md` + all of `docs/*.md` +
  `ARCHITECTURE.md`/`ROADMAP.md`/`DECISIONS.md`/`BLOCKERS.md`/
  `CHANGELOG.md`): 698 citations, 0 out of range. Also ran a
  link-resolution check (96 relative markdown links across the same
  files): 0 broken.

### Follow-ups found but not actioned (new, for a future pass)
- [x] `docs/shell.md`'s `serial` command row (the paragraph ending
  `` `kmain.mx:3426` ``) describes the `overrun` counter as "bytes the
  receive ISR dropped because its ring was full" and `ring-lost` as bytes
  `serial_service` "found it had already lost once it got around to
  draining the ring" — both swapped and one invented. There is no receive
  ISR: COM1 is fully polled (see the finding above; `kmain.mx:458`-`474`'s
  own header comment says so) — `g_ser_overrun` (`kmain.mx:58`) only counts
  the UART hardware's own overrun flag, read via `serial_lsr`
  (`kmain.mx:505`-`511`, increment at `:508`), which is independent of
  how/whether software ever drains the FIFO; `g_ser_lost` (`kmain.mx:59`)
  is the one that actually means "the software ring was already full",
  incremented in `serial_pump` (`kmain.mx:514`-`533`, increment at `:526`)
  when a byte *was* successfully read from the UART but had nowhere to go.
  The two global variables' own declaration comments already state this
  correctly (`kmain.mx:58`-`59`) — the `serial` row's prose just doesn't
  match them. Found 2026-12-30 while grounding the `default_isr` finding
  above; not actioned this pass to keep this commit to one finding. A
  same-day fix for a future pass: reword the `overrun`/`ring-lost`
  descriptions to match `kmain.mx:58`-`59`'s own wording and drop "receive
  ISR" entirely.

  Done 2026-12-31: fixed as described above. Reworded the `serial` row in
  `docs/shell.md` — `overrun` is now described as the UART hardware's own
  overrun flag (LSR bit 1), read via `serial_lsr` (`kmain.mx:505`-`511`,
  increment at `:508`), independent of software since COM1 has no receive
  ISR and is fully polled; `ring-lost` is now described as bytes
  `serial_pump` did read from the UART but had nowhere to put because the
  software ring was already full (`kmain.mx:514`-`533`, increment at
  `:526`), matching `g_ser_overrun`/`g_ser_lost`'s own declaration comments
  (`kmain.mx:58`-`59`). Re-read `serial_status` (`kmain.mx:554`-`574`,
  which prints the row in this exact `overrun .. ring-lost .. tx-dropped`
  order) and `serial_service`/`serial_pending` (`kmain.mx:707`-`746`) to
  confirm `serial_pump`, not `serial_service`, is the function that
  actually increments `g_ser_lost`. Doc-only change (`docs/shell.md`); no
  kernel logic touched — `serial_lsr`, `serial_pump`, `serial_status`,
  `serial_service`, and the two counters' declarations were read, not
  edited. Verified every new citation against current source (shown
  above), then ran a script-based citation-range check (every
  `` `file:line` `` citation into this repo's own files, across
  `README.md` + all of `docs/*.md` + `ARCHITECTURE.md`/`ROADMAP.md`/
  `DECISIONS.md`/`BLOCKERS.md`/`CHANGELOG.md`): 786 citations, 0 out of
  range (one citation into the separately-pinned Mort compiler repo,
  `ROADMAP.md`'s `mort/parser.py:449`-`455`, is intentionally not a path in
  this repo and was excluded). Also ran a link-resolution check (99
  relative markdown links across the same files): 0 broken.

## Doc quality (found 2027-01-01, done same day)
- [x] The `serial` row fix directly above this entry was itself done and
  pushed on 2026-12-31 (commit `5bd1318`, `docs/shell.md` reworded,
  `BACKLOG.md` updated with the "Done 2026-12-31" paragraph) — but that
  commit left the entry's own checkbox as `- [ ]` instead of flipping it to
  `- [x]`, so the backlog kept listing completed work as still open. Found
  2027-01-01 by re-reading `BACKLOG.md` in full (the usual first step of
  every daily pass) and writing a small script to flag any `- [ ]` bullet
  whose own text contains a `Done YYYY-MM-DD` note — this is the only one
  in the file; every other unchecked item is either an explicitly
  out-of-scope `kmain.mx`/`build.py`/QEMU-test change or one of the two
  recurring monitoring placeholders (the serial-history gap, the
  `test_gfx.py` flake), confirmed by reading every remaining `- [ ]` bullet
  in the file. Before just flipping the checkbox, re-verified the fix
  itself is still accurate against current source rather than trusting the
  commit message: `g_ser_overrun`'s and `g_ser_lost`'s declaration comments
  (`kmain.mx:58`-`59`) still read "UART reported losing bytes (LSR
  overrun)" and "input dropped because the ring was full" respectively,
  matching what `docs/shell.md`'s `serial` row now says. Also independently
  re-ran both of this backlog's standard checks from scratch (not reusing
  the commit's own numbers): a citation-range script resolving every
  `` `file:line` `` citation in `README.md` + all of `docs/*.md` +
  `ARCHITECTURE.md`/`ROADMAP.md`/`DECISIONS.md`/`BLOCKERS.md`/
  `CHANGELOG.md` against each cited file's real line count (786
  citations, 0 out of range — the one `mort/parser.py` citation into the
  separately-pinned Mort compiler repo is not a path in this repo and is
  expected to miss), and a from-scratch GitHub-heading-slug link-resolution
  script across `README.md` + `docs/*.md` (79 relative links, 0 broken —
  one anchor the naive slug rule flags, `testing.md#test_execpy--running-compiled-programs`,
  is the same known double-hyphen-for-em-dash false positive the
  2026-12-11 pass already diagnosed and is not a real break). Fixed: just
  the one checkbox (`- [ ]` -> `- [x]`) on the entry above. No doc or
  source file changed this pass — the documentation itself was already
  correct.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The Up/Down-history-over-serial gap documented 2026-12-26 is still
  open — unchanged this pass, carried forward unchanged.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.

## Doc quality (found 2027-01-02, done same day)
- [x] `docs/testing.md`'s `test_exec.py` section documented only the first
  of that script's two boot sessions. Found 2027-01-02: re-read `BACKLOG.md`
  in full first (every unchecked item still either an explicitly
  out-of-scope `kmain.mx`/`build.py`/QEMU-test change or one of the two
  standing monitoring follow-ups above, confirmed once more), then ran the
  usual `fn`-name-vs-every-doc sweep (474 functions across `kmain.mx` +
  `net/*.mx` + `ui/borehole.mx` + `programs/**/*.mx`) — mostly the same
  `ui_*`/net-accessor false positives every prior pass has already logged,
  so this pass tried a different angle: reading the test scripts themselves
  (not just source) against `docs/testing.md`, since every script had only
  ever been audited for *drifted* citations, never re-read end to end for
  *missing* coverage. `test_exec.py` (338 lines) turned up a large one:
  `main()` (`test_exec.py:43`-`92`) runs its already-documented
  monitor-driven `exec /bin/hello.bin`/`count.bin`/`ask.bin`/`nope.bin`
  checks, then calls `userland()` (`test_exec.py:90`) — a second, separate
  242-line boot session (`test_exec.py:137`-`324`) on a fresh QEMU instance
  booted with `-serial stdio -monitor none` via `test_serial.boot_serial`
  (`test_exec.py:154`), driven with `test_serial.py`'s lock-step
  `run`/`send`/`wait_until` helpers (imported at `test_exec.py:138`)
  instead of the `test.py` monitor API session 1 uses. `docs/testing.md`
  never named `userland()`, never said this second session exists, and —
  most surprising given how much of this backlog has been written from
  `docs/testing.md` outward — the existing doc's own `sysbounds.mx`
  paragraph (added 2026-08-12, re-cited several times since) was
  unknowingly describing code that lives *inside* `userland()`
  (`test_exec.py:264`-`272`) the whole time, without ever saying so. Read
  `userland()` in full: it types real shipped programs bare at the prompt
  (`echo`, `cat`, `ls`, `ps`, `kill`, a `write`-authored script, `ed`) and
  checks `$?` after nearly every one via `exit_status()`
  (`test_exec.py:130`-`134`, `echo $?`) — exit-code coverage session 1 has
  none of — plus a kill-targets-its-own-next-pid edge case
  (`test_exec.py:237`-`248`) and a labeled regression check for a once-real
  "FILEBUF clobber" script-survives-a-program bug (`test_exec.py:250`-`258`)
  that no doc had ever mentioned. Also found and fixed a related but
  smaller inaccuracy in `docs/testing.md`'s own opening paragraph while
  grounding this: it grouped `test_exec.py` wholesale under the
  QEMU-human-monitor scripts, when (like `test_gfx.py`, already split into
  a keyboard half and a screendump half next to it) it actually has both a
  monitor half and a serial half. Done 2027-01-02: rewrote the
  `### \`test_exec.py\`` section in `docs/testing.md` into two labeled
  sessions, added a per-program bullet list for `userland()`'s
  `echo`/`cat`/`ls`/`ps`/`kill`/script/path-limit/`ed`/final-robustness
  checks with citations, re-sited the existing `sysbounds.mx` paragraph
  under session 2 with a sentence placing it in context (its own citations
  were already correct, so left them as they were), and fixed the opening
  paragraph's monitor-vs-serial grouping. Doc-only change (`docs/testing.md`);
  no test script or kernel logic touched — `test_exec.py` and the
  `test_serial.py` helpers it calls (`boot_serial`, `boot_to_prompt`, `run`,
  `send`, `wait_until`) were read, not edited. Verified every new citation
  by reading the exact cited line(s) against current source (shown above),
  then ran a script-based citation-range check (every `` `file:line` ``
  citation in `README.md` + all of `docs/*.md` + `ARCHITECTURE.md`/
  `ROADMAP.md`/`DECISIONS.md`/`BLOCKERS.md`/`CHANGELOG.md` against the
  cited file's real line count): 717 citations, 0 out of range. Also ran a
  link-resolution check (92 relative markdown links across `README.md` +
  `docs/*.md`): 0 broken.

### Follow-ups found but not actioned (new, for a future pass)
- [ ] The Up/Down-history-over-serial gap documented 2026-12-26 is still
  open — unchanged this pass, carried forward unchanged.
- [ ] Run #41's `test_gfx.py` "deep" directory-navigation flake, tracked
  since 2026-12-08, still has not recurred in any run since — unchanged
  this pass, carried forward unchanged as the one open monitoring item.
- [ ] `docs/testing.md`'s other sections (`test_boot.py`, `test_fs.py`,
  `test_gfx.py`, `test_serial.py`, `test.py`) have only ever been audited
  for citation drift, the same gap this pass found and closed for
  `test_exec.py`. A future pass could re-read each script end to end
  against its doc section the same way, rather than assuming the existing
  citation-range/link checks would have caught a missing-coverage gap like
  this one (they can't — they only check citations that already exist).
  Found 2027-01-02 while writing the `test_exec.py` fix above.
