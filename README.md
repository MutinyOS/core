# mutinyos-core

Builds the base system on the host. Three things are compiled here: the Linux
kernel from source with a trimmed config, and busybox and dash as static musl
binaries. Nothing in this repo touches a rootfs, and nothing is compiled on
the booted system. The artifacts land in `out/`, which is gitignored.

This is the long pole of the project. A tinyconfig kernel is still a real
kernel build.

## artifacts

| file | size | what it is |
| --- | --- | --- |
| `out/vmlinuz` | 1790976 bytes | linux 7.3.9, bzImage, 64-bit, no modules |
| `out/busybox` | 1075080 bytes | busybox 1.38.0, static musl, 354 applets, no shell |
| `out/dash` | 194520 bytes | dash 0.5.13.6, static musl, stripped |

`out/vmlinuz` is a byte-identical copy of
`.build/linux-7.3.9/arch/x86/boot/bzImage`. `file` reports both userspace
binaries as statically linked. A dynamic binary in `out/` is a bug: it would
not run in the image.

## commands

```
./build kernel      # fetch, configure and build linux 7.3.9
./build busybox     # fetch, configure and build busybox 1.38.0 static musl
./build dash        # fetch, configure and build dash 0.5.13.6 static musl
./build all         # the three above, in that order
./build clean       # drop out/ and the unpacked source trees
```

Each of the three build subcommands is idempotent. Every `mk/*` script looks
for its artifact before it fetches or builds anything, so a second run prints
one line and exits without rebuilding:

```
$ ./build kernel
vmlinuz already in out/, nothing to do
```

`./build clean` removes `out/` and the three unpacked trees
(`linux-7.3.9`, `busybox-1.38.0`, `dash-0.5.13.6`) but keeps the downloaded
tarballs, which are slow to get. Any half downloaded `.part` file goes too.
Running `./build` with no argument prints the usage line and exits 1.

`./build all` says which of the three it is on, so a four minute build does
not look like a hang:

```
== 1 of 3, kernel ==
== 2 of 3, busybox ==
== 3 of 3, dash ==
```

Each script under `mk/` is standalone too, so it can be run by hand without
going through the dispatcher.

## layout

```
build              # dispatcher: kernel | busybox | dash | all | clean
mk/kernel          # fetch, configure, build
mk/busybox         # fetch, configure, build with CC=musl-gcc
mk/dash            # fetch, configure, build with CC=musl-gcc
config/kernel      # the trimmed kernel config, 2123 lines
config/busybox     # the busybox config, 1244 lines
out/               # vmlinuz, busybox, dash
```

Sources are unpacked into `.build/` one level above this repo, never inside
it. `config/kernel` is the same file that produced the built kernel, and
`config/busybox` is the same as the `.config` the binary was built from apart
from the timestamp line that busybox rewrites.

## busybox config

The config is a saved `.config` with a set of deltas baked in. The important
ones:

```
CONFIG_STATIC=y
CONFIG_ASH=n
CONFIG_HUSH=n
CONFIG_SH_IS_NONE=y
CONFIG_FEATURE_SH_STANDALONE=n
```

There is no shell in busybox at all. dash is the shell, and it is a real
standalone binary, so a second shell inside busybox would be dead weight and
a second thing to keep consistent. `CONFIG_SH_IS_NONE=y` takes that decision
literally: no applet answers to `sh`, and busybox cannot interpret a script
on its own.

The result is 354 applets and no shell among them:

```
$ out/busybox --list | wc -l
354
$ out/busybox --list | grep -E '^(sh|ash|hush)$'
$
```

The applets kept cover the boot path and the package manager: `mount`,
`umount`, `switch_root`, `mke2fs`, `mkfs.ext2`, `dd`, `sync`, `sleep`, `wget`,
`ip`, `udhcpc`, `ifconfig`, `route`, `tar`, `gzip`, `gunzip`, `cpio`, `init`,
`halt`, `poweroff`, `reboot`, and the file and text utilities `pkg` needs
(`find`, `sort`, `comm`, `sed`, `awk`, `xargs`, `du`, `grep`, `sha256sum`).

`CONFIG_FEATURE_WGET_HTTPS` stays off. A static musl build has no TLS and
there is no openssl in the image, so recipes carry plain `http://` urls.

## kernel config

Linux 7.3.9 from cdn.kernel.org, starting from `make tinyconfig` and then
turning on exactly what a boot needs. `mk/kernel` copies `config/kernel`
over `.config` and runs `make olddefconfig`. The decisions that matter:

- 64-bit: `CONFIG_64BIT=y`, `CONFIG_X86_64=y`. An earlier config had
  `CONFIG_X86_32=y`, which would never have run the x86-64 userspace. Check
  this after any config change.
- No modules: `CONFIG_MODULES` is not set, so there is no module tree to
  ship.
- Storage and network: `CONFIG_VIRTIO_MENU=y`, `CONFIG_VIRTIO_PCI=y`,
  `CONFIG_VIRTIO_BLK=y`, `CONFIG_VIRTIO_NET=y`. `VIRTIO_PCI` sits behind the
  `VIRTIO_MENU` menuconfig, so setting it on its own gets silently dropped.
