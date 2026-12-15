# tigr_system

Host information for Tigr on Windows and Linux: host name, CPU count and times, memory and swap, uptime, load averages, OS version, machine id and architecture. Pure parsers plus two operating system adapters, with no child processes. Verified on Windows x64 and Linux x64.

## Install

```
daomai install tigr_system
```

## Quick start

```tigr
from system_windows import host_info, HostInfo


def main() -> None:
    h: HostInfo = host_info()
    print(h.hostname, h.os_name, h.os_version)
    print(h.cpu_count, h.total_memory, h.uptime_ms)


main()
```

On Linux import from `system_linux` and build with `daomai build app.tg --target=linux-x64 -o app`. Import one adapter per program. Memory is in bytes, uptime in milliseconds; zero or `""` means unavailable.

## Imports

| Import | Gives | Page |
|---|---|---|
| `system` | parsers and data classes, no I/O | [Parsers](system/docs/parsers.md) |
| `system_windows` | host information on Windows | [Host information](system/docs/host-information.md) |
| `system_linux` | host information on Linux | [Host information](system/docs/host-information.md) |

Full index: [system/docs/README.md](system/docs/README.md). Licence: MIT or Apache-2.0.
