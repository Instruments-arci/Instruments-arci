<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="Arci Engineer logo next to a 3D render of the REA-RTR5G router board" width="100%">
  </picture>
</p>

<p align="center"><b>English</b> · <a href="README.id.md">Bahasa Indonesia</a></p>

I design circuit boards for monitoring and control: power, cooling, network shelters, cold storage and farms. Each one starts by studying how existing devices work, then becomes my own schematic, PCB and firmware.

**Sutan Alamsyah Lindu Adjie (Adji)**, REA engineer in Yogyakarta, Indonesia. By day I work in data center and network operations, and several of these boards grew out of that work.

## Boards

> [!NOTE]
> Images are KiCad layouts and 3D renders, not photos. Unless a board says otherwise, the PCB is designed and rule-checked but not yet assembled or tested.

### ARCI Axion

<a href="assets/boards/arci-axion.jpg"><img src="assets/boards/arci-axion.jpg" alt="ARCI Axion" width="100%"></a>

A 21 × 37 mm microcontroller board that puts an FPGA beside the processor, so timing-critical signals keep running whatever the CPU is doing. It is about 27% smaller than a Raspberry Pi Pico 2 and programs over one USB-C cable.

| | |
| --- | --- |
| **Processor** | RP2354A, dual Cortex-M33 or dual RISC-V, 150 MHz |
| **FPGA** | iCE40UP5K, 5,280 LUTs, loaded by the processor |
| **Memory** | 520 KB SRAM + 8 MB PSRAM |
| **PCB** | 4 layers, 57 parts on two sides |
| **Checks** | ERC 0 errors, DRC 0 clearance or drill violations |

<details>
<summary>Front, back and bare board</summary>
<br>

<a href="assets/boards/arci-axion-layout.jpg"><img src="assets/boards/arci-axion-layout.jpg" alt="ARCI Axion: Front, back and bare board" width="100%"></a>

</details>

<details>
<summary>Schematic</summary>
<br>

<a href="assets/boards/arci-axion-schematic.jpg"><img src="assets/boards/arci-axion-schematic.jpg" alt="ARCI Axion: Schematic" width="100%"></a>

</details>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/boards/archi-cold-cc-210.jpg"><img src="assets/boards/archi-cold-cc-210.jpg" alt="Archi Cold CC-210" width="100%"></a>
      <h4>Archi Cold CC-210</h4>
      Freezer and chiller monitor for food businesses. Reads three temperature probes, two doors and compressor current, and keeps alarming on battery when the mains fails.<br><br>
      <em>ESP32-C3 · 100 × 70 mm · 2 layers · Rev A</em>
    </td>
    <td width="50%" valign="top">
      <a href="assets/boards/fieldline-pm3-150.jpg"><img src="assets/boards/fieldline-pm3-150.jpg" alt="Fieldline PM3-150" width="100%"></a>
      <h4>Fieldline PM3-150</h4>
      Three-phase power monitor up to 150 A per phase, with at least 8 mm between mains and low voltage. Firmware compiles; hardware is untested.<br><br>
      <em>ESP32-C3 · 100 × 100 mm · 2 layers · Rev B</em><br><br>
      <a href="https://github.com/AdjiAdja/ADJI-3phase-monitor">Open the repository</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/boards/cryolink-cl-110.jpg"><img src="assets/boards/cryolink-cl-110.jpg" alt="CryoLink CL-110 SENTRY" width="100%"></a>
      <h4>CryoLink CL-110 SENTRY</h4>
      Room controller for air conditioners. Six infrared LEDs cover three directions, and an optional current clamp confirms that the unit really switched on.<br><br>
      <em>ESP32-C3 · 62 × 68 mm · 2 layers · Rev F</em>
    </td>
    <td width="50%" valign="top">
      <a href="assets/boards/arguard-sv-100.jpg"><img src="assets/boards/arguard-sv-100.jpg" alt="ARGUARD SV-100" width="100%"></a>
      <h4>ARGUARD SV-100</h4>
      Camera and sensor board for network shelters. A second processor supervises the camera and reports door, motion and temperature to a Teltonika router.<br><br>
      <em>ESP32-CAM + ESP32-C3 · 100 × 100 mm · 2 layers · Rev B</em>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/boards/rectra-rg.jpg"><img src="assets/boards/rectra-rg.jpg" alt="RECTRA RG-310 and RG-110C" width="100%"></a>
      <h4>RECTRA RG-310 and RG-110C</h4>
      Gateways that read telecom rectifiers over RS-485 and publish to MQTT. The RG-310 runs from the 48 V bus through an isolated supply.<br><br>
      <em>ESP32 / ESP32-C3 · 118 × 78 and 74 × 62 mm · 2 layers · Rev A</em>
    </td>
    <td width="50%" valign="top">
      <a href="assets/boards/grizzly-aqua.jpg"><img src="assets/boards/grizzly-aqua.jpg" alt="Grizzly Aqua and Grizzly Coop" width="100%"></a>
      <h4>Grizzly Aqua and Grizzly Coop</h4>
      Farm controllers for freshwater ponds and poultry houses. Water or air sensors, four or six relays, and battery backup on one shared platform.<br><br>
      <em>ESP32-S3 · 160 × 110 mm · 2 layers · Rev B</em>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/boards/arci-hx-100.jpg"><img src="assets/boards/arci-hx-100.jpg" alt="ARCI HX-100" width="100%"></a>
      <h4>ARCI HX-100</h4>
      Handheld console with a 2.8" display, two analog sticks and 15 buttons. Plays two built-in games or streams from a PC.<br><br>
      <em>ESP32-S3 · 173 × 84 mm · 2 layers · Rev C</em>
    </td>
    <td width="50%" valign="top">
      <a href="assets/boards/rea-rtr5g.jpg"><img src="assets/boards/rea-rtr5g.jpg" alt="REA-RTR5G" width="100%"></a>
      <h4>REA-RTR5G</h4>
      Gigabit router with five ports, WiFi and LTE slots, designed for OpenWrt. The schematic passes ERC; the high-speed layout is still a draft.<br><br>
      <em>MT7621A · 186 × 130 mm · Rev A draft</em>
    </td>
  </tr>
