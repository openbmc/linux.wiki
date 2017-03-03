This contains a list of the out-of-tree patches that are being carried according to the [[DevelopmentProcess]].

The current tree is based on 4.10.

## ![#00ff00](http://placehold.it/15/00ff00/000000?text=+) Green

These patches are being carried for their first cycle. It is expected that at this time they are being reviewed by upstream.

| Patch | Author | Date of inclusion |
| ---   | ---    | ---               |
| None  |        |                   |


## ![#ffa500](http://placehold.it/15/ffa500/000000?text=+) Orange

These patches are being carried for their second cycle. It is expected they are close to being merged upstream.

| Patch | Author | Date of inclusion |
| ---   | ---    | ---               |
| None  |        |                   |

## ![#ff0000](http://placehold.it/15/ff0000/000000?text=+)  Red

These patches are being carried for their third cycle, and will not be considered for inclusion again.

| Patch | Author | Date of inclusion |
| ---   | ---    | ---               |
| None  |        |                   |

## Backports

These patches are in the upstream maintainers tree, or Linus tree, but are not in a release yet.

| SHA |                                                      Description |
| ---   | ---    |
| [0e81eb77f5f8](https://github.com/torvalds/linux/commit/0e81eb77f5f81be9a3fd4a080eba9abfb6e54a3a) |                     ARM: configs: Update Aspeed with new drivers |
| [d90722795e9b](https://github.com/torvalds/linux/commit/d90722795e9b1db5844f8aadbf88e02dbeb7cabb) |         ARM: dts: aspeed-g4: Add syscon and pin controller nodes |
| [09955007b2f6](https://github.com/torvalds/linux/commit/09955007b2f643e07cc5fa21a34da6cec97bb7a1) |           ARM: dts: aspeed-g4: Add gpio controller to devicetree |
| [daf042580a0d](https://github.com/torvalds/linux/commit/daf042580a0dacd894a3825dd6f048364fd66770) |             ARM: dts: aspeed-g5: Add SoC Display Controller node |
| [cec822f89ec1](https://github.com/torvalds/linux/commit/cec822f89ec19b181dc02e2a0c6441d107d8b4d9) |                     ARM: dts: aspeed-g5: Add LPC Controller node |
| [b590c8d2eed5](https://github.com/torvalds/linux/commit/b590c8d2eed5748dfe52c4fc13df6cadb1b56d58) |         ARM: dts: aspeed-g5: Add syscon and pin controller nodes |
| [2039f90d136c](https://github.com/torvalds/linux/commit/2039f90d136cd5248affb87a780b2ddaae337567) |           ARM: dts: aspeed-g5: Add gpio controller to devicetree |
| [e53a7f1b998d](https://github.com/torvalds/linux/commit/e53a7f1b998dc84cc840554d55140ea2a0e330fc) |                     ARM: dts: aspeed: Reserve framebuffer memory |
| [9b08d4506cf8](https://github.com/torvalds/linux/commit/9b08d4506cf838d6bc9eac2b5db5482e5cf0ad18) |                   ARM: dts: aspeed: Correct palmetto device tree |
| [34ea5c9de39b](https://github.com/torvalds/linux/commit/34ea5c9de39bd6ae23d373af9fd0c276e5585519) |           ARM: dts: aspeed: Add ftgmac100 to g4 and g5 platforms |
| [8f9bafbb92c0](https://github.com/torvalds/linux/commit/8f9bafbb92c0308cf8d33536803c822e14bed4d7) |                       ARM: dts: aspeed: Add Romulus BMC platform |
| [43c08c1c1ae5](https://github.com/torvalds/linux/commit/43c08c1c1ae576a1517b31c9e3b615104c5ff131) |                              ARM: aspeed: Select pinctrl drivers |
| [7153f8ef679d](https://github.com/torvalds/linux/commit/7153f8ef679d5fcb2d9c69a19613399194600f5b) |                            gpio: aspeed: Make bank names strings |
| [1736f75d35e4](https://github.com/torvalds/linux/commit/1736f75d35e47409ad776273133d0f558a4c8253) |                      gpio: aspeed: Add banks Y, Z, AA, AB and AC |
| [619e96f4bf9d](https://github.com/torvalds/linux/commit/619e96f4bf9d3d79836c324d59803e3f22606a06) |                gpio: aspeed: Remove dependence on GPIOF_* macros |
| [c95b0fec3cff](https://github.com/torvalds/linux/commit/c95b0fec3cff0ba584fd2f9e71fd9001ad15381a) | pinctrl: aspeed: dt: Fix compatibles for the System Control Unit |
| [7d29ed88acbb](https://github.com/torvalds/linux/commit/7d29ed88acbbf00e2056634bd4c0172d55d2568c) |  pinctrl: aspeed: Read and write bits in LPC and GFX controllers |
| [6d329f14a75f](https://github.com/torvalds/linux/commit/6d329f14a75f3858a1254abca8b94d4fab556a9a) |           pinctrl: aspeed-g4: Add mux configuration for all pins |
| [f1337856dd88](https://github.com/torvalds/linux/commit/f1337856dd88858bf58bd062306ccbfb63303085) |           pinctrl: aspeed-g5: Add mux configuration for all pins |
| [b75dd8722e17](https://github.com/torvalds/linux/commit/b75dd8722e1779767a018009ab6550de33a9136e) |               pinctrl: aspeed: Fix kerneldoc return descriptions |
| [8ccb6dc6e999](https://github.com/torvalds/linux/commit/8ccb6dc6e999008bc5d50bdb5badedd636f58e1c) | pinctrl: aspeed: g4: Fix mux configuration for GPIOs AA[4-7], AB[0-7] |
| [ceb720c71b63](https://github.com/torvalds/linux/commit/ceb720c71b6309e7f0e91346779f538625eff3aa) |  mtd: spi-nor: add memory controllers for the Aspeed AST2500 SoC |
| [e56beebbc734](https://github.com/torvalds/linux/commit/e56beebbc7341fd72251bd31580ca4e4e5164d0f) |   mtd: aspeed: add memory controllers for the Aspeed AST2400 SoC |
| [28309572aac4](https://github.com/torvalds/linux/commit/28309572aac4c632666053dc8bf9906a3594b8d2) |         mtd: name the mtd device with an optional label property |
| [2bfc74527426](https://github.com/torvalds/linux/commit/2bfc7452742617fe1182b742917e6e9032eae52c) | dt-bindings: mtd: add a common label property to all mtd devices |
| [f40a2725ea72](https://github.com/torvalds/linux/commit/f40a2725ea720a6270d3970cf11472da66924624) |   mtd: aspeed: fix compile warning in aspeed_smc_read_from_ahb() |
| [d91f6cee98b6](https://github.com/torvalds/linux/commit/d91f6cee98b6e0ef5a05209ca9b741d23086cdb2) | mtd: aspeed: remove redundant dev_err call in aspeed_smc_probe() |

