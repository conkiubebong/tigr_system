# Parsers

`system` parses text you supply. It runs no command and opens no file.

```tigr
from system import parse_linux_meminfo, parse_os_release, parse_cgroup_cpu_max, limit_parallelism, windows_name, SystemSnapshot, OsRelease


def main() -> None:
    m: SystemSnapshot = parse_linux_meminfo("MemTotal: 2048 kB\nMemAvailable: 512 kB\n")
    print(m.total_memory, m.available_memory)    # 2097152 524288
    r: OsRelease = parse_os_release("ID=debian\nPRETTY_NAME=\"Debian GNU/Linux\"\n")
    print(r.id, r.pretty_name)
    print(limit_parallelism(8, parse_cgroup_cpu_max("150000 100000")))    # 2
    print(windows_name(10, 0, 22631, True))    # Windows 11


main()
```

## Data classes

- `SystemSnapshot`: `total_memory`, `available_memory`, `free_memory`, `swap_total`, `swap_free`, `cpu_user_ticks`, `cpu_nice_ticks`, `cpu_system_ticks`, `cpu_idle_ticks`, `cpu_iowait_ticks`, `cpu_irq_ticks`, `cpu_softirq_ticks`, `cpu_steal_ticks`, `cpu_count`, `load1_milli`, `load5_milli`, `load15_milli`, `process_count`, `uptime_ms`, `idle_ms`, `boot_unix_seconds`, `error_line`. Zero means the source did not provide the value.
- `OsRelease`: `id`, `id_like`, `name`, `pretty_name`, `version`, `version_id`, `version_codename`, `build_id`, `variant_id`.
- `HostInfo`: what the adapters' `host_info()` returns; see [Host information](host-information.md).

## Linux text

| Function | Parses |
|---|---|
| `parse_linux_meminfo(source)` | `/proc/meminfo`. Without `MemAvailable` (kernels before 3.14) available memory is estimated as MemFree + Buffers + Cached + SReclaimable, at most the total |
| `parse_linux_loadavg(source)` | `/proc/loadavg` into thousandths, and the task count |
| `parse_linux_cpu_stat(source)` | the aggregate `cpu` line of `/proc/stat`, the number of `cpuN` lines and `btime` |
| `parse_linux_uptime(source)` | `/proc/uptime` into `uptime_ms` and `idle_ms` |
| `parse_linux_cpuinfo_count(source)` | number of `processor` entries of `/proc/cpuinfo` |
| `parse_os_release(source)` | os-release(5) |
| `parse_machine_id(source)` | 32 hex digits, lower-cased; `""` otherwise |

## CPU limits

| Function | Gives |
|---|---|
| `parse_cpu_list(text)` | number of CPUs in a list such as `0-3,8`; 0 if malformed |
| `parse_cgroup_cpu_max(text)` | whole CPUs from cgroup v2 `cpu.max`, rounded up; 0 for no limit |
| `parse_cgroup_v1_cpu(quota_text, period_text)` | the same for cgroup v1 |
| `limit_parallelism(affinity, cgroup_limit)` | affinity lowered to the limit, at least 1 |

## Names

`normalize_guid(source)` (lower case, no braces, `""` if not a GUID), `normalize_arch(name)` (`x86_64`, `x86`, `aarch64`, `arm`, otherwise the lower-cased input), `arch_from_windows(code)`, `windows_name(major, minor, build, workstation)` (build 22000 and later is Windows 11).

## Other sources

| Function | Parses |
|---|---|
| `parse_macos_vm_stat(source, page_size)` | free, inactive and speculative pages into `available_memory` |
| `parse_macos_sysctl(source)` | `hw.memsize` into `total_memory` |
| `parse_windows_key_values(source)` | `NAME=VALUE` output of `wmic ... /value` (legacy: `wmic` is removed from current Windows 11) |

macOS parsers are tested with fixture text only; there is no macOS adapter.

## Combining

`merge_snapshots(memory, load, cpu)` takes the memory and swap fields from the first, load and `process_count` from the second, and CPU ticks, CPU count and boot time from the third. It does not copy `uptime_ms`, `idle_ms` or `error_line`.
