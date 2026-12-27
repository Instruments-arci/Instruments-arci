<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="Logo Arci Engineer di samping render 3D papan router REA-RTR5G" width="100%">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <b>Bahasa Indonesia</b></p>

Saya merancang papan sirkuit untuk pemantauan dan kontrol: listrik, pendingin, shelter jaringan, penyimpanan dingin, dan peternakan. Setiap papan berawal dari mempelajari cara kerja perangkat yang sudah ada, lalu menjadi skematik, PCB, dan firmware buatan sendiri.

**Sutan Alamsyah Lindu Adjie (Adji)**, REA engineer di Yogyakarta, Indonesia. Sehari-hari saya bekerja di operasional data center dan jaringan, dan beberapa papan ini berangkat dari pekerjaan itu.

## Rancangan PCB

> [!NOTE]
> Gambar adalah layout KiCad dan render 3D, bukan foto. Kecuali disebutkan lain, PCB sudah selesai dirancang dan lolos pemeriksaan aturan, tetapi belum dirakit atau diuji.

### ARCI Axion

<a href="assets/boards/arci-axion.jpg"><img src="assets/boards/arci-axion.jpg" alt="ARCI Axion" width="100%"></a>

Papan mikrokontroler 21 × 37 mm dengan FPGA di samping prosesor, sehingga sinyal yang butuh waktu presisi tetap berjalan apa pun yang dikerjakan CPU. Luasnya sekitar 27% lebih kecil dari Raspberry Pi Pico 2 dan cukup diprogram lewat satu kabel USB-C.

| | |
| --- | --- |
| **Prosesor** | RP2354A, dua Cortex-M33 atau dua RISC-V, 150 MHz |
| **FPGA** | iCE40UP5K, 5.280 LUT, dimuat oleh prosesor |
| **Memori** | SRAM 520 KB + PSRAM 8 MB |
| **PCB** | 4 layer, 57 komponen di dua sisi |
| **Pemeriksaan** | ERC 0 kesalahan, DRC 0 pelanggaran jarak dan lubang |

<details>
<summary>Depan, belakang, dan papan kosong</summary>
<br>

<a href="assets/boards/arci-axion-layout.jpg"><img src="assets/boards/arci-axion-layout.jpg" alt="ARCI Axion: Depan, belakang, dan papan kosong" width="100%"></a>

</details>

<details>
<summary>Skematik</summary>
<br>

<a href="assets/boards/arci-axion-schematic.jpg"><img src="assets/boards/arci-axion-schematic.jpg" alt="ARCI Axion: Skematik" width="100%"></a>

</details>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/boards/archi-cold-cc-210.jpg"><img src="assets/boards/archi-cold-cc-210.jpg" alt="Archi Cold CC-210" width="100%"></a>
      <h4>Archi Cold CC-210</h4>
      Pemantau freezer dan chiller untuk usaha makanan. Membaca tiga probe suhu, dua pintu, dan arus kompresor, serta tetap memberi alarm dari baterai saat listrik padam.<br><br>
      <em>ESP32-C3 · 100 × 70 mm · 2 layer · Rev A</em>
    </td>
    <td width="50%" valign="top">
      <a href="assets/boards/fieldline-pm3-150.jpg"><img src="assets/boards/fieldline-pm3-150.jpg" alt="Fieldline PM3-150" width="100%"></a>
      <h4>Fieldline PM3-150</h4>
      Pemantau listrik 3 fasa sampai 150 A per fasa, dengan jarak minimal 8 mm antara sisi mains dan tegangan rendah. Firmware berhasil dikompilasi; hardware belum diuji.<br><br>
      <em>ESP32-C3 · 100 × 100 mm · 2 layer · Rev B</em><br><br>
      <a href="https://github.com/AdjiAdja/ADJI-3phase-monitor">Buka repository</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/boards/cryolink-cl-110.jpg"><img src="assets/boards/cryolink-cl-110.jpg" alt="CryoLink CL-110 SENTRY" width="100%"></a>
      <h4>CryoLink CL-110 SENTRY</h4>
      Pengendali AC per ruangan. Enam LED inframerah menjangkau tiga arah, dan klem arus opsional memastikan AC benar-benar menyala.<br><br>
      <em>ESP32-C3 · 62 × 68 mm · 2 layer · Rev F</em>
    </td>
    <td width="50%" valign="top">
      <a href="assets/boards/arguard-sv-100.jpg"><img src="assets/boards/arguard-sv-100.jpg" alt="ARGUARD SV-100" width="100%"></a>
      <h4>ARGUARD SV-100</h4>
      Papan kamera dan sensor untuk shelter jaringan. Prosesor kedua mengawasi kamera serta melaporkan pintu, gerak, dan suhu ke router Teltonika.<br><br>
      <em>ESP32-CAM + ESP32-C3 · 100 × 100 mm · 2 layer · Rev B</em>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/boards/rectra-rg.jpg"><img src="assets/boards/rectra-rg.jpg" alt="RECTRA RG-310 dan RG-110C" width="100%"></a>
      <h4>RECTRA RG-310 dan RG-110C</h4>
      Gateway yang membaca rectifier telekomunikasi lewat RS-485 dan mengirim datanya ke MQTT. RG-310 mengambil daya dari bus 48 V melalui catu terisolasi.<br><br>
      <em>ESP32 / ESP32-C3 · 118 × 78 dan 74 × 62 mm · 2 layer · Rev A</em>
    </td>
    <td width="50%" valign="top">
      <a href="assets/boards/grizzly-aqua.jpg"><img src="assets/boards/grizzly-aqua.jpg" alt="Grizzly Aqua dan Grizzly Coop" width="100%"></a>
      <h4>Grizzly Aqua dan Grizzly Coop</h4>
      Kontroler untuk kolam ikan air tawar dan kandang ayam. Sensor air atau udara, empat atau enam relay, dan baterai cadangan di satu platform yang sama.<br><br>
      <em>ESP32-S3 · 160 × 110 mm · 2 layer · Rev B</em>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/boards/arci-hx-100.jpg"><img src="assets/boards/arci-hx-100.jpg" alt="ARCI HX-100" width="100%"></a>
      <h4>ARCI HX-100</h4>
      Konsol genggam dengan layar 2,8 inci, dua stik analog, dan 15 tombol. Memainkan dua game bawaan atau streaming dari PC.<br><br>
      <em>ESP32-S3 · 173 × 84 mm · 2 layer · Rev C</em>
    </td>
    <td width="50%" valign="top">
      <a href="assets/boards/rea-rtr5g.jpg"><img src="assets/boards/rea-rtr5g.jpg" alt="REA-RTR5G" width="100%"></a>
      <h4>REA-RTR5G</h4>
      Router gigabit lima port dengan slot WiFi dan LTE, dirancang untuk OpenWrt. Skematik lolos ERC; layout jalur kecepatan tinggi masih draft.<br><br>
      <em>MT7621A · 186 × 130 mm · draft Rev A</em>
    </td>
  </tr>
