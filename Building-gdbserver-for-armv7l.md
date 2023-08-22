This is how I compiled a static version of gdbserver 8.2 for use on a rooted home router. This particular router has a BCM963138 CPU, which has an armv7l architecture (so, 32 bits). It runs a small linux system.

Since my particular target CPU doesn't support hardware floating point, we need a toolchain with the GNU EABI and soft float. The latest toolchain I could find on <https://developer.arm.com/> that had these feature is GCC 8.2, so that's what we're going to use.

## Get the Toolchain

Download and extract the toolchain. It's available on <https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads> by followign "GNU toolchain releases for A-profile processors (discontinued)", "Downloads: 8.2-2019.01", "AArch32 target with soft float (arm-linux-gnueabi)", "gcc-arm-8.2-2019.01-x86_64-arm-linux-gnueabi.tar.xz":

```sh
wget https://developer.arm.com/-/media/Files/downloads/gnu-a/8.2-2019.01/gcc-arm-8.2-2019.01-x86_64-arm-linux-gnueabi.tar.xz
tar --zstd -xvf gcc-arm-8.2-2019.01-x86_64-arm-linux-gnueabi.tar.xz
```

## Get GDB

The latest version of gdbserver doesn't compile with this toolchain. To play it safe and avoid wasting time, I switched to the same version (8.2) we're using for the toolchain.

```sh
wget https://ftp.gnu.org/gnu/gdb/gdb-8.2.1.tar.xz
tar --zstd -xvf gdb-8.2.1.tar.xz
```

## Build gdbserver

```sh
cd gdb-8.2.1/gdb/gdbserver
mkdir obj
cd obj

# Start a new shell to preserve our environment
bash
export PATH=$(realpath ../../../../gcc-arm-8.2-2019.01-x86_64-arm-linux-gnueabi/bin):$PATH
export CC=arm-linux-gnueabi-gcc
export LDFLAGS=-static
../configure --host arm-linux-gnueabi
make -j 32    # I have 32 logical cores :)

# This is optional but will result in a much smaller binary
arm-linux-gnueabi-strip -s gdbserver
```