- Filesystems: `CONFIG_EXT2_FS=y` and `CONFIG_EXT2_FS_XATTR=y` for the
  installed system, plus `PROC_FS`, `SYSFS` and `TMPFS`. `CONFIG_OVERLAY_FS`
  is not set, because persistence is done with an installer and not a union
  mount.
- Initramfs: `CONFIG_BLK_DEV_INITRD=y` and `CONFIG_RD_GZIP=y`, since the live
  image is packed with `gzip -9`.
- Boot path: `CONFIG_BINFMT_ELF=y`, `CONFIG_BINFMT_SCRIPT=y` (the `/init` in
  the image is a shell script), `CONFIG_DEVTMPFS=y`,
  `CONFIG_DEVTMPFS_MOUNT=y`, `CONFIG_PRINTK=y`, `CONFIG_TTY=y`,
  `CONFIG_UNIX98_PTYS=y`, `CONFIG_SERIAL_8250=y`,
  `CONFIG_SERIAL_8250_CONSOLE=y`.

All 14 of the boot options the live image depends on are `=y` in the shipped
config. Sound, USB, wireless, IPv6 and the SCSI stack are not set.

## the downloads

All three sources are fetched over the network the first time you build. The
kernel tarball is 162708736 bytes and takes a minute or two, so `wget` is
called with `--progress=bar` and you get a bar with a speed and an estimate
rather than one line and silence.

The download goes to a `.part` file and is moved into place only after its
size has been checked against the size upstream says it should be. A download
that stops short gives a different size and is thrown away instead of being
left behind looking like a finished tarball. `build clean` also removes any
`.part` file.

`mk/busybox` does not run `make defconfig`. On a fresh tree `defconfig` asks
about options it has never seen and waits for an answer, so the build stops
there. The saved `config/busybox` is the one that gets used, and
`yes '' | make oldconfig` settles whatever it does not know about.

## host requirements

`gcc`, `make`, `bc`, `flex`, `bison`, `perl`, `xz`, `wget` and `musl-gcc`.
The scripts also call `file`, `strip`, `yes`, `nproc` and `tar`, and the
busybox tarball needs `bzip2` to unpack.

The kernel is built with the host `gcc`, not `musl-gcc`. It has its own libc
and it only needs to be able to run static binaries, which is the default.
busybox and dash are built with `CC=musl-gcc`.

One host fact that shapes the build: musl dynamic binaries do not run here. A
`musl-gcc` build without `-static` dies at load with
`/usr/lib/libc.so: invalid ELF header`, because the host loader looks in the
wrong place. So everything userspace is `-static`.

## build gotchas

These three cost real time.

**musl ships no kernel headers.** There is no `linux/`, `asm/`, `asm-generic`
or `mtd/` under `/usr/lib/musl/include`, and busybox needs them: `init.c`
includes `<linux/vt.h>`, `mkfs_ext2.c` (which is the `mke2fs` applet)
includes `<linux/fs.h>`, and `ubirename.c` includes `<mtd/mtd-user.h>`.
`mk/busybox` symlinks exactly those four directories into `.build/kheaders`
and passes `-I` on that directory:

```sh
kh="$src/kheaders"
mkdir -p "$kh"
for h in linux asm asm-generic mtd; do
	[ -e "$kh/$h" ] || ln -sfn "/usr/include/$h" "$kh/$h"
done
...
make -j"$(nproc 2>/dev/null || echo 2)" CC=musl-gcc EXTRA_CFLAGS="-I$kh"
```

A bare `-I/usr/include` must not be used. It would put the whole glibc header
tree on the search path and let glibc headers shadow musl.

**The flag is `EXTRA_CFLAGS`, not `CFLAGS_EXTRA`.** `CFLAGS_EXTRA` is not a
busybox variable. It is not referenced anywhere in the busybox makefiles, so
make accepts it on the command line and silently ignores it, and the build
then fails on the missing headers. `EXTRA_CFLAGS` is what
`scripts/Makefile.lib` and `scripts/Makefile.IMA` actually read.

**`loadfont.o` drags in `<sys/kd.h>`.** The generated `console-tools/Kbuild`
has both of these lines:

```
lib-$(CONFIG_LOADFONT) += loadfont.o
lib-$(CONFIG_SETFONT) += loadfont.o
```

so the object is compiled when either option is on. `loadfont.c` includes
`<sys/kd.h>`, which musl forwards to `<bits/kd.h>` and then to
`<linux/kd.h>`. Both `CONFIG_LOADFONT` and `CONFIG_SETFONT` are off, along
with the rest of the virtual terminal applets (`chvt`, `deallocvt`,
`dumpkmap`, `fgconsole`, `kbd_mode`, `loadkmap`, `openvt`, `reset`, `resize`,
`setconsole`, `setkeycodes`, `showkey`). This distro boots on ttyS0 and has no
VT. `clear` and `setlogcons` stay on because they do not include `kd.h`.

## checking the result

```
ls -l out/
file out/busybox        # must say statically linked
file out/dash           # must say statically linked
out/busybox --list | wc -l
grep -E '^CONFIG_(64BIT|X86_64|X86_32)=' config/kernel
```
