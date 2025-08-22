# Lab6_2_ผลการทดลอง

### ทดสอบ Build และ Run (ครั้งที่ 1)
```bash
# Build project
idf.py build

# รันด้วย QEMU
idf.py qemu

# กด Ctrl+z เพื่อออกจาก monitor
```
```bash
Adding SPI flash device
ets Jul 29 2019 12:21:46

rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0030,len:6372
load:0x40078000,len:15928
load:0x40080400,len:3880
entry 0x40080638
I (1228) boot: ESP-IDF v6.0-dev-1002-gbfe5caf58f 2nd stage bootloader
I (1231) boot: compile time Aug 22 2025 21:02:58
I (1231) boot: Multicore bootloader
I (1884) boot: chip revision: v3.0
I (1887) boot.esp32: SPI Speed      : 40MHz
I (1888) boot.esp32: SPI Mode       : DIO
I (1890) boot.esp32: SPI Flash Size : 2MB
I (1976) boot: Enabling RNG early entropy source...
I (2052) boot: Partition Table:
I (2052) boot: ## Label            Usage          Type ST Offset   Length
I (2053) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (2055) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (2056) boot:  2 factory          factory app      00 00 00010000 00100000
I (2134) boot: End of partition table
I (2737) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09634h ( 38452) map
I (3041) esp_image: segment 1: paddr=0001965c vaddr=3ff80000 size=00024h (    36) load
I (3382) esp_image: segment 2: paddr=00019688 vaddr=3ffb0000 size=025e0h (  9696) load
I (3694) esp_image: segment 3: paddr=0001bc70 vaddr=40080000 size=043a8h ( 17320) load
I (3998) esp_image: segment 4: paddr=00020020 vaddr=400d0020 size=0f0ach ( 61612) map
I (4309) esp_image: segment 5: paddr=0002f0d4 vaddr=400843a8 size=08c58h ( 35928) load
I (5165) boot: Loaded app from partition at offset 0x10000
I (5166) boot: Disabling RNG early entropy source...
I (5258) cpu_start: Multicore app
I (9945) cpu_start: Pro cpu start user code
I (9947) cpu_start: cpu freq: 160000000 Hz
I (9948) app_init: Application information:
I (9951) app_init: Project name:     lab6_2_multiple_files
I (9955) app_init: App version:      1
I (9956) app_init: Compile time:     Aug 22 2025 21:02:23
I (9956) app_init: ELF file SHA256:  b798bc871...
I (9957) app_init: ESP-IDF:          v6.0-dev-1002-gbfe5caf58f
I (9958) efuse_init: Min chip rev:     v0.0
I (9958) efuse_init: Max chip rev:     v3.99
I (9959) efuse_init: Chip rev:         v3.0
I (9961) heap_init: Initializing. RAM available for dynamic allocation:
I (9962) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (9963) heap_init: At 3FFB2EA8 len 0002D158 (180 KiB): DRAM
I (9964) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (9965) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (9966) heap_init: At 4008D000 len 00013000 (76 KiB): IRAM
I (10040) spi_flash: detected chip: winbond
I (10051) spi_flash: flash io: dio
I (10069) main_task: Started on CPU0
I (10079) main_task: Calling app_main()
I (10079) MAIN: 🚀 Lab 6.2: Multiple Source Files Demo
I (10079) MAIN: 📍 Main function from file: ./main/lab6_2_multiple_files.c, line: 13
I (10079) MAIN: ESP-IDF Version: v6.0-dev-1002-gbfe5caf58f
I (10079) SENSOR: 🔧 Sensor initialized from file: ./main/sensor.c, line: 12
I (10089) SENSOR: 📡 Sensor module ready for operation
I (10089) MAIN: === Loop 0 ===
I (10089) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (10089) SENSOR: 🌡️  Temperature: 29.3°C
I (10099) SENSOR: 💧 Humidity: 99.7%
I (12099) MAIN: === Loop 1 ===
I (12099) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (12099) SENSOR: 🌡️  Temperature: 31.6°C
I (12099) SENSOR: 💧 Humidity: 81.3%
I (14099) MAIN: === Loop 2 ===
I (14099) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (14099) SENSOR: 🌡️  Temperature: 34.7°C
I (14099) SENSOR: 💧 Humidity: 74.6%
I (14099) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (14099) SENSOR: 📈 All sensors operating normally
I (16099) MAIN: === Loop 3 ===
I (16099) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (16099) SENSOR: 🌡️  Temperature: 33.7°C
I (16099) SENSOR: 💧 Humidity: 75.2%
I (18099) MAIN: === Loop 4 ===
I (18099) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (18099) SENSOR: 🌡️  Temperature: 32.0°C
I (18099) SENSOR: 💧 Humidity: 73.6%
I (20099) MAIN: === Loop 5 ===
I (20099) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (20099) SENSOR: 🌡️  Temperature: 28.6°C
I (20099) SENSOR: 💧 Humidity: 62.8%
I (20099) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (20099) SENSOR: 📈 All sensors operating normally
I (22099) MAIN: === Loop 6 ===
I (22099) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (22099) SENSOR: 🌡️  Temperature: 34.3°C
I (22099) SENSOR: 💧 Humidity: 70.0%
I (24099) MAIN: === Loop 7 ===
I (24099) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (24099) SENSOR: 🌡️  Temperature: 27.4°C
I (24099) SENSOR: 💧 Humidity: 96.4%
```
### ทดสอบ Build และ Run (ครั้งที่ 2)
```bash
# Build project อีกครั้ง
idf.py build

# รันด้วย QEMU
idf.py qemu

# สังเกตว่าทั้ง sensor และ display ทำงาน
# กด Ctrl+z เพื่อออกจาก monitor
```

```bash
Adding SPI flash device
ets Jul 29 2019 12:21:46

rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0030,len:6372
load:0x40078000,len:15928
load:0x40080400,len:3880
entry 0x40080638
I (1112) boot: ESP-IDF v6.0-dev-1002-gbfe5caf58f 2nd stage bootloader
I (1114) boot: compile time Aug 22 2025 21:50:10
I (1115) boot: Multicore bootloader
I (1674) boot: chip revision: v3.0
I (1676) boot.esp32: SPI Speed      : 40MHz
I (1677) boot.esp32: SPI Mode       : DIO
I (1677) boot.esp32: SPI Flash Size : 2MB
I (1746) boot: Enabling RNG early entropy source...
I (1818) boot: Partition Table:
I (1818) boot: ## Label            Usage          Type ST Offset   Length
I (1819) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (1821) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (1822) boot:  2 factory          factory app      00 00 00010000 00100000
I (1886) boot: End of partition table
I (2428) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09824h ( 38948) map
I (2696) esp_image: segment 1: paddr=0001984c vaddr=3ff80000 size=00024h (    36) load
I (2946) esp_image: segment 2: paddr=00019878 vaddr=3ffb0000 size=025e0h (  9696) load
I (3192) esp_image: segment 3: paddr=0001be60 vaddr=40080000 size=041b8h ( 16824) load
I (3447) esp_image: segment 4: paddr=00020020 vaddr=400d0020 size=0f230h ( 62000) map
I (3748) esp_image: segment 5: paddr=0002f258 vaddr=400841b8 size=08e48h ( 36424) load
I (4642) boot: Loaded app from partition at offset 0x10000
I (4643) boot: Disabling RNG early entropy source...
I (4724) cpu_start: Multicore app
I (8931) cpu_start: Pro cpu start user code
I (8933) cpu_start: cpu freq: 160000000 Hz
I (8935) app_init: Application information:
I (8935) app_init: Project name:     lab6_2_multiple_files
I (8936) app_init: App version:      1
I (8937) app_init: Compile time:     Aug 22 2025 21:49:57
I (8938) app_init: ELF file SHA256:  8d88f2792...
I (8939) app_init: ESP-IDF:          v6.0-dev-1002-gbfe5caf58f
I (8940) efuse_init: Min chip rev:     v0.0
I (8940) efuse_init: Max chip rev:     v3.99
I (8941) efuse_init: Chip rev:         v3.0
I (8943) heap_init: Initializing. RAM available for dynamic allocation:
I (8944) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (8946) heap_init: At 3FFB2EA8 len 0002D158 (180 KiB): DRAM
I (8947) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (8949) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (8950) heap_init: At 4008D000 len 00013000 (76 KiB): IRAM
I (9011) spi_flash: detected chip: winbond
I (9018) spi_flash: flash io: dio
I (9034) main_task: Started on CPU0
I (9044) main_task: Calling app_main()
I (9044) MAIN: 🚀 Lab 6.2: Multiple Source Files Demo
I (9044) MAIN: 📍 Main function from file: ./main/lab6_2_multiple_files.c, line: 14
I (9044) MAIN: ESP-IDF Version: v6.0-dev-1002-gbfe5caf58f
I (9054) SENSOR: 🔧 Sensor initialized from file: ./main/sensor.c, line: 12
I (9054) SENSOR: 📡 Sensor module ready for operation
I (9054) DISPLAY: 🖥️  Display initialized from file: ./main/display.c, line: 9
I (9054) DISPLAY: 💡 Display module ready
I (9054) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (9054) DISPLAY: 📺 Message: System Starting...
I (9054) MAIN: === Loop 0 ===
I (9054) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (9054) DISPLAY: ✨ Display ready for new content
I (9064) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (9064) SENSOR: 🌡️  Temperature: 26.8°C
I (9074) SENSOR: 💧 Humidity: 63.0%
I (9074) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (9074) DISPLAY: 📈 Value 1: 26.50
I (9074) DISPLAY: 📉 Value 2: 61.00
I (11074) MAIN: === Loop 1 ===
I (11074) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (11074) DISPLAY: ✨ Display ready for new content
I (11074) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (11074) SENSOR: 🌡️  Temperature: 33.6°C
I (11074) SENSOR: 💧 Humidity: 75.2%
I (11074) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (11074) DISPLAY: 📈 Value 1: 27.50
I (11074) DISPLAY: 📉 Value 2: 62.00
I (13074) MAIN: === Loop 2 ===
I (13074) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (13074) DISPLAY: ✨ Display ready for new content
I (13074) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (13074) SENSOR: 🌡️  Temperature: 35.3°C
I (13074) SENSOR: 💧 Humidity: 96.8%
I (13074) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (13074) DISPLAY: 📈 Value 1: 28.50
I (13074) DISPLAY: 📉 Value 2: 63.00
I (13074) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (13074) SENSOR: 📈 All sensors operating normally
I (13084) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (13084) DISPLAY: 📺 Message: Status Check Complete
I (15084) MAIN: === Loop 3 ===
I (15084) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (15084) DISPLAY: ✨ Display ready for new content
I (15084) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (15084) SENSOR: 🌡️  Temperature: 34.0°C
I (15084) SENSOR: 💧 Humidity: 72.7%
I (15084) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (15084) DISPLAY: 📈 Value 1: 29.50
I (15084) DISPLAY: 📉 Value 2: 64.00
I (17094) MAIN: === Loop 4 ===
I (17094) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (17094) DISPLAY: ✨ Display ready for new content
I (17094) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (17094) SENSOR: 🌡️  Temperature: 29.2°C
I (17094) SENSOR: 💧 Humidity: 94.6%
I (17094) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (17094) DISPLAY: 📈 Value 1: 30.50
I (17094) DISPLAY: 📉 Value 2: 65.00
I (19094) MAIN: === Loop 5 ===
I (19094) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (19094) DISPLAY: ✨ Display ready for new content
I (19094) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (19094) SENSOR: 🌡️  Temperature: 35.0°C
I (19094) SENSOR: 💧 Humidity: 89.4%
I (19094) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (19104) DISPLAY: 📈 Value 1: 31.50
I (19104) DISPLAY: 📉 Value 2: 66.00
I (19104) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (19104) SENSOR: 📈 All sensors operating normally
I (19104) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (19104) DISPLAY: 📺 Message: Status Check Complete
I (21104) MAIN: === Loop 6 ===
I (21104) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (21104) DISPLAY: ✨ Display ready for new content
I (21104) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (21104) SENSOR: 🌡️  Temperature: 31.0°C
I (21104) SENSOR: 💧 Humidity: 68.4%
I (21104) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (21104) DISPLAY: 📈 Value 1: 32.50
I (21104) DISPLAY: 📉 Value 2: 67.00
I (23104) MAIN: === Loop 7 ===
I (23104) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (23104) DISPLAY: ✨ Display ready for new content
I (23104) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (23104) SENSOR: 🌡️  Temperature: 34.5°C
I (23104) SENSOR: 💧 Humidity: 94.9%
I (23104) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (23104) DISPLAY: 📈 Value 1: 33.50
I (23104) DISPLAY: 📉 Value 2: 68.00
```

# ทดสอบ Build และ Run ขั้นสุดท้าย
```bash
# Build project ขั้นสุดท้าย
idf.py build

# ตรวจสอบขนาด binary
idf.py size

# รันด้วย QEMU
idf.py qemu

# สังเกตการทำงานของทั้ง 4 modules:
# - Main (วนลูปหลัก)
# - Sensor (อ่านข้อมูล)
# - Display (แสดงผล)
# - LED (กะพริบทุก 3 วินาที)

# กด Ctrl+z เพื่อออกจาก monitor
```
### idf.py size
```bash
                             Memory Type Usage Summary                              
┏━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Memory Type/Section   ┃ Used [bytes] ┃ Used [%] ┃ Remain [bytes] ┃ Total [bytes] ┃
┡━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ Flash Code            │        62434 │          │                │               │
│    .text              │        62434 │          │                │               │
│ IRAM                  │        53247 │    40.62 │          77825 │        131072 │
│    .text              │        52219 │    39.84 │                │               │
│    .vectors           │         1028 │     0.78 │                │               │
│ Flash Data            │        39460 │          │                │               │
│    .rodata            │        39204 │          │                │               │
│    .appdesc           │          256 │          │                │               │
│ DRAM                  │        11952 │     6.61 │         168784 │        180736 │
│    .data              │         9696 │     5.36 │                │               │
│    .bss               │         2256 │     1.25 │                │               │
│ RTC FAST              │           36 │     0.44 │           8156 │          8192 │
│    .force_fast        │           36 │     0.44 │                │               │
│ RTC SLOW              │           24 │     0.29 │           8168 │          8192 │
│    .rtc_slow_reserved │           24 │     0.29 │                │               │
└───────────────────────┴──────────────┴──────────┴────────────────┴───────────────┘
```
### idf.py qemu
```bash
Adding SPI flash device
ets Jul 29 2019 12:21:46

rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0030,len:6372
load:0x40078000,len:15928
load:0x40080400,len:3880
entry 0x40080638
I (1108) boot: ESP-IDF v6.0-dev-1002-gbfe5caf58f 2nd stage bootloader
I (1110) boot: compile time Aug 22 2025 21:50:10
I (1111) boot: Multicore bootloader
I (1660) boot: chip revision: v3.0
I (1663) boot.esp32: SPI Speed      : 40MHz
I (1663) boot.esp32: SPI Mode       : DIO
I (1664) boot.esp32: SPI Flash Size : 2MB
I (1735) boot: Enabling RNG early entropy source...
I (1807) boot: Partition Table:
I (1807) boot: ## Label            Usage          Type ST Offset   Length
I (1808) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (1810) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (1810) boot:  2 factory          factory app      00 00 00010000 00100000
I (1883) boot: End of partition table
I (2408) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09a24h ( 39460) map
I (2666) esp_image: segment 1: paddr=00019a4c vaddr=3ff80000 size=00024h (    36) load
I (2918) esp_image: segment 2: paddr=00019a78 vaddr=3ffb0000 size=025e0h (  9696) load
I (3175) esp_image: segment 3: paddr=0001c060 vaddr=40080000 size=03fb8h ( 16312) load
I (3433) esp_image: segment 4: paddr=00020020 vaddr=400d0020 size=0f3e4h ( 62436) map
I (3696) esp_image: segment 5: paddr=0002f40c vaddr=40083fb8 size=09048h ( 36936) load
I (4529) boot: Loaded app from partition at offset 0x10000
I (4529) boot: Disabling RNG early entropy source...
I (4614) cpu_start: Multicore app
I (8713) cpu_start: Pro cpu start user code
I (8714) cpu_start: cpu freq: 160000000 Hz
I (8715) app_init: Application information:
I (8716) app_init: Project name:     lab6_2_multiple_files
I (8717) app_init: App version:      1
I (8719) app_init: Compile time:     Aug 22 2025 21:49:57
I (8721) app_init: ELF file SHA256:  3f50dd557...
I (8721) app_init: ESP-IDF:          v6.0-dev-1002-gbfe5caf58f
I (8723) efuse_init: Min chip rev:     v0.0
I (8724) efuse_init: Max chip rev:     v3.99
I (8724) efuse_init: Chip rev:         v3.0
I (8726) heap_init: Initializing. RAM available for dynamic allocation:
I (8728) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (8729) heap_init: At 3FFB2EB0 len 0002D150 (180 KiB): DRAM
I (8730) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (8730) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (8731) heap_init: At 4008D000 len 00013000 (76 KiB): IRAM
I (8793) spi_flash: detected chip: winbond
I (8808) spi_flash: flash io: dio
I (8821) main_task: Started on CPU0
I (8831) main_task: Calling app_main()
I (8831) MAIN: 🚀 Lab 6.2: Multiple Source Files Demo
I (8831) MAIN: 📍 Main function from file: ./main/lab6_2_multiple_files.c, line: 15
I (8831) MAIN: ESP-IDF Version: v6.0-dev-1002-gbfe5caf58f
I (8831) SENSOR: 🔧 Sensor initialized from file: ./main/sensor.c, line: 12
I (8841) SENSOR: 📡 Sensor module ready for operation
I (8841) DISPLAY: 🖥️  Display initialized from file: ./main/display.c, line: 9
I (8841) DISPLAY: 💡 Display module ready
I (8841) LED: 💡 LED initialized from file: ./main/led.c, line: 12
I (8841) LED: 🔧 LED module ready
I (8841) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (8841) DISPLAY: 📺 Message: System Starting...
I (8841) LED: 🚀 Starting LED blink task from file: ./main/led.c, line: 59
I (8851) LED: ✨ LED blink task started from file: ./main/led.c, line: 49
I (8851) LED: ✅ LED ON from file: ./main/led.c, line: 20
I (8851) LED: 🟢 LED is now ON
I (8851) LED: 🔄 LED toggled from file: ./main/led.c, line: 38
I (8851) MAIN: === Loop 0 ===
I (8851) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (8851) DISPLAY: ✨ Display ready for new content
I (8851) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (8861) SENSOR: 🌡️  Temperature: 27.5°C
I (8861) SENSOR: 💧 Humidity: 66.6%
I (8861) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (8871) DISPLAY: 📈 Value 1: 26.50
I (8871) DISPLAY: 📉 Value 2: 61.00
I (8871) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (8871) DISPLAY: 📺 Message: LED Status: ON
I (10871) MAIN: === Loop 1 ===
I (10871) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (10871) DISPLAY: ✨ Display ready for new content
I (10871) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (10871) SENSOR: 🌡️  Temperature: 26.4°C
I (10871) SENSOR: 💧 Humidity: 87.4%
I (10871) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (10871) DISPLAY: 📈 Value 1: 27.50
I (10871) DISPLAY: 📉 Value 2: 62.00
I (10881) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (10881) DISPLAY: 📺 Message: LED Status: ON
I (11851) LED: ❌ LED OFF from file: ./main/led.c, line: 27
I (11851) LED: 🔴 LED is now OFF
I (11851) LED: 🔄 LED toggled from file: ./main/led.c, line: 38
I (12881) MAIN: === Loop 2 ===
I (12881) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (12881) DISPLAY: ✨ Display ready for new content
I (12881) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (12881) SENSOR: 🌡️  Temperature: 33.3°C
I (12881) SENSOR: 💧 Humidity: 66.8%
I (12881) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (12881) DISPLAY: 📈 Value 1: 28.50
I (12881) DISPLAY: 📉 Value 2: 63.00
I (12891) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (12891) DISPLAY: 📺 Message: LED Status: OFF
I (12891) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (12891) SENSOR: 📈 All sensors operating normally
I (12891) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (12891) DISPLAY: 📺 Message: Status Check Complete
```

## 💡 บันทึกผลการทดลอง

**ขั้นตอนที่ 1 (เฉพาะ sensor.c):**
- จำนวนไฟล์ source: 1
- ขนาด binary: 127 KB
- การทำงาน: อ่านค่า Temperature + Humidity จาก sensor module และพิมพ์ log ออกมา

**ขั้นตอนที่ 2 (เพิ่ม display.c):**
- จำนวนไฟล์ source: 2
- ขนาด binary: 128 KB
- การทำงาน: อ่านค่า sensor และแสดงผลผ่าน display module (มี log ของ display เช่น clear screen, show value, message)

**ขั้นตอนที่ 3 (เพิ่ม led.c):**
- จำนวนไฟล์ source: 3
- ขนาด binary: 167 KB
- การทำงาน: ครบทั้ง 3 โมดูล
    - Main: วน loop แสดงรอบ
    - Sensor: อ่านค่า Temperature + Humidity และตรวจสอบสถานะ
    - Display: เคลียร์จอ, แสดงค่าจาก sensor, แสดงข้อความ (system, status, LED)
    - LED: กระพริบทุก 3 วินาที (toggle on/off สลับกัน)

**สังเกต:**
### การเพิ่มไฟล์ source ส่งผลต่อขนาด binary อย่างไร?
- Binary มีขนาดใหญ่ขึ้นทุกครั้งที่เพิ่ม module ใหม่ (sensor → display → led) เพราะมีโค้ดและข้อมูลที่ compile เข้ามามากขึ้น
### LED กะพริบทุกกี่วินาที?
- ทุก 3 วินาที (จาก log LED ON → delay → LED OFF)
### แต่ละโมดูลแสดงข้อมูล file และ line อย่างไร?
- ใช้ macro __FILE__ และ __LINE__
- ตัวอย่างจาก log:
    - SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
    - DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
    - LED: ✅ LED ON from file: ./main/led.c, line: 20
    - MAIN: 📍 Main function from file: ./main/lab6_2_multiple_files.c, line: 15