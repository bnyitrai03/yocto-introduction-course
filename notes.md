# Setup toolchain
```bash
wget https://toolchains.bootlin.com/downloads/releases/toolchains/aarch64/tarballs/aarch64--glibc--stable-2026.08-1.tar.xz
```
## Extract in home
```bash
tar xf aarch64--glibc--stable-2026.08-1.tar.xz
```
## Add to path
```bash
export PATH="$PWD/aarch64--glibc--stable-2026.08-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
```

# Build from hello-shared/
```bash
cd hello-shared
make clean
make
```
## Check artifacts
```bash
file hello libmessage.so > file_output.txt
```

## Inspect binaries
```bash
{
    printf '\n===== readelf -dW hello (NEEDED, RPATH) =====\n'
    "${CROSS_COMPILE}readelf" -dW hello

    printf '\n===== readelf --dyn-syms -W hello (print_message undefined) =====\n'
    "${CROSS_COMPILE}readelf" --dyn-syms -W hello

    printf '\n===== readelf -dW libmessage.so (NEEDED libc, SONAME) =====\n'
    "${CROSS_COMPILE}readelf" -dW libmessage.so

    printf '\n===== readelf --dyn-syms -W libmessage.so (print_message defined) =====\n'
    "${CROSS_COMPILE}readelf" --dyn-syms -W libmessage.so

} > readelf_output.txt 2>&1
```

## Capture `build.log`
```bash
{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

# Questions

- Which compiler option produces position-independent code?
-fPIC. Shared libraries can be mapped at different virtual addresses in
different processes, so their code must not depend on a fixed load address.
PIC uses position-independent addressing to share safely.

- Why does compiling on the Linux PC not imply the program can run there?
The cross-compiler emits AArch64 machine code, which the x86_64 host cannot execute.

- Which `NEEDED` entry in `hello` records its dependency on your library?
`readelf -dW hello` shows `(NEEDED) Shared library: [libmessage.so]`. That entry
comes from linking with `-lmessage`; the other `NEEDED` entry is `libc.so.6`.

- Where is `print_message` undefined, and where is it defined?
It is undefined in `hello`, `readelf --dyn-syms -W hello` lists it as
`FUNC GLOBAL UND print_message`. It is defined in
`libmessage.so`, shown as `FUNC GLOBAL DEFAULT 11 print_message`.

- Which library supplies the C output routine used by `message.c`?
Although `message.c` calls `printf`, the compiler with `-O2` turns it into `puts`, so
`libmessage.so` has an undefined `puts@GLIBC_2.17` symbol resolved by glibc.

- How will the runtime dynamic loader find `libmessage.so` after the two files are copied to another machine?
The loader expands `$ORIGIN` to the directory containing `hello`, so when both files are in the same directory it finds `libmessage.so`.