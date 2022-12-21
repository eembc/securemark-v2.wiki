# Bill of Materials

To run in Energy Mode, the following parts are required to set up the benchmark framework:

| Component | Product | Links |
| --------- | ------------------- | ---- |
| Energy Monitor (50mA max.)     | STMicro. LPM01A (v1.0.6)    | [STM](https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/stm32-nucleo-expansion-boards/x-nucleo-lpm01a.html) - [Farnell](https://www.newark.com/stmicroelectronics/x-nucleo-lpm01a/expansion-board-nucleo-32-64-144/dp/44AC3406?ost=X-NUCLEO-LPM01A&CMP=GRHS-1000962) - [Mouser](https://www.mouser.com/ProductDetail/STMicroelectronics/X-NUCLEO-LPM01A/?qs=%2Fha2pyFadugfOa1q%2FRFISd3pf2z%2FxKPjQJCUXEGZ3O92Zryk8%2FG3oQ%3D%3D) |
| Level Shifter | BSS138 x4 | [Adafruit](https://www.adafruit.com/product/757) - [Digikey](https://www.digikey.com/en/products/detail/adafruit-industries-llc/757/4990756) |
| IO Manager | Arduino UNO | [Arduino](https://store.arduino.cc/usa/arduino-uno-rev3) - [DigiKey](https://www.digikey.com/en/products/detail/arduino/A000066/2784006) |
| Breadboard | Pololu 400pt | [Pololu](https://www.pololu.com/product/351) - [Digikey](https://www.digikey.com/en/products/detail/pololu-corporation/351/11586984) |
| Hookup Wires | E-Z-Hook | [E-Z-Hook](https://e-z-hook.com/test-leads/pins-plugs-sockets/9110-square-0-025-inch-socket-with-heat-shrink-22-awg-pvc-test-lead-jumper/) - [DigiKey](https://www.digikey.com/en/products/detail/e-z-hook/9110-6-S/2603112) |
| Headers (extra tall) | Samtec Inc. | [Samtec](https://www.samtec.com/products/mtsw-110-09-s-s-330) - [DigiKey](https://www.digikey.com/en/products/detail/samtec-inc/MTSW-110-09-S-S-330/8162605) |

The firmware for the IO Manager Arduino is available from the EEMBC member area for licensees only. This can be programmed directly to the UNO using the Arduino IDE.

# Connectivity

The components are connected as follows:

![image](https://user-images.githubusercontent.com/8249735/206805104-5fd25ffa-2e4c-46d3-a1e6-e15e96dcdc1b.png)

# GUI in Energy Mode

When running the GUI in Energy Mode, remember to deselect the “Use performance-only mode…” checkbox at the top of the “Benchmark Configuration” tile. Otherwise, when initializing the GUI will search for a direct-connected DUT and fail.
When initialization completes, both the EMON and IO Manager will be mounted, and the rest of the GUI works the same way except now both power and performance data will be collected and reported.

![image](https://user-images.githubusercontent.com/8249735/206805125-dc5e5910-03ea-43ee-a0cb-bb3f21674a0e.png)

