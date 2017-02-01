This is a list of tests and checks to perform before submitting patches.

## Read the upstream documentation

https://kernelnewbies.org/UpstreamMerge
https://kernelnewbies.org/FirstKernelPatch

https://www.kernel.org/doc/html/latest/process/submitting-patches.html

## Review your patch

Take a look at both your patch and the commit message.

Ensure it makes sense for someone else reading it.

Make sure any comments are relevant to the final version of the code.

## Fix build warnings

Ensure you have tested the version of the code you're sending upstream. Just before running `git format-patch`, run `make clean && make`, and watch the build output for any warnings in your code.

## Checkpatch

In the kernel source tree there is a script called `checkpatch.pl`. Run your patches through this tool and fix the issues it reports.

```
./scripts/checkpatch.pl 0000-drivers-msic-support-for-flux-capacitor.patch
```

## Boot in Qemu

The OpenBMC team has created an accurate Qemu model of the Palmetto (ast2400) and Romulus (ast2500). Please test your kernel+device tree changes in both of these machines.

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