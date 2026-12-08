
# Build Notes

- Built `hello` and `libmessage.so` with Bootlin `2024.05-1` (GCC `13.3.0`, prefix `aarch64-linux-`) using `make clean && make`. I installed GNU Make before building. `file` confirmed both outputs are AArch64, so they cannot run directly on my x86-64 host.
- The Makefile compiles `message.c` with `-fPIC` so the library can load at different addresses. `main.c` calls `print_message()` once.
- `readelf` shows `NEEDED: libmessage.so` in `hello`. `print_message` is undefined in `hello` and defined in `libmessage.so`, which imports `puts()` from glibc (`libc.so.6`).
- `RPATH=$ORIGIN` lets the loader find `libmessage.so` next to `hello`. Build and verification commands are in `commands.txt`.
