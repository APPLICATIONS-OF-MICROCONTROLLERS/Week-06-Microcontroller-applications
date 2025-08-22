# Lab6_1_ผลการทดลอง

### การ Flash และทดสอบ (ต้องออกจาก Docker หรือใช้ QEMU)
```bash
# ใน Docker container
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
I (1243) boot: ESP-IDF v6.0-dev-1002-gbfe5caf58f 2nd stage bootloader
I (1245) boot: compile time Aug 22 2025 20:15:51
I (1246) boot: Multicore bootloader
I (1908) boot: chip revision: v3.0
I (1910) boot.esp32: SPI Speed      : 40MHz
I (1911) boot.esp32: SPI Mode       : DIO
I (1912) boot.esp32: SPI Flash Size : 2MB
I (1994) boot: Enabling RNG early entropy source...
I (2075) boot: Partition Table:
I (2076) boot: ## Label            Usage          Type ST Offset   Length
I (2077) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (2078) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (2079) boot:  2 factory          factory app      00 00 00010000 00100000
I (2156) boot: End of partition table
I (2763) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09484h ( 38020) map
I (3084) esp_image: segment 1: paddr=000194ac vaddr=3ff80000 size=00024h (    36) load
I (3389) esp_image: segment 2: paddr=000194d8 vaddr=3ffb0000 size=025e0h (  9696) load
I (3691) esp_image: segment 3: paddr=0001bac0 vaddr=40080000 size=04558h ( 17752) load
I (4008) esp_image: segment 4: paddr=00020020 vaddr=400d0020 size=0ef10h ( 61200) map
I (4323) esp_image: segment 5: paddr=0002ef38 vaddr=40084558 size=08a60h ( 35424) load
I (5283) boot: Loaded app from partition at offset 0x10000
I (5284) boot: Disabling RNG early entropy source...
I (5377) cpu_start: Multicore app
I (10176) cpu_start: Pro cpu start user code
I (10178) cpu_start: cpu freq: 160000000 Hz
I (10179) app_init: Application information:
I (10180) app_init: Project name:     lab6_1_basic_build
I (10180) app_init: App version:      1
I (10181) app_init: Compile time:     Aug 22 2025 20:15:19
I (10182) app_init: ELF file SHA256:  fa1741cd1...
I (10183) app_init: ESP-IDF:          v6.0-dev-1002-gbfe5caf58f
I (10184) efuse_init: Min chip rev:     v0.0
I (10185) efuse_init: Max chip rev:     v3.99
I (10185) efuse_init: Chip rev:         v3.0
I (10188) heap_init: Initializing. RAM available for dynamic allocation:
I (10190) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (10192) heap_init: At 3FFB2EA8 len 0002D158 (180 KiB): DRAM
I (10193) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (10195) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (10196) heap_init: At 4008CFB8 len 00013048 (76 KiB): IRAM
I (10264) spi_flash: detected chip: winbond
I (10274) spi_flash: flash io: dio
I (10287) main_task: Started on CPU0
I (10297) main_task: Calling app_main()
I (10297) LAB6_1: Lab 6.1: Basic ESP32 Project Structure
I (10297) LAB6_1: ESP-IDF Version: v6.0-dev-1002-gbfe5caf58f
I (10297) LAB6_1: Free heap size: 304636 bytes
I (10307) LAB6_1: Build system test - Counter: 0
I (12307) LAB6_1: Build system test - Counter: 1
I (14307) LAB6_1: Build system test - Counter: 2
I (16307) LAB6_1: Build system test - Counter: 3
I (18307) LAB6_1: Build system test - Counter: 4
I (20307) LAB6_1: Build system test - Counter: 5
I (20307) LAB6_1: Build system test - Counter: 5
I (22307) LAB6_1: Build system test - Counter: 6
I (24307) LAB6_1: Build system test - Counter: 7
```
# การทดลองเพิ่มเติม

### เพิ่ม Build Information (ใน Docker Container)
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
I (1075) boot: ESP-IDF v6.0-dev-1002-gbfe5caf58f 2nd stage bootloader
I (1077) boot: compile time Aug 22 2025 20:15:51
I (1077) boot: Multicore bootloader
I (1658) boot: chip revision: v3.0
I (1660) boot.esp32: SPI Speed      : 40MHz
I (1661) boot.esp32: SPI Mode       : DIO
I (1661) boot.esp32: SPI Flash Size : 2MB
I (1733) boot: Enabling RNG early entropy source...
I (1812) boot: Partition Table:
I (1812) boot: ## Label            Usage          Type ST Offset   Length
I (1813) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (1815) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (1816) boot:  2 factory          factory app      00 00 00010000 00100000
I (1886) boot: End of partition table
I (2417) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09534h ( 38196) map
I (2686) esp_image: segment 1: paddr=0001955c vaddr=3ff80000 size=00024h (    36) load
I (2942) esp_image: segment 2: paddr=00019588 vaddr=3ffb0000 size=025e0h (  9696) load
I (3197) esp_image: segment 3: paddr=0001bb70 vaddr=40080000 size=044a8h ( 17576) load
I (3460) esp_image: segment 4: paddr=00020020 vaddr=400d0020 size=0efb8h ( 61368) map
I (3713) esp_image: segment 5: paddr=0002efe0 vaddr=400844a8 size=08b10h ( 35600) load
I (4667) boot: Loaded app from partition at offset 0x10000
I (4668) boot: Disabling RNG early entropy source...
I (4750) cpu_start: Multicore app
I (9001) cpu_start: Pro cpu start user code
I (9003) cpu_start: cpu freq: 160000000 Hz
I (9004) app_init: Application information:
I (9005) app_init: Project name:     lab6_1_basic_build
I (9007) app_init: App version:      1
I (9007) app_init: Compile time:     Aug 22 2025 20:15:19
I (9009) app_init: ELF file SHA256:  f047435d6...
I (9010) app_init: ESP-IDF:          v6.0-dev-1002-gbfe5caf58f
I (9012) efuse_init: Min chip rev:     v0.0
I (9013) efuse_init: Max chip rev:     v3.99
I (9014) efuse_init: Chip rev:         v3.0
I (9015) heap_init: Initializing. RAM available for dynamic allocation:
I (9017) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (9019) heap_init: At 3FFB2EA8 len 0002D158 (180 KiB): DRAM
I (9020) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (9021) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (9022) heap_init: At 4008CFB8 len 00013048 (76 KiB): IRAM
I (9084) spi_flash: detected chip: winbond
I (9099) spi_flash: flash io: dio
I (9113) main_task: Started on CPU0
I (9123) main_task: Calling app_main()
I (9123) LAB1: === Build Information ===
I (9123) LAB1: Project Name: lab6_1_basic_build
I (9123) LAB1: ESP-IDF Version: v6.0-dev-1002-gbfe5caf58f
I (9123) LAB1: Compile Date: Aug 22 2025
I (9123) LAB1: Compile Time: 22:12:20
I (9133) LAB1: Chip Model: esp32
I (9133) LAB1: Free Heap: 304636 bytes
I (9133) LAB1: Running... Counter: 0
I (10133) LAB1: Running... Counter: 1
I (11133) LAB1: Running... Counter: 2
I (12133) LAB1: Running... Counter: 3
I (13133) LAB1: Running... Counter: 4
I (14133) LAB1: Running... Counter: 5
I (15133) LAB1: Running... Counter: 6
I (16133) LAB1: Running... Counter: 7
```