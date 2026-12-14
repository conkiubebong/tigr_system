# Platforms, testing and troubleshooting

## Platforms

| Platform | Status |
|---|---|
| Windows x64 | verified (`system`, `system_windows`) |
| Linux x86-64 | verified (`system`, `system_linux`; Debian in WSL) |
| macOS | parsers only, with fixture text; no adapter |
| Android, aarch64 | not tested |

## Testing

```
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run_tests.ps1 [-Daomai path\to\daomai.exe] [-NoWsl] [-Distro Debian]
```

It runs 50 fixture checks (`tests/test_parsers.tg`) on Windows (`daomai run --strict`) and as a `linux-x64` build in WSL, a legacy parser probe, and adapter smoke tests on both, compared with values read at test time (.NET and CIM on Windows; `hostname`, `nproc`, `uname`, `/etc` and `/proc` on Linux): 28 comparisons. `-NoWsl` skips the Linux half.

## Troubleshooting

| Symptom | Cause |
|---|---|
| A Windows program does not load | It imports `system_linux`; use `system_windows` |
| A Linux program stops at start | It imports `system_windows`, or was not built with `--target=linux-x64` |
| A field is 0 or `""` | The source was unavailable or malformed |
