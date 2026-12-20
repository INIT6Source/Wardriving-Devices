# Wardriving Devices

A curated collection of commercially available wardriving devices, DIY builds, development boards, and wireless hardware.

## Dedicated devices

| Device | Maker | Distinguishing feature |
| --- | --- | --- |
| [Biscuit Pro](https://biscuitshop.us/products/biscuit-pro) | Biscuit Shop | Portable dual-band scanner that uses the paired phone’s GPS. |
| [C5 Wardriver](https://justcallmekokollc.com/products/c5-wardriver) | JustCallMeKoko | Original host board with a separate ESP32-C5 development board and onboard GPS. |
| [C5 Wardriver v2](https://justcallmekokollc.com/products/c5-wardriver-v2) | JustCallMeKoko | Integrates the ESP32-C5 module directly into the board. |
| [ESP32-C5 Quad Wardriver](https://archlabs.tech/products/archlabs-esp32-c5-quad-wardriver) | Arch Labs | A single rig containing four ESP32-C5 boards. |
| [ESP32 Marauder Pocket Unit Mini V2](https://www.tindie.com/products/honeyhoneytrading/esp32-marauder-pocket-unit-mini-v2/) | HoneyHoneyTrading | Handheld Marauder device with built-in GPS. The listing specifies the **Mini V2**. |

## Additional devices and kits

| Device or project | What it is | Where it appeared |
| --- | --- | --- |
| [Biscuit Ultra](https://biscuitshop.us/products/biscuit-ultra) | Biscuit model with external antenna connectors. | [CodeHedge](https://github.com/CodeHedge) and [thebaldgeek](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html) |
| [Biscuit Crumb](https://biscuitshop.us/products/biscuit-crumb) | Compact single-board model that can also serve as a satellite node. | [Biscuit Pro](https://biscuitshop.us/products/biscuit-pro) and [thebaldgeek](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html) |
| [WiFi Shuriken](https://shop.se.gfau.lt/products/wifi-shuriken) | CoD_Segfault’s [controller and scanner system](https://github.com/CoD-Segfault/wifi-shuriken). | [Segfault’s Workbench](https://shop.se.gfau.lt/) |
| [Signal Sleuth v1.1 PCB](https://463n7.io/products/signal-sleuth-pcb) | A circuit board for a build based on Joseph Hewitt’s Wardriver. | [463n7.io](https://463n7.io/) |
| [SLIM Signal Sleuth v1.1 Kit](https://463n7.io/products/slim-signal-sleuth-kit) | A separate kit with a slimmer board layout. Assembly required. | [463n7.io](https://463n7.io/) |
| [Wardriver.uk Rev 3](https://wardriver.uk/how_it_works_3) | Joseph Hewitt’s third-generation portable Wardriver. | [thebaldgeek](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html) |
| [The Wifydra](https://github.com/lozaning/The_Wifydra) | Lozaning’s open-source multi-radio wardriving build. | [thebaldgeek](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html) |

## DIY builds and vehicle rigs

| Build | Description | Source |
| --- | --- | --- |
| [DIY Biscuit](https://biscuitshop.us/pages/diy-biscuits) and Biscuit DIY Node | Two uses for compatible ESP32-C5 boards. The DIY Biscuit pairs with the app. A node works with a manager. | [CYM WebFlasher](https://codehedge.github.io/diy_node_web_flasher/) and [thebaldgeek](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html) |
| CYD Marauder | Marauder running on a Cheap Yellow Display board. The bookmark identifies the platform without specifying a board revision. | [CYM WebFlasher](https://codehedge.github.io/diy_node_web_flasher/) |
| [Ferris](https://www.busysignal.io/wardrive-ferris/) and [Ferris 3.0](https://www.busysignal.io/wardriveferris3/) | Two generations of BusySignal’s vehicle rig. Sloan and Cameron are computers in the original build. | [Ferris project](https://github.com/busysignal/FerrisWarDrive-Configs) and [thebaldgeek](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html) |
| Knight Rider | BusySignal’s World Wide WarDrive 2025 vehicle rig. | [Equipment and Stats](https://www.busysignal.io/wwwd2025-defcon33/) |
| HP Jornada with an ORiNOCO card | An early handheld setup described by the author. | [thebaldgeek](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html) |

## Phones and tablets

These are the models named in the [wardriving guide](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html) and [BusySignal’s event report](https://www.busysignal.io/wwwd2025-defcon33/). Shortened names may refer to the same phone.

| Brand | Models mentioned |
| --- | --- |
| Google Pixel | 5, 6, 8 Pro, 9 Pro, 9 Pro XL. The guide also uses “Pixel 8” and “Pixel 9” in abbreviated lists. |
| Samsung Galaxy | S10, S20, S20 FE, S25, Note9, Note20 Ultra |
| Google Nexus | Nexus 7 tablet |
| Mentioned as untested by the guide’s author | OnePlus 15, Samsung Galaxy S24 and S26 Ultra |
| Unclear model names | The guide also says “Samsung G20” and “Samsung G23.” It switches between G20 and S20. The exact G23 model is unclear. |

## Radios, boards, and supporting hardware

| Type | Models and source |
| --- | --- |
| Directly bookmarked development board | [Seeed Studio XIAO ESP32-C5](https://www.amazon.com/Seeed-Studio-XIAO-ESP32-ESP32C5/dp/B0GWQ8K461), also listed in the [DIY Biscuit guide](https://biscuitshop.us/pages/diy-biscuits). |
| Directly bookmarked outdoor access point | [Wavlink WL-WN573HX1, AX1800](https://forum.openwrt.org/t/openwrt-on-wavlink-wn573hx1-outdoor-ax1800-ap/180522). The [manufacturer](https://www.wavlink.com/en_us/product/WL-WN573HX1) identifies it as an outdoor access point. |
| Modular handheld | [463n7 Cerberus Development Board](https://463n7.io/products/cerberus-development-board). The maker describes the dedicated wardriving expansion as forthcoming. |
| Multi-radio USB device | Hak5 WiFi Coconut, part of both [Ferris](https://www.busysignal.io/wardrive-ferris/) and [Knight Rider](https://www.busysignal.io/wwwd2025-defcon33/). |
| USB Wi-Fi adapters | ALFA AWUS036ACM, AWUS036ACS, [AWUS036NHA](https://www.alfa.com.tw/products/awus036nha), AWUS036NH, Panda PAU0D AC1200 and TP-Link TL-WN722N v1. [The guide](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html) also mentions the AWUS036H and TL-WN722N v2 in compatibility warnings. |
| Wi-Fi chipsets and cards | Atheros AR9271, MediaTek MT7612U and Realtek RTL8821AU in [the guide](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html). MediaTek MT7921K in [Ferris 3.0](https://www.busysignal.io/wardriveferris3/). |
| Additional boards and modules | Seeed Studio XIAO ESP32-C3 in [the Wifydra build](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html), ESP32-DevKitC V4, BW16 and ATGM336H GPS in the [Signal Sleuth kit](https://463n7.io/products/slim-signal-sleuth-kit), and ESP32-C5-DevKitC-1 in the [original C5](https://justcallmekokollc.com/products/c5-wardriver). |
| Vehicle computers and peripherals | ZimaBoard, Intel Core i7 NUC, LattePanda i5, uConsole, GM-3N USB GPS and Cradlepoint IBR200. See [Ferris 3.0](https://www.busysignal.io/wardriveferris3/) and [Knight Rider](https://www.busysignal.io/wwwd2025-defcon33/). |
| Antennas and mounts | Bingfu 9 dBi magnetic mount, Tupavco panel, and WiGLEfin phone enclosure in [the guide](https://k6thebaldgeek.blogspot.com/2025/09/wardriving.html). AccelTex ATS-00-245-46-6RPTP-96 in [Ferris 3.0](https://www.busysignal.io/wardriveferris3/). |

The [C5 Wardriver Installer](https://justcallmekoko.github.io/C5WardriverInstaller/#installer), CYM WebFlasher, and configuration files are software resources. They do not add separate device models. The list records mentions in the bookmarks and linked material, without assuming ownership or compatibility.

## Additional off-the-shelf candidates

| Device | Source | Notes |
| --- | --- | --- |
| [Piglet](https://www.midwestgadgets.org/product-page/piglet) | [Open-source project](https://github.com/hamspiced/piglet) | ESP32-based GPS logger. |
| [SigBin Drive](https://sigbinlabs.com/products/sigbin-drive/) | SigBin Labs | Standalone dual-band logger. |
| [AWOK Dual C5 Mini](https://biscuitshop.us/pages/diy-biscuits) | Firmware compatibility documentation | Confirm configuration before purchase. |
| [AWOK Dual C5 Touch](https://lab401.com/collections/pentesting/products/awok-dual-touch-c5) | Lab401 | Dual-band wardriving accessory. |
| Minino | Link pending verification | Candidate from prior research. |
| Marauder Mini v3 | Link pending verification | Candidate from prior research. |
| Marauder v8 | Link pending verification | Candidate from prior research. |
| STS Collective Biscuit T-Dongle | Link pending verification | Candidate from prior research. |
| KGTHETECH ESP32 Wardriver | Link pending verification | Candidate from prior research. |

## Contributing

Submit an issue or pull request with the device name, manufacturer, product or project URL, and documented wardriving capabilities. Distinguish complete devices from kits and components. Inclusion does not imply endorsement, current stock, or tested compatibility. Use devices lawfully and respect privacy.
