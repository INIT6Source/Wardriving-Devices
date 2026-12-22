# Wardriving Devices

A curated catalog of off-the-shelf wardriving devices and host devices paired with wardriving accessories or apps. Some setups require power, storage, or a companion phone. None require soldering or a custom hardware build. Product links do not guarantee current stock. DIY reference projects below require assembly.

**Pricing notes (December 21, 2026):** Each category is sorted by ascending estimated price (lower end of ranges; complete build cost for DIY hardware). USD, excluding shipping and taxes. Single prices are observed vendor or retailer listings unless otherwise marked; rough estimates are budgeting assumptions, not verified quotes. Flipper Zero accessory prices exclude the host (budget approximately $170–200 extra if needed). DIY estimates exclude labor and tools. Prices and availability can change. Sources are the linked listings, plus [Biscuit Shop](https://biscuitshop.us/), [JCMK storefront](https://shop.app/m/mdp21bg0r8), [AWOK manufacturer](https://awokdynamics.com/products/dual-c5-touch), and [Rev3 component list](https://wardriver.uk/component_list_3).

| Device or combination | Maker or source | Description | Estimated price (USD) |
| --- | --- | --- | --- |
| Android phone + [WiGLE WiFi Wardriving](https://play.google.com/store/apps/details?id=net.wigle.wigleandroid) | WiGLE.net (app) | Uses the phone’s built-in Wi-Fi and GPS to log networks locally. Uploads to WiGLE.net are optional. | Free app; $0 if phone owned, $50–150 used phone (estimate) |
| Android phone + [Wardrive Go](https://play.google.com/store/apps/details?id=com.rocketgod.wardrive) | RocketGod (app) | Maps Wi-Fi networks, Bluetooth devices, and cell towers in real time. Supports optional uploads to WiGLE.net. | Free app; $0 if phone owned, $50–150 used phone (estimate) |
| [ESP32 MAR-X-AUDER](https://dutchcyberworks.com/product/89/) | Dutch CyberWorks | Assembled 2.4 GHz handheld with GPS, rechargeable battery and storage. | $44 |
| [ESP32 Marauder Pocket Unit Mini V2](https://www.tindie.com/products/honeyhoneytrading/esp32-marauder-pocket-unit-mini-v2/) | HoneyHoneyTrading | Handheld Marauder device with built-in GPS. The listing specifies the **Mini V2**. | $60–100 (rough estimate) |
| [SigBin Drive](https://sigbinlabs.com/products/sigbin-drive/) | SigBin Labs | Standalone dual-band logger. | $60–120 (rough estimate) |
| [Biscuit Crumb](https://biscuitshop.us/products/biscuit-crumb) | Biscuit Shop | Compact scanner; can also serve as a satellite node. | $65 |
| [C5 Wardriver v2](https://justcallmekokollc.com/products/c5-wardriver-v2) | JustCallMeKoko | Integrates the ESP32-C5 module directly into the board. | $69 (related model listing; v2 unverified) |
| [Piglet](https://www.midwestgadgets.org/product-page/piglet) | Hamspiced | ESP32-based GPS logger. | $75 |
| [ESP32 Marauder Pocket Unit Slim Jim 5G](https://www.tindie.com/products/43015/) | HoneyHoneyTrading | Standalone ESP32-C5 dual-band Wi-Fi/BLE wardriver with GPS, touchscreen, battery and microSD. [Manufacturer manual](https://github.com/HoneyHoneyTeam/ESP32-Marauder-Pocket-Unit-Slim-Jim-5G); current stock unverified. | $80–130 (rough estimate) |
| [WiFi Shuriken](https://shop.se.gfau.lt/products/wifi-shuriken) | Segfault’s Workbench | Controller and scanner system; select the complete configuration. | $80–150 (rough estimate; complete configuration) |
| [Marauder Mini v3](https://justcallmekokollc.com/products/esp32-marauder-mini-v3) | JustCallMeKoko | Compact dual-band ESP32-C5 handheld with GPS and microSD; battery sold separately. | $95 (battery extra) |
| [Marauder v8](https://justcallmekokollc.com/products/marauder-v8) | JustCallMeKoko | Dual-band ESP32-C5 handheld with GPS and microSD; battery sold separately. | $100 (battery extra) |
| [ESP32 Marauder Double Barrel 5G V3](https://www.tindie.com/products/honeyhoneytrading/esp32-marauder-double-barrel-5g/) | HoneyHoneyTrading | Two ESP32-C5 systems with shared GPS; one standalone touchscreen unit and one Flipper Zero-controlled unit. Both support concurrent wardriving when paired with a Flipper. [Manufacturer manual](https://github.com/HoneyHoneyTeam/ESP32.Marauder.Double.Barrel.5G.by.ESP32.C5); current stock unverified. | $120–200 (rough estimate; Flipper extra) |
| [Biscuit Pro](https://biscuitshop.us/products/biscuit-pro) | Biscuit Shop | Portable dual-band scanner that uses the paired phone’s GPS. | $125 |
| [SHARKDIV](https://m5shark.com/products/sharkdiv) | M5Shark | ESP32-S3 handheld with GPS and SD logging. | $126 |
| [Biscuit Ultra](https://biscuitshop.us/products/biscuit-ultra) | Biscuit Shop | Model with external antenna connectors. | $160 |
| [ESP32-C5 Quad Wardriver](https://archlabs.tech/products/archlabs-esp32-c5-quad-wardriver) | Arch Labs | A single rig containing four ESP32-C5 boards. | $260 |

## Flipper Zero-based wardriving solutions

These commercially assembled accessories require a Flipper Zero as the host. Additional storage or software may be required.

| Device or combination | Maker or source | Description | Estimated price (USD) |
| --- | --- | --- | --- |
| Flipper Zero + [Scout Lite](https://www.pingequa.com/products/scout-lite) | PINGEQUA | ESP32-C5 dual-band Wi-Fi scanner with onboard GPS, microSD logging and SigRoam app support. | $64.98 (accessory only) |
| Flipper Zero + [ESP32-C5 Multi-Board](https://www.tindie.com/products/sometoms/flipper-zero-esp32-c5-multi-board/) | Rabbit-Labs EU | Dual-band Wi-Fi, integrated GPS and microSD logging with Marauder firmware. [Published hardware overview](https://www.cnx-software.com/2026/03/16/rabbit-labs-flipper-zero-esp32-c5-multi-board-features-cc1101-gps-and-dual-band-wi-fi-6/); current stock unverified. | $70–120 (rough estimate; accessory only) |
| Flipper Zero + [Yapper Board](https://rabbit-labs.com/product/the-rabbit-labs-yapper-board/) | Rabbit Labs | Assembled GPIO accessory with GPS and preinstalled ESP32 Wardriver firmware. | $71.39–86.36 (accessory only) |
| Flipper Zero + [AWOK Dual C5 Touch](https://lab401.com/collections/flipper-zero/products/awok-dual-touch-c5) | AWOK Dynamics / Lab401 | Dual-band Wi-Fi and BLE wardriving accessory with integrated GPS and touchscreen. | $170 (accessory only) |

## Devices no longer sold

| Device | Maker or source | Description | Estimated price (USD) |
| --- | --- | --- | --- |
| [Mini ESP32 Wardriver](https://www.tindie.com/products/cod_segfault/mini-esp32-wardriver/) | Segfault’s Workbench | Compact version of Joseph Hewitt’s Wardriver with GPS, microSD storage, and USB-C power. Sold out on Tindie since August 4, 2023. | $40–80 (rough historical estimate, not verified) |

## Related commercial hardware (assembly required)

These are exceptions to the off-the-shelf catalog, retained for reference. They are not verified ready-to-use products.

| Device | Maker or source | Description | Estimated price (USD) |
| --- | --- | --- | --- |
| [Signal Sleuth v1.1](https://463n7.io/products/signal-sleuth-pcb) | 463n7 | Modified [Joseph Hewitt Wardriver Rev3](https://wardriver.uk/) with two ESP32 modules, BW16 5 GHz support, GPS/GNSS and microSD logging. The verified vendor listing is for a bare PCB requiring additional components and assembly; a fully assembled commercial version has not been verified. | $10 PCB; $65–110 complete DIY build (estimate) |

## Original DIY wardriving projects

| Device | Maker or source | Description | Estimated price (USD) |
| --- | --- | --- | --- |
| [Wardriver Rev3](https://wardriver.uk/) | Joseph Hewitt | Dedicated ESP32-based wardriving platform with GPS, microSD logging and WiGLE-compatible exports. Original DIY project requiring assembly; not a verified off-the-shelf product. [Source code](https://github.com/JosephHewitt/wardriver_rev3). | $45–85 components (estimate; external power extra) |

## Contributing

Submit an issue or pull request describing the setup’s documented wardriving capabilities.

- For complete, commercially assembled devices, include the device name, manufacturer, and direct purchase link. For devices no longer sold, link to the original listing.
- For a Flipper Zero accessory, include a direct product link and documented Wi-Fi survey and GPS logging support.
- For a phone paired with a wardriving app, include the phone platform, app name, developer, and official download link.

Exclude standalone phone listings, bare PCBs, assembly kits, general-purpose adapters, and DIY builds from the off-the-shelf catalog; explicitly documented reference projects may appear in separate sections. Use devices lawfully and respect privacy.
