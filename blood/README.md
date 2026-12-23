# Blood port of the health checks

This folder is a Blood 0.0.19 package that ports `all_checks.py`. The original Python files are unchanged.

## Build and run

Blood 0.0.19, Clang 16+, and `lld` are required.

```sh
export PATH="$HOME/.blood/bin:$PATH"
cd blood
blood test
blood run
blood build checks.main -o ./checks --release
./checks
```

`blood test` runs 15 native tests. On this machine both `blood run` and the release binary print `Everything ok` and exit 0.

## What was ported

The Python file defines three checks and a `main` that prints the first failure:

| Check | Python | Blood |
|---|---|---|
| Pending reboot | intended path `/run/reboot-required` | `std.sys.Fs.exists("/run/reboot-required")` |
| Root disk full | `shutil.disk_usage`, fail if free &lt; 2 GiB or free &lt; 10% | same thresholds; free/total from `statvfs` |
| Network | `socket.gethostbyname("www.google.com")` | `std.sys.Dns.resolve("www.google.com")` |

Success prints `Everything ok` and exits 0. The first failing check prints its message (`Pending Reboot`, `Root partition full`, or `No working network`) and exits 1.

The Blood port implements the intended behaviour of the exercise. The Python file as committed never calls `main()`, so `python3 all_checks.py` prints nothing and exits 0.

## Original Python bugs

The original `all_checks.py` has these bugs. The Blood port implements the intended behaviour instead:

- The reboot path is `/run/reboot/-required`. The intended Ubuntu flag is `/run/reboot-required`.
- `check_disk_full` ends with `return false`. Python's boolean is `False`; `false` is a `NameError` when that branch runs.
- `check_root_full` references an undefined name `disk`. The intended call checks `"/"`.
- `main()` is defined but never called, so running the script does nothing.
- `everything_ok = false` is also lowercase, and it is unreachable because the loop already calls `sys.exit(1)`.

## Intended behaviour

- Pending reboot if `/run/reboot-required` exists.
- Root partition full if free space is under 2 GiB (`2**30` bytes, as in the Python arithmetic) or under 10% free.
- No working network if DNS lookup of `www.google.com` fails.
- Print the first failing message and exit 1, otherwise print `Everything ok` and exit 0.

## What Blood could not do from the standard library

Blood 0.0.19 has no `disk_usage` / `statvfs` API. `std.sys.Fs.stat` reports one file, not filesystem free space. The disk check therefore calls libc `statvfs` through a small FFI wrapper (`Disk.Live`). That wrapper is Linux x86-64 specific: it depends on glibc's `struct statvfs` layout.

DNS, file existence, stdout, and exit codes are in `std`.

## Comparison with the Python version

Measured on this Linux x86-64 host, Blood 0.0.19, CPython 3.12.3.

| | Python | Blood |
|---|---|---|
| Implementation size | 52 lines (`all_checks.py`) | 141 lines (`main.blood`) plus 6-line `package.blood` |
| Tests | none | 115 lines, 15 tests |
| Runnable artifact | CPython plus the `.py` file | 271,464 byte debug binary; 123,360 byte `--release` binary |
| Median wall time, 20 runs after warmup | 24.4 ms for the committed script (no-op); 27.6 ms for the same three checks run from `python3 -c` | 1.06 ms debug binary; 1.02 ms release binary |

`blood run` is slower than the built binary because it compiles first. After a release build, the Blood tool is about 25× faster than CPython on this check, mostly from interpreter startup plus `gethostbyname`. The DNS lookup dominates both.

## Blood rough edges hit during the port

- No std API for filesystem free space, so a one-function health check needed FFI, a `@repr(C)` struct, and a hand-written glibc layout.
- User packages cannot `provide` an `extern service` (`.Unsafe` is reserved). The working pattern is a Blood `service` with a default layer that calls the extern service.
- `std.ffi.CStr.from_str` needs `std.mem.Arena`, and a program root cannot materialize that region. The layer body has to `provide { std.mem.Arena }` itself.
- Bare `str` cannot cross the C ABI; paths must become `CStr`.
- `@derive(Copy)` is rejected on structs that hold `str`, and lint warns on `Copy` structs larger than 64 bytes (`StatVfs` is 112).
- Catching `std.sys.DnsError` requires naming variants; `DnsError { .. }` is refused because it is an enum.
- Docs are split across `blood guide`, the installed skill, and `std.sig`. `std.sig` is an index, not a tutorial, and disk usage is simply absent rather than marked missing.
