# Host information

`system_windows` (Windows x64) and `system_linux` (Linux x86-64) read the host through the operating system. They share most function names, so usually only the import line changes. Never import both in one program.

```tigr
from system_linux import host_info, available_parallelism, memory, load_average, HostInfo, SystemSnapshot


def main() -> None:
    h: HostInfo = host_info()
    print(h.hostname, h.os_name, h.os_version, h.arch)
    print(h.cpu_count, available_parallelism())
    m: SystemSnapshot = memory()
    print(m.available_memory, "of", m.total_memory)
    print(load_average().load1_milli)    # thousandths


main()
```

Build with `daomai build app.tg --target=linux-x64 -o app`.

## `HostInfo`

`host_info()` returns: `hostname`, `os_name`, `os_version`, `kernel_version`, `arch`, `machine_id`, `cpu_count`, `available_parallelism`, `total_memory`, `available_memory`, `free_memory`, `swap_total`, `swap_free`, `uptime_ms`, `boot_unix_seconds`, `load1_milli`, `load5_milli`, `load15_milli`. Zero or `""` means unknown. The load fields are zero on Windows.

## Functions in both adapters

| Function | Linux | Windows |
|---|---|---|
| `hostname()` | gethostname(2) | physical DNS host name |
| `cpu_count()` | online logical CPUs | logical processors in all processor groups |
| `available_parallelism()` | affinity mask lowered to the cgroup CPU limit | processors in the process affinity mask of its group |
| `memory()` | `/proc/meminfo`, else sysinfo(2) | GlobalMemoryStatusEx; swap is commit limit minus physical memory (an estimate); free equals available |
| `load_average()` | `/proc/loadavg` | zeros (Windows has none) |
| `cpu_times()` | ticks from `/proc/stat` (normally 1/100 s) | GetSystemTimes in 10 ms ticks: user, system (kernel minus idle), idle |
| `uptime_ms()` | `/proc/uptime`, includes suspend | GetTickCount64 |
| `boot_unix_seconds()` | `btime` of `/proc/stat` | now minus uptime |
| `os_name()` | `PRETTY_NAME`, else `NAME`, else `Linux` | marketing name, such as `Windows 11` |
| `os_version()` | `VERSION_ID`, else kernel release | `major.minor.build` |
| `kernel_version()` | uname version (the build string) | same as `os_version()` |
| `arch()` | `x86_64`, `aarch64`, ... | the same set |
| `machine_id()` | `/etc/machine-id` or the D-Bus copy | `MachineGuid` as a lower-case GUID |

On Linux `HostInfo.kernel_version` holds the kernel release (`kernel_release()`), not `kernel_version()`.

## Linux only

`affinity_count()`, `kernel_name()`, `kernel_release()`, `os_release()` (returns `OsRelease`), `read_text(path, limit)` for small files such as `/proc/meminfo`.

## Windows only

`windows_version()` (returns `WindowsVersion`: `major`, `minor`, `build`, `workstation`), `os_product_name()` (the registry `ProductName`), `registry_string(subkey, name)` (a `REG_SZ` of `HKEY_LOCAL_MACHINE`), `unix_seconds()`.

```tigr
from system_windows import windows_version, os_product_name, registry_string, WindowsVersion


def main() -> None:
    v: WindowsVersion = windows_version()
    print(v.major, v.minor, v.build, v.workstation)
    print(os_product_name())
    print(registry_string("SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion", "CurrentBuild"))


main()
```

## Machine id

The id is stable per installation. Do not send it to third parties as it is; hash it with an application-specific key first (see machine-id(5)).

## Constants

The values the adapters pass to the operating system are visible too. Linux: `SC_NPROCESSORS_ONLN`, `SC_NPROCESSORS_CONF`, `UNAME_FIELD`. Windows: `HKEY_LOCAL_MACHINE`, `RRF_RT_REG_SZ`, `RRF_SUBKEY_WOW6464KEY`, `COMPUTER_NAME_PHYSICAL_DNS_HOSTNAME`, `ALL_PROCESSOR_GROUPS`, `FILETIME_UNIX_EPOCH_SECONDS`.
