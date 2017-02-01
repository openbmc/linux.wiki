Some general hints for kernel development.

## Out-of-tree builds

You can build a kernel out of the yocto environment, by using the initramfs
(from a pre-existing yocto build) directly:

```
make ARCH=arm \
    O=obj \
    CROSS_COMPILE=arm-linux-gnueabihf- \
    CONFIG_INITRAMFS_SOURCE=/path/tp/obmc-phosphor-image-palmetto.cpio.gz
```

(adjust `O` and `CROSS_COMPILE` parameters as appropriate).

You'll need to use `aspeed_g4_defconfig` or `aspeed_g5_defconfig` as your base
kernel configuration.

The cpio can be found in the following yocto output directory:

```
 build/tmp/deploy/images/palmetto/
```

## Testing in u-boot

### Building
```
$ git clone https://github.com/openbmc/qemu -b aspeed
$ cd qemu
$ ./confugure --target-list=arm-softmmu
$ make
```

### Booting a kenrel
```
~/dev/qemu/cedric/arm-softmmu/qemu-system-arm -m 512 -M romulus-bmc \
	-nodefaults -nographic -serial stdio \
	-net nic -net user,hostfwd=:127.0.0.1:2222-:22,hostname=qemu \
	-drive file=flash-romulus,format=raw,if=mtd \
	-drive file=flash-romulus,format=raw,if=mtd \
	-drive file=romulus.pnor,format=raw,if=mtd \
        -kernel ~/dev/linux/arch/arm/boot/zImage
        -dtb ~/dev/linux/arch/arm/boot/dts/aspeed-bmc-opp-romulus.dtb
```

### Booting a kernel with u-boot

TODO: Document how to put the FIT kernel+initramfs into the flash image

## Building a uImage

To build a uImage (for example, to netboot):

```
# build a zImage using the obmc rootfs
make ARCH=arm \
    O=obj \
    CROSS_COMPILE=arm-linux-gnueabihf- \
    CONFIG_INITRAMFS_SOURCE=/path/tp/obmc-phosphor-image-palmetto.cpio.gz

# create a combined zImage + DTB image
cat obj/arch/arm/boot/zImage \
    obj/arch/arm/boot/dts/aspeed-bmc-opp-palmetto.dtb \
        > obj/aspeed-zimage

# create a uImage
./scripts/mkuboot.sh -A arm -O linux -C none -T kernel \
    -a 0x40008000 -e 0x40008000 -n $USER-`date +%Y%m%d%H%M` \
    -d obj/aspeed-zimage obj/uImage
```