</table>

### Archi OPTICA

<a href="assets/boards/archi-optica.jpg"><img src="assets/boards/archi-optica.jpg" alt="PCB Archi OPTICA, depan dan belakang" width="100%"></a>

Kamera saku pada papan empat layer 68 × 18 mm: ESP32-S3, konektor kamera 24 pin, microSD, dan pengisian USB-C. Layout lolos DRC; firmware belum dimulai.

<details>
<summary>Layout lainnya</summary>
<br>

**Archi Cold, depan**

<a href="assets/boards/archi-cold-top.jpg"><img src="assets/boards/archi-cold-top.jpg" alt="Archi Cold, depan" width="100%"></a>

**Archi Cold, belakang**

<a href="assets/boards/archi-cold-bottom.jpg"><img src="assets/boards/archi-cold-bottom.jpg" alt="Archi Cold, belakang" width="100%"></a>

**CryoLink CL-110, kedua sisi**

<a href="assets/boards/cryolink-cl-110-layout.jpg"><img src="assets/boards/cryolink-cl-110-layout.jpg" alt="CryoLink CL-110, kedua sisi" width="100%"></a>

**ARCI HX-100, belakang**

<a href="assets/boards/arci-hx-100-bottom.jpg"><img src="assets/boards/arci-hx-100-bottom.jpg" alt="ARCI HX-100, belakang" width="100%"></a>

**Grizzly Coop, depan**

<a href="assets/boards/grizzly-coop.jpg"><img src="assets/boards/grizzly-coop.jpg" alt="Grizzly Coop, depan" width="100%"></a>

</details>

## Cara kerja saya: REA

REA adalah singkatan dari *Reverse Engineering Anything*. Yang saya ambil adalah prinsipnya, bukan skematik, layout, atau firmware milik orang lain.

1. **Pelajari.** Bandingkan perangkat di pasaran dari spesifikasi publik, lalu catat kelebihan dan kekurangannya.
2. **Tetapkan.** Tulis kebutuhan, batasan, dan kriteria lulus sebelum mulai menggambar.
3. **Rancang.** Buat skematik dan PCB sendiri di KiCad, sesuai kemampuan pabrik yang dipilih.
4. **Periksa.** Jalankan ERC dan DRC, cocokkan PCB dengan netlist skematik, lalu cetak layout 1:1 untuk mencoba komponen asli.
5. **Nyalakan.** Beri daya bertahap dengan batas arus, dan catat apa yang sudah dan belum diuji.

## Alat

| | |
| --- | --- |
| **Hardware** | KiCad, EasyEDA, keluarga ESP32, RP2354, FPGA iCE40, RS-485 / Modbus RTU |
| **Firmware** | C++ (Arduino, PlatformIO), MicroPython, Verilog |
| **Data** | MQTT, Node-RED, InfluxDB, Grafana, bot Telegram |
| **Infrastruktur** | Linux, Docker, Ansible, MikroTik, Cisco |

## Kode yang bisa dibaca sekarang

| Repository | Isi |
| --- | --- |
| [ADJI-3phase-monitor](https://github.com/AdjiAdja/ADJI-3phase-monitor) | Fieldline PM3-150: file KiCad, firmware, paket fabrikasi, dan prosedur uji |
| [IOT-NodeMCU-Temperature-Humidity-](https://github.com/AdjiAdja/IOT-NodeMCU-Temperature-Humidity-) | Suhu dan kelembapan rack server dengan MQTT dan alarm Telegram |
| [ESP32-Lora-Agri-Multinode](https://github.com/AdjiAdja/ESP32-Lora-Agri-Multinode) | Node sensor LoRa untuk pemantauan pertanian jarak jauh |
| [ESP32-C3-Tactical-Arcade-Game](https://github.com/AdjiAdja/ESP32-C3-Tactical-Arcade-Game) | Game labirin 3D kecil di ESP32-C3 dan OLED 0,96 inci |

## Kontak

Punya perangkat yang perlu dipantau atau papan yang perlu dirancang? Hubungi saya.

[Email](mailto:arcenixtermux@gmail.com) · [LinkedIn](https://linkedin.com/in/sutan-alamsyah-lindu-adjie) · [GitHub](https://github.com/AdjiAdja)
