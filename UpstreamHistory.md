This page is used by the kernel team to keep track of patches they are working on.

## To write
### ASPEED
 * i2c dma
 * i2c multi master (Google?)
 * Framebuffer (DRM)
 * Video compression engine
 * Video capture
 * Crypto engine
 * SDHCI
 * PCIe
### Nuvoton
 * Fan controller
 * i2c master 

## To submit
 * CFAM i2c
### ASPEED
 * Serial GPIO
### Nuvoton
 * Nuvoton clk
 * Nuvoton mtd
 * Nuvoton adc
 * Nuvoton rng
 * Nuvoton network driver (EMC)
 
## Submitted for review
 * dps310 [v1](https://patchwork.kernel.org/patch/9710865/) (Joel)
### ASPEED
 * [USB slave (UDC)](https://www.spinics.net/lists/linux-usb/msg158837.html) (Benh)
 * [OCC driver](https://lwn.net/Articles/710365/) (Eddie / Andrew)
 * Mailbox (Cyril)
 * JTAG (https://lkml.org/lkml/2017/12/25/75) (Oleksandr)
 * eSPI (Intel)
 * PECI (Intel)
 * KCS (Intel)

## Staged for 4.16
 * [clk driver](https://www.spinics.net/lists/arm-kernel/msg625014.html) (Joel)
 * [PMBus core enhancements and MAX31785 control](https://www.spinics.net/lists/kernel/msg2652538.html) (Andrew)
 * [GPIO reset tolerance](https://www.spinics.net/lists/kernel/msg2661587.html) (Andrew)

## In 4.15
 * [MAX31785 monitoring](https://www.spinics.net/lists/devicetree/msg200930.html) (Andrew)

## In 4.14
 * [pinctrl support for USB](https://www.spinics.net/lists/devicetree/msg186009.html) (Andrew)

## In 4.13
 * FSI core (Chris Bostic)
 * I2C [v11](https://lkml.org/lkml/2017/6/20/945) (Brendan)
 * USB host (OHCI) [v2](https://www.spinics.net/lists/linux-usb/msg157368.html) (Benh)
 * Vuart [v1](https://lkml.org/lkml/2017/3/28/54) [v4](https://lkml.org/lkml/2017/5/2/79) (Joel/Jk)

## In 4.12
 * [LPC Host Interface Controller](https://lkml.org/lkml/2017/2/16/802) (Cyril)
 * ADC [v4](http://patchwork.ozlabs.org/patch/742865/) (Rick)
 * [GPIO debounce](https://lkml.org/lkml/2017/2/20/315) (Andrew)
 * [Pinconf]( https://lkml.org/lkml/2017/2/20/314) (Andrew)

## In 4.11
 * [LPC bindings](http://www.spinics.net/lists/devicetree/msg155228.html) (Andrew)
 * [pinctrl enhancements](https://lkml.org/lkml/2016/12/20/68) (Andrew)
 * [spi-nor](http://lists.infradead.org/pipermail/linux-mtd/2016-October/069726.html) (Cedric)
 * [defconfig](http://lists.infradead.org/pipermail/linux-arm-kernel/2017-January/480408.html) (Joel)
 * [soc](http://lists.infradead.org/pipermail/linux-arm-kernel/2017-January/480409.html) (Joel)
 * [devicetree](http://lists.infradead.org/pipermail/linux-arm-kernel/2017-January/480411.html) (Joel)
 * [GPIO banks](http://www.mail-archive.com/linux-kernel@vger.kernel.org/msg1319620.html) (Andrew)

## In 4.10
 * [adm1275 driver fix](https://lkml.org/lkml/2016/10/18/4) (Joel/Yi)

## In 4.9
 * [Pinmux and GPIO](https://lkml.org/lkml/2016/8/30/61) (Andrew)
 * [ftgmac100 ast2500 support](http://git.kernel.org/cgit/linux/kernel/git/davem/net-next.git/commit/?id=cdd0766d7da19085e88df86d1e5e21d9fe3d374f) (Joel)
 * [NCSI Fixes](http://git.kernel.org/cgit/linux/kernel/git/davem/net.git/commit/?id=ae3877bce505e5591832bcb7d8a7aefb74a04ffb) (Gavin)
 * BT (Cedric)

## In 4.8
 * NCSI [v1](http://marc.info/?l=linux-netdev&m=146752399907600&w=2) [v3](https://www.mail-archive.com/netdev@vger.kernel.org/msg120009.html) (Gavin)
 * [IRQ controller](http://lists.infradead.org/pipermail/linux-arm-kernel/2016-May/429111.html) (Joel/Ben)
 * [Watchdog](http://lists.infradead.org/pipermail/linux-arm-kernel/2016-May/430009.html) (Joel)
 * [Clocksource](http://lists.infradead.org/pipermail/linux-arm-kernel/2016-May/427936.html) (Joel/Ben)

## In 4.7
 * [Arch](http://lists.infradead.org/pipermail/linux-arm-kernel/2016-May/427928.html) (Joel)
 * [Devicetree](http://lists.infradead.org/pipermail/linux-arm-kernel/2016-May/427929.html) (Joel)
 * [Defconfig](http://lists.infradead.org/pipermail/linux-arm-kernel/2016-May/427930.html) (Joel)