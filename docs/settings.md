# The Machine stratum (formerly Settings)

The Settings app is gone, along with accent colours, wallpapers, clock-format
toggles, search and every other idea it carried. What it could actually *do*
moved to the **M** stratum of the Borehole interface
([`docs/borehole-concept.md`](borehole-concept.md)), in `ui/borehole.mx`. Only
the framebuffer path has it; `-kernel` VGA text mode has no interface at all.

Open it with `M` on the surface (scancode 50, `ui/borehole.mx:743`, dispatching
to `ui_open(0)` which sets `g_scene = SC_MACHINE`, `ui/borehole.mx:1845`-`1849`).
Esc (or Backspace) climbs back out to the surface
(`ui_machine_key`, `ui/borehole.mx:1541`-`1549`).

## Readings

`ui_compose_machine()` (`ui/borehole.mx:1441`-`1492`) reads kernel state when
the scene is composed:

| Row | Source |
|---|---|
| RAM | the multiboot memory map (`ui_ram_mib()`, `ui/borehole.mx:1367`-`1383`), or a message if the bootloader gave none |
| Heap used | `g_heap_brk - g_heap_base` (`kmain.mx:77`, `kmain.mx:75`) |
| Uptime | `g_ticks / 100` (`kmain.mx:16`), redrawn once a second by `ui_machine_uptime()` (`ui/borehole.mx:1494`-`1497`) |
| Disk, MortFS | `g_disk_ok` (`kmain.mx:23`), `g_fs_ok` (`kmain.mx:24`) |
| Display | fixed text: the interface only runs at 1024x768x32 — `ui_init()` calls `ui_fatal()`, which halts the CPU, otherwise (`ui/borehole.mx:1865`-`1868`, `ui_fatal()` at `ui/borehole.mx:87`-`96`) |
| Network | `g_our_ip` (`net/netcfg.mx:18`) when `g_net_up` (`net/netapp.mx:10`), else whether `g_rtl_ok` (`net/rtl8139.mx:20`) found an adapter |
| USB | `g_usb_devices` when `g_usb_ok` (`net/hci_usb.mx:3`, `net/hci_usb.mx:5`) |

## Actions

Up/Down picks a row, Enter runs it (`ui_machine_run()`, `ui/borehole.mx:1518`-`1531`),
and the scene is then recomposed so the readings update:

| Row | Calls |
|---|---|
| Connect with DHCP | `net_dhcp()` (`net/netapp.mx:46`) with `g_net_quiet` set |
| Disconnect adapter | `ethernet_disconnect()` (`net/hardware.mx:60`) |
| Rescan PCI devices | `hw_scan_pci()` (`net/hardware.mx:12`) |
| PC speaker on or off | toggles `g_speaker_enabled` (`net/hardware.mx:10`), `speaker_stop()` (`net/hardware.mx:47`) when turning off |
| Test PC speaker | `speaker_test()` (`net/hardware.mx:52`) (does nothing while the speaker is off) |
| Initialize AC97 | `ac97_init()` (`net/audio.mx:9`) then `hw_scan_pci()` |
| Raise audio volume | `ac97_set_volume((g_audio_volume + 25) % 125)` (`net/audio.mx:33`, `g_audio_volume` starts at `70`, `net/audio.mx:5`) — the first press after boot shows `95`, not a multiple of 25; see [`docs/hardware.md`](hardware.md#surfaced-in-the-machine-stratum-uiboreholemx) |
| Test AC97 tone | `ac97_test_tone()` (`net/audio.mx:56`) |

These run inside the keyboard interrupt, like every shell command, so the
interface freezes for as long as they take (see
[`docs/architecture.md`](architecture.md#a-shell-command-runs-inside-the-keyboard-isr-interrupts-off)).

## The clock

The time at the top right of every screen comes from `ui_clock_text()`
(`ui/borehole.mx:545`-`558`), always 24-hour `HH:MM:SS`.

### The RTC reads are unguarded against the chip's own update cycle

`ui_clock_text()` goes through `rtc_reg()` (`kmain.mx:3646`-`3648`), which does
`outb(0x70, reg)` then `inb(0x71)`. Nothing in the kernel reads CMOS register
`0x0A`, where an MC146818-compatible RTC exposes its Update-In-Progress flag.
The safe way to read such a chip is to poll that flag, or read twice and
compare, because it holds the time registers mid-update for a stretch roughly
once a second. This kernel does neither, so a read landing in that window can
come back torn. `fs_now()` (`kmain.mx:1532`-`1538`) shares the same unguarded
`rtc_reg()` calls to stamp file times; see
[`docs/fs-design.md`](fs-design.md)'s `mtime` note.
