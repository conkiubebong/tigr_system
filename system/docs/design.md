# Design, compatibility and origin

## Design

- **Pure core, thin adapters.** Every decision about text (meminfo estimate, CPU lists, cgroup quota, os-release quoting, id validation) is in `system` and tested with fixtures on both targets. Adapters call the operating system and feed the parsers.
- **Two adapters, never imported together.** With compiler 0.2.4 a Windows executable that declares `libc.so.6` does not load, and a Linux ELF that declares a kernel32 function stops at start.
- **No child processes.** The Windows adapter calls kernel32, ntdll and advapi32 directly (`GetComputerNameExW`, `GlobalMemoryStatusEx`, `GetActiveProcessorCount`, `GetTickCount64`, `RtlGetVersion`, `RegGetValueW`). `RtlGetVersion` gives the real version; the registry `ProductName` of Windows 11 still says Windows 10, and `os_product_name()` returns it as it is.
- **`available_parallelism` like Rust.** Linux: `sched_getaffinity` lowered to the cgroup v2 `cpu.max` (every ancestor) or the cgroup v1 quota. `cpu_count()` counts all online logical CPUs, so on a machine with more than 64 processors the two differ on Windows.
- **Buffers on Linux** come from libc `calloc` and are passed as `int` addresses, because the Linux build of compiler 0.2.4 has no `mem.alloc` and crashes on `list[u8]` extern arguments.

## Compatibility

v0.2.0 has no breaking changes: every v0.1.2 name is kept. Fixes: `parse_linux_cpu_stat` no longer reads past the end of a short `cpu` line, and `parse_linux_meminfo` estimates `available_memory` when `MemAvailable` is missing (it was 0). `SystemSnapshot` gained fields (swap, free memory, more CPU ticks, uptime, boot time, CPU count).

## Origin

Implemented from proc(5), os-release(5), machine-id(5), the Linux cgroup v2 documentation and the Microsoft Win32 documentation. Names and behaviour were chosen after the Rust crates `sysinfo`, `hostname`, `machine-uid`, `num_cpus` / `std::thread::available_parallelism` and Go `gopsutil` and `machineid`; no code was copied from them.