</table>

### Archi OPTICA

<a href="assets/boards/archi-optica.jpg"><img src="assets/boards/archi-optica.jpg" alt="Archi OPTICA PCB, front and back" width="100%"></a>

Pocket camera on a 68 × 18 mm four-layer board: ESP32-S3, 24-pin camera connector, microSD and USB-C charging. Layout passes DRC; firmware has not started.

<details>
<summary>More layouts</summary>
<br>

**Archi Cold, front**

<a href="assets/boards/archi-cold-top.jpg"><img src="assets/boards/archi-cold-top.jpg" alt="Archi Cold, front" width="100%"></a>

**Archi Cold, back**

<a href="assets/boards/archi-cold-bottom.jpg"><img src="assets/boards/archi-cold-bottom.jpg" alt="Archi Cold, back" width="100%"></a>

**CryoLink CL-110, both sides**

<a href="assets/boards/cryolink-cl-110-layout.jpg"><img src="assets/boards/cryolink-cl-110-layout.jpg" alt="CryoLink CL-110, both sides" width="100%"></a>

**ARCI HX-100, back**

<a href="assets/boards/arci-hx-100-bottom.jpg"><img src="assets/boards/arci-hx-100-bottom.jpg" alt="ARCI HX-100, back" width="100%"></a>

**Grizzly Coop, front**

<a href="assets/boards/grizzly-coop.jpg"><img src="assets/boards/grizzly-coop.jpg" alt="Grizzly Coop, front" width="100%"></a>

</details>

## How I work: REA

REA stands for *Reverse Engineering Anything*. I borrow principles, never someone else's schematic, layout or firmware.

1. **Study.** Compare devices on the market from public specifications and list what they do well and where they fall short.
2. **Specify.** Write the requirements, limits and pass criteria before drawing anything.
3. **Design.** Draw my own schematic and PCB in KiCad, sized to what the chosen factory can make.
4. **Verify.** Run ERC and DRC, compare the PCB with the schematic netlist, then print the layout 1:1 to test-fit real parts.
5. **Bring up.** Power each board in stages with a current limit, and write down what was and was not tested.

## Tools

| | |
| --- | --- |
| **Hardware** | KiCad, EasyEDA, ESP32 family, RP2354, iCE40 FPGA, RS-485 / Modbus RTU |
| **Firmware** | C++ (Arduino, PlatformIO), MicroPython, Verilog |
| **Data** | MQTT, Node-RED, InfluxDB, Grafana, Telegram bots |
| **Infrastructure** | Linux, Docker, Ansible, MikroTik, Cisco |

## Code you can read now

| Repository | What is inside |
| --- | --- |
| [ADJI-3phase-monitor](https://github.com/AdjiAdja/ADJI-3phase-monitor) | Fieldline PM3-150: KiCad files, firmware, fabrication package and test procedure |
| [IOT-NodeMCU-Temperature-Humidity-](https://github.com/AdjiAdja/IOT-NodeMCU-Temperature-Humidity-) | Server rack temperature and humidity with MQTT and Telegram alerts |
| [ESP32-Lora-Agri-Multinode](https://github.com/AdjiAdja/ESP32-Lora-Agri-Multinode) | LoRa sensor nodes for remote farm monitoring |
| [ESP32-C3-Tactical-Arcade-Game](https://github.com/AdjiAdja/ESP32-C3-Tactical-Arcade-Game) | A small 3D maze shooter on an ESP32-C3 and a 0.96" OLED |

## Contact

Have a device to monitor or a board to design? Write to me.

[Email](mailto:arcenixtermux@gmail.com) · [LinkedIn](https://linkedin.com/in/sutan-alamsyah-lindu-adjie) · [GitHub](https://github.com/AdjiAdja)
