# Lab6_2_ผลการทดลอง

### ทดสอบ Build และ Run (ครั้งที่ 1)
```bash
root@5986951fac97:/project/lab6_2_multiple_files# idf.py qemu
Adding "qemu"'s dependency "all" to list of commands with default set of options.
Executing action: all (aliases: build)
Running ninja in directory /project/lab6_2_multiple_files/build
Executing "ninja all"...
[1/4] cd /project/lab6_2_multiple_files/build && /opt/esp/python_env/idf6.0_py3.12_env/...able/partition-table.bin /project/lab6_2_multiple_files/build/lab6_2_multiple_files.bin 
lab6_2_multiple_files.bin binary size 0x27f90 bytes. Smallest app partition is 0x100000 bytes. 0xd8070 bytes (84%) free.
[1/1] cd /project/lab6_2_multiple_files/build/bootloader && /opt/esp/python_env/idf6.0_...0x8000 bootloader 0x1000 /project/lab6_2_multiple_files/build/bootloader/bootloader.bin 
Bootloader binary size 0x6690 bytes. 0x970 bytes (8%) free.
[4/4] Completed 'bootloader'Executing action: qemu
Generating flash image: /project/lab6_2_multiple_files/build/qemu_flash.bin
esptool.py --chip=esp32 merge_bin --output=/project/lab6_2_multiple_files/build/qemu_flash.bin --fill-flash-size=2MB --flash_mode dio --flash_freq 40m --flash_size 2MB 0x1000 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 lab6_2_multiple_files.bin
esptool.py v4.9.1
SHA digest in image updated
Wrote 0x200000 bytes to file /project/lab6_2_multiple_files/build/qemu_flash.bin, ready to flash to offset 0x0
Generating efuse image: /project/lab6_2_multiple_files/build/qemu_efuse.bin
Running qemu (fg): qemu-system-xtensa -M esp32 -m 4M -drive file=/project/lab6_2_multiple_files/build/qemu_flash.bin,if=mtd,format=raw -drive file=/project/lab6_2_multiple_files/build/qemu_efuse.bin,if=none,format=raw,id=efuse -global driver=nvram.esp32.efuse,property=drive,value=efuse -global driver=timer.esp32.timg,property=wdt_disable,value=true -nic 
user,model=open_eth -nographic -serial mon:stdio
Adding SPI flash device
ets Jul 29 2019 12:21:46

rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0030,len:6372
load:0x40078000,len:15920
ho 0 tail 12 room 4
load:0x40080400,len:3880
entry 0x40080638
I (971) boot: ESP-IDF v6.0-dev-1489-g4e036983a7 2nd stage bootloader
I (973) boot: compile time Aug 21 2025 14:40:38
I (973) boot: Multicore bootloader
I (1373) boot: chip revision: v3.0
I (1376) boot.esp32: SPI Speed      : 40MHz
I (1376) boot.esp32: SPI Mode       : DIO
I (1377) boot.esp32: SPI Flash Size : 2MB
I (1430) boot: Enabling RNG early entropy source...
I (1483) boot: Partition Table:
I (1483) boot: ## Label            Usage          Type ST Offset   Length
I (1484) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (1485) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (1486) boot:  2 factory          factory app      00 00 00010000 00100000
I (1535) boot: End of partition table
I (1915) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09834h ( 38964) map
I (2123) esp_image: segment 1: paddr=0001985c vaddr=3ffb0000 size=025e4h (  9700) load
I (2316) esp_image: segment 2: paddr=0001be48 vaddr=40080000 size=041d0h ( 16848) load
I (2507) esp_image: segment 3: paddr=00020020 vaddr=400d0020 size=0f104h ( 61700) map
I (2697) esp_image: segment 4: paddr=0002f12c vaddr=400841d0 size=08e0ch ( 36364) load
I (2898) esp_image: segment 5: paddr=00037f40 vaddr=50000000 size=00024h (    36) load
I (3513) boot: Loaded app from partition at offset 0x10000
I (3514) boot: Disabling RNG early entropy source...
I (3575) cpu_start: Multicore app
I (6703) cpu_start: GPIO 3 and 1 are used as console UART I/O pins
I (6708) cpu_start: Pro cpu start user code
I (6708) cpu_start: cpu freq: 160000000 Hz
I (6709) app_init: Application information:
I (6709) app_init: Project name:     lab6_2_multiple_files
I (6710) app_init: App version:      1
I (6710) app_init: Compile time:     Aug 21 2025 14:40:06
I (6711) app_init: ELF file SHA256:  c2836248e...
I (6711) app_init: ESP-IDF:          v6.0-dev-1489-g4e036983a7
I (6712) efuse_init: Min chip rev:     v0.0
I (6712) efuse_init: Max chip rev:     v3.99
I (6713) efuse_init: Chip rev:         v3.0
I (6715) heap_init: Initializing. RAM available for dynamic allocation:
I (6717) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (6718) heap_init: At 3FFB2EB0 len 0002D150 (180 KiB): DRAM
I (6719) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (6719) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (6720) heap_init: At 4008CFDC len 00013024 (76 KiB): IRAM
I (6783) spi_flash: detected chip: winbond
I (6789) spi_flash: flash io: dio
I (6810) main_task: Started on CPU0
I (6820) main_task: Calling app_main()
I (6820) MAIN: 🚀 Lab 6.2: Multiple Source Files Demo
I (6830) MAIN: 📍 Main function from file: ./main/lab6_2_multiple_files.c, line: 13
I (6830) MAIN: ESP-IDF Version: v6.0-dev-1489-g4e036983a7
I (6830) SENSOR: 🔧 Sensor initialized from file: ./main/sensor.c, line: 12
I (6830) SENSOR: 📡 Sensor module ready for operation
I (6830) MAIN: === Loop 0 ===
I (6830) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (6830) SENSOR: 🌡️  Temperature: 26.4°C
I (6850) SENSOR: 💧 Humidity: 75.4%
I (8850) MAIN: === Loop 1 ===
I (8850) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (8850) SENSOR: 🌡️  Temper ature: 30.6°C
I (8850) SENSOR: 💧 Humidity: 89.1%
I (10850) MAIN: === Loop 2 ===
I (10850) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (10850) SENSOR: 🌡️  Temperature: 32.6°C
I (10850) SENSOR: 💧 Humidity: 96.4%
I (10850) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (10850) SENSOR: 📈 All sensors operating normally
I (12850) MAIN: === Loop 3 ===
I (12850) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (12850) SENSOR: 🌡️  Temperature:  33.3°C
I (12850) SENSOR: 💧 Humidity: 75.1%
I (14850) MAIN: === Loop 4 ===
I (14850) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (14850) SENSOR: 🌡️  Temperature: 29.8°C
I (14850) SENSOR: 💧 Humidity: 98.8%
I (16850) MAIN: === Loop 5 ===
I (16850) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (16850) SENSOR: 🌡️  Tem perature: 27.3°C
I (16850) SENSOR: 💧 Humidity: 70.8%
```
---
### ทดสอบ Build และ Run (ครั้งที่ 2)
```bash
root@5986951fac97:/project/lab6_2_multiple_files# idf.py qemu
Adding "qemu"'s dependency "all" to list of commands with default set of options.
Executing action: all (aliases: build)
Running ninja in directory /project/lab6_2_multiple_files/build
Executing "ninja all"...
[1/4] cd /project/lab6_2_multiple_files/build && /opt/esp/python_env/idf6.0_py3.12_env/...able/partition-table.bin /project/lab6_2_multiple_files/build/lab6_2_multiple_files.bin 
lab6_2_multiple_files.bin binary size 0x28300 bytes. Smallest app partition is 0x100000 bytes. 0xd7d00 bytes (84%) free.
[1/1] cd /project/lab6_2_multiple_files/build/bootloader && /opt/esp/python_env/idf6.0_...0x8000 bootloader 0x1000 /project/lab6_2_multiple_files/build/bootloader/bootloader.bin 
Bootloader binary size 0x6690 bytes. 0x970 bytes (8%) free.
[4/4] Completed 'bootloader'Executing action: qemu
Generating flash image: /project/lab6_2_multiple_files/build/qemu_flash.bin
esptool.py --chip=esp32 merge_bin --output=/project/lab6_2_multiple_files/build/qemu_flash.bin --fill-flash-size=2MB --flash_mode dio --flash_freq 40m --flash_size 2MB 0x1000 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 lab6_2_multiple_files.bin
esptool.py v4.9.1
SHA digest in image updated
Wrote 0x200000 bytes to file /project/lab6_2_multiple_files/build/qemu_flash.bin, ready to flash to offset 0x0
Using existing efuse image: /project/lab6_2_multiple_files/build/qemu_efuse.bin
Running qemu (fg): qemu-system-xtensa -M esp32 -m 4M -drive file=/project/lab6_2_multiple_files/build/qemu_flash.bin,if=mtd,format=raw -drive file=/project/lab6_2_multiple_files/build/qemu_efuse.bin,if=none,format=raw,id=efuse -global driver=nvram.esp32.efuse,property=drive,value=efuse -global driver=timer.esp32.timg,property=wdt_disable,value=true -nic 
user,model=open_eth -nographic -serial mon:stdio
Adding SPI flash device
ets Jul 29 2019 12:21:46

rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0030,len:6372
load:0x40078000,len:15920
ho 0 tail 12 room 4
load:0x40080400,len:3880
entry 0x40080638
I (962) boot: ESP-IDF v6.0-dev-1489-g4e036983a7 2nd stage bootloader
I (965) boot: compile time Aug 21 2025 14:40:38
I (966) boot: Multicore bootloader
I (1343) boot: chip revision: v3.0
I (1346) boot.esp32: SPI Speed      : 40MHz
I (1347) boot.esp32: SPI Mode       : DIO
I (1347) boot.esp32: SPI Flash Size : 2MB
I (1402) boot: Enabling RNG early entropy source...
I (1459) boot: Partition Table:
I (1459) boot: ## Label            Usage          Type ST Offset   Length
I (1460) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (1461) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (1462) boot:  2 factory          factory app      00 00 00010000 00100000
I (1514) boot: End of partition table
I (1949) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09a24h ( 39460) map
I (2144) esp_image: segment 1: paddr=00019a4c vaddr=3ffb0000 size=025e4h (  9700) load
I (2332) esp_image: segment 2: paddr=0001c038 vaddr=40080000 size=03fe0h ( 16352) load
I (2523) esp_image: segment 3: paddr=00020020 vaddr=400d0020 size=0f288h ( 62088) map
I (2709) esp_image: segment 4: paddr=0002f2b0 vaddr=40083fe0 size=08ffch ( 36860) load
I (2894) esp_image: segment 5: paddr=000382b4 vaddr=50000000 size=00024h (    36) load
I (3430) boot: Loaded app from partition at offset 0x10000
I (3431) boot: Disabling RNG early entropy source...
I (3496) cpu_start: Multicore app
I (6554) cpu_start: GPIO 3 and 1 are used as console UART I/O pins
I (6561) cpu_start: Pro cpu start user code
I (6561) cpu_start: cpu freq: 160000000 Hz
I (6562) app_init: Application information:
I (6562) app_init: Project name:     lab6_2_multiple_files
I (6563) app_init: App version:      1
I (6563) app_init: Compile time:     Aug 21 2025 14:40:06
I (6564) app_init: ELF file SHA256:  84d68124c...
I (6564) app_init: ESP-IDF:          v6.0-dev-1489-g4e036983a7
I (6565) efuse_init: Min chip rev:     v0.0
I (6565) efuse_init: Max chip rev:     v3.99
I (6566) efuse_init: Chip rev:         v3.0
I (6568) heap_init: Initializing. RAM available for dynamic allocation:
I (6570) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (6571) heap_init: At 3FFB2EB0 len 0002D150 (180 KiB): DRAM
I (6572) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (6573) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (6574) heap_init: At 4008CFDC len 00013024 (76 KiB): IRAM
I (6633) spi_flash: detected chip: winbond
I (6640) spi_flash: flash io: dio
I (6666) main_task: Started on CPU0
I (6676) main_task: Calling app_main()
I (6676) MAIN: 🚀 Lab 6.2: Multiple Source Files Demo
I (6676) MAIN: 📍 Main function from file: ./main/lab6_2_multiple_files.c, line: 14
I (6686) MAIN: ESP-IDF Version: v6.0-dev-1489-g4e036983a7
I (6686) SENSOR: 🔧 Sensor initialized from file: ./main/sensor.c, line: 12
I (6686) SENSOR: 📡 Sensor module ready for operation
I (6686) DISPLAY: 🖥️  Display initial ized from file: ./main/display.c, line: 9
I (6686) DISPLAY: 💡 Display module ready
I (6686) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (6686) DISPLAY: 📺 Message: System Starting...
I (6686) MAIN: === Loop 0 ===
I (6686) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (6686) DISPLAY: ✨ Display ready for new content
I (6686) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (6696) SENSOR: 🌡️  Temperature: 30.0°C
I (6706) SENSOR: 💧 Humidity: 68.7%
I (6706) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (6706) DISPLAY: 📈 Value 1: 26.50
I (6706) DISPLAY: 📉 Value 2: 61.00
I (8706) MAIN: === Loop 1 ===
I (8706) DISPLAY: 🧹 Screen cleared from file: ./mai n/display.c, line: 28
I (8706) DISPLAY: ✨ Display ready for new content
I (8706) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (8706) SENSOR: 🌡️  Temperature: 34.8°C
I (8706) SENSOR: 💧 Humidity: 88.7%
I (8706) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (8706) DISPLAY: 📈 Value 1: 27.50
I (8706) DISPLAY: 📉 Value 2: 62.00
I (10706) MAIN: === Loop 2 ===
I (10706) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (10706) DISPLAY: ✨ Display ready for new content
I (10706) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (10706) SENSOR: 🌡️  Temperature: 32.8°C
I (10706) SENSOR: 💧 Humidity: 80.6%
I (10706) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (10706) DISPLAY: 📈 Value 1: 28.50
I (10706) DISPLAY: 📉 Value 2: 63.00
I (10706) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (10706) SENSOR: 📈 All sensors operating normally
I (10706) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (10706) DISPLAY: 📺 Message: Status Check Complete
I (12706) MAIN: === Loop 3 ===
I (12706) DISPLAY: 🧹 Screen cleared from f ile: ./main/display.c, line: 28
I (12706) DISPLAY: ✨ Display ready for new content
I (12706) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (12706) SENSOR: 🌡️  Temperature: 27. 7°C
I (12706) SENSOR: 💧 Humidity: 69.2%
I (12706) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (12706) DISPLAY: 📈 Value 1: 29.50
I (12706) DISPLAY: 📉 Value 2: 64.00
```
# 🏋️ แบบฝึกหัดเพิ่มเติม
### ทดสอบ Build และ Run ขั้นสุดท้าย
ตรวจสอบขนาด binary
```bash
                             Memory Type Usage Summary
┏━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Memory Type/Section   ┃ Used [bytes] ┃ Used [%] ┃ Remain [bytes] ┃ Total [bytes] ┃
┡━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ Flash Code            │        62522 │          │                │               │
│    .text              │        62522 │          │                │               │
│ IRAM                  │        53211 │     40.6 │          77861 │        131072 │
│    .text              │        52183 │    39.81 │                │               │
│    .vectors           │         1028 │     0.78 │                │               │
│ Flash Data            │        39972 │          │                │               │
│    .rodata            │        39716 │          │                │               │
│    .appdesc           │          256 │          │                │               │
│ DRAM                  │        11956 │     6.62 │         168780 │        180736 │
│    .data              │         9700 │     5.37 │                │               │
│    .bss               │         2256 │     1.25 │                │               │
│ RTC SLOW              │           60 │     0.73 │           8132 │          8192 │
│    .force_slow        │           36 │     0.44 │                │               │
│    .rtc_slow_reserved │           24 │     0.29 │                │               │
└───────────────────────┴──────────────┴──────────┴────────────────┴───────────────┘
Total image size: 165441 bytes (.bin may be padded larger)
```
```bash
root@5986951fac97:/project/lab6_2_multiple_files# idf.py qemu           
Adding "qemu"'s dependency "all" to list of commands with default set of options.
Executing action: all (aliases: build)
Running ninja in directory /project/lab6_2_multiple_files/build
Executing "ninja all"...
[1/4] cd /project/lab6_2_multiple_files/build && /opt/esp/python_env/idf6.0_py3.12_env/...able/partition-table.bin /project/lab6_2_multiple_files/build/lab6_2_multiple_files.bin 
lab6_2_multiple_files.bin binary size 0x286b0 bytes. Smallest app partition is 0x100000 bytes. 0xd7950 bytes (84%) free.
[1/1] cd /project/lab6_2_multiple_files/build/bootloader && /opt/esp/python_env/idf6.0_...0x8000 bootloader 0x1000 /project/lab6_2_multiple_files/build/bootloader/bootloader.bin 
Bootloader binary size 0x6690 bytes. 0x970 bytes (8%) free.
[4/4] Completed 'bootloader'Executing action: qemu
Generating flash image: /project/lab6_2_multiple_files/build/qemu_flash.bin
esptool.py --chip=esp32 merge_bin --output=/project/lab6_2_multiple_files/build/qemu_flash.bin --fill-flash-size=2MB --flash_mode dio --flash_freq 40m --flash_size 2MB 0x1000 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 lab6_2_multiple_files.bin
esptool.py v4.9.1
SHA digest in image updated
Wrote 0x200000 bytes to file /project/lab6_2_multiple_files/build/qemu_flash.bin, ready to flash to offset 0x0
Using existing efuse image: /project/lab6_2_multiple_files/build/qemu_efuse.bin
Running qemu (fg): qemu-system-xtensa -M esp32 -m 4M -drive file=/project/lab6_2_multiple_files/build/qemu_flash.bin,if=mtd,format=raw -drive file=/project/lab6_2_multiple_files/build/qemu_efuse.bin,if=none,format=raw,id=efuse -global driver=nvram.esp32.efuse,property=drive,value=efuse -global driver=timer.esp32.timg,property=wdt_disable,value=true -nic 
user,model=open_eth -nographic -serial mon:stdio
Adding SPI flash device
ets Jul 29 2019 12:21:46

rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0030,len:6372
load:0x40078000,len:15920
ho 0 tail 12 room 4
load:0x40080400,len:3880
entry 0x40080638
I (973) boot: ESP-IDF v6.0-dev-1489-g4e036983a7 2nd stage bootloader
I (976) boot: compile time Aug 21 2025 14:40:38
I (977) boot: Multicore bootloader
I (1363) boot: chip revision: v3.0
I (1366) boot.esp32: SPI Speed      : 40MHz
I (1366) boot.esp32: SPI Mode       : DIO
I (1367) boot.esp32: SPI Flash Size : 2MB
I (1419) boot: Enabling RNG early entropy source...
I (1470) boot: Partition Table:
I (1471) boot: ## Label            Usage          Type ST Offset   Length
I (1471) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (1472) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (1472) boot:  2 factory          factory app      00 00 00010000 00100000
I (1520) boot: End of partition table
I (1883) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09c24h ( 39972) map
I (2092) esp_image: segment 1: paddr=00019c4c vaddr=3ffb0000 size=025e4h (  9700) load
I (2282) esp_image: segment 2: paddr=0001c238 vaddr=40080000 size=03de0h ( 15840) load
I (2471) esp_image: segment 3: paddr=00020020 vaddr=400d0020 size=0f43ch ( 62524) map
I (2671) esp_image: segment 4: paddr=0002f464 vaddr=40083de0 size=091fch ( 37372) load
I (2861) esp_image: segment 5: paddr=00038668 vaddr=50000000 size=00024h (    36) load
I (3362) boot: Loaded app from partition at offset 0x10000
I (3363) boot: Disabling RNG early entropy source...
I (3428) cpu_start: Multicore app
I (6410) cpu_start: GPIO 3 and 1 are used as console UART I/O pins
I (6416) cpu_start: Pro cpu start user code
I (6416) cpu_start: cpu freq: 160000000 Hz
I (6418) app_init: Application information:
I (6419) app_init: Project name:     lab6_2_multiple_files
I (6420) app_init: App version:      1
I (6420) app_init: Compile time:     Aug 21 2025 14:40:06
I (6421) app_init: ELF file SHA256:  c2fd7a229...
I (6422) app_init: ESP-IDF:          v6.0-dev-1489-g4e036983a7
I (6422) efuse_init: Min chip rev:     v0.0
I (6423) efuse_init: Max chip rev:     v3.99
I (6423) efuse_init: Chip rev:         v3.0
I (6425) heap_init: Initializing. RAM available for dynamic allocation:
I (6427) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (6427) heap_init: At 3FFB2EB8 len 0002D148 (180 KiB): DRAM
I (6428) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (6428) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (6429) heap_init: At 4008CFDC len 00013024 (76 KiB): IRAM
I (6499) spi_flash: detected chip: winbond
I (6511) spi_flash: flash io: dio
I (6535) main_task: Started on CPU0
I (6545) main_task: Calling app_main()
I (6555) MAIN: 🚀 Lab 6.2: Multiple Source Files Demo
I (6555) MAIN: 📍 Main function from file: ./main/lab6_2_multiple_files.c, line: 15
I (6555) MAIN: ESP-IDF Version: v6.0-dev-1489-g4e036983a7
I (6555) SENSOR: 🔧 Sensor initialized from file: ./main/sensor.c, line: 12
I (6555) SENSOR: 📡 Sensor module ready for operation
I (6555) DISPLAY: 🖥️  Display initialized from file: ./main/display.c, line: 9
I (6555) DISPLAY: 💡 Display module ready
I (6555) LED: 💡 LED initialized from file: ./main/led.c, line: 12
I (6555) LED: 🔧 LED module ready
I (6555) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (6555) DISPLAY: 📺 Message: System Starting...
I (6555) LED: 🚀 Starting LED blink task from file: ./main/led.c, line: 59
I (6565) LED: ✨ LED blink task started from file: ./main/led.c, line: 49
I (6565) LED: ✅ LED ON from file: ./main/led.c, line: 20
I (6565) LED: 🟢 LED is now ON
I (6565) LED: 🔄 LED toggled from file: ./main/led.c, line: 38
I (6565) MAIN: === Loop 0 ===
I (6565) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (6565) DISPLAY: ✨ Display ready for new content
I (6565) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (6565) SENSOR: 🌡️  Temperature: 30.8°C
I (6585) SENSOR: 💧 Humidity: 75.7%
I (6585) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (6585) DISPLAY: 📈 Value 1: 26.50
I (6595) DISPLAY: 📉 Value 2: 61.00
I (6595) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (6595) DISPLAY: 📺 Message: LED Status: ON
I (8595) MAIN: === Loop 1 ===
I (8595) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, lin e: 28
I (8595) DISPLAY: ✨ Display ready for new content
I (8595) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (8595) SENSOR: 🌡️  Te mperature: 33.3°C
I (8595) SENSOR: 💧 Humidity: 97.5%
I (8595) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (8595) DISPLAY: 📈 Value 1: 27.50
I (8595) DISPLAY: 📉 Value 2: 62.00
I (8595) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (8595) DISPLAY: 📺 Message: LED Status: ON
I (9565) LED: ❌ LED OFF from file: ./main/led.c, line: 27
I (9565) LED: 🔴 LED is now OFF
I (9565) LED: 🔄 LED toggled from file: ./main/led.c, line: 38
I (10605) MAIN: === Loop 2 ===
I (10605) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (10605) DISPLAY: ✨ Display ready for new content
I (10605) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (10605) SENSOR: 🌡️  Temperature: 27.1°C
I (10605) SENSOR: 💧 Humidity: 81.4%
I (10605) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (10605) DISPLAY: 📈 Value 1: 28.50
I (10605) DISPLAY: 📉 Value 2: 63.00
I (10605) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (10605) DISPLAY: 📺 Message: LED Status: OFF
I (10605) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (10605) SENSOR: 📈 All sensors operating normally
I (10615) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (10615) DISPLAY: 📺 Message: Status Check Complete
I (12565) LED: ✅ LED ON from file: ./main/led.c, line: 20
I (12565) LED: 🟢 LED is now ON
I (12565) LED: 🔄 LED toggled from file: ./main/led.c, line: 38
I (12615) MAIN: === Loop 3 ===
I (12615) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (12615) DISPLAY: ✨ Display ready for new content
I (12615) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (12615) SENSOR: 🌡️  Temperature: 32.7°C
I (12615) SENSOR: 💧 Humidity: 95.0%
I (12615) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (12615) DISPLAY: 📈 Value 1: 29.50
I (12615) DISPLAY: 📉 Value 2: 64.00
I (12615) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (12615) DISPLAY: 📺 Message: LED Status: ON
I (14615) MAIN: === Loop 4 ===
I (14615) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (14615) DISPLAY: ✨ Display ready for new content
I (14615) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (14615) SENSOR: 🌡️  Temperature: 32.6°C
I (14615) SENSOR: 💧 Humidity: 71.3%
I (14615) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (14615) DISPLAY: 📈 Value 1: 30.50
I (14615) DISPLAY: 📉 Value 2: 65.00
I (14615) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (14615) DISPLAY: 📺 Message: LED Status: ON
I (15565) LED: ❌ LED OFF from file: ./main/led.c, line: 27
I (15565) LED: 🔴 LED is now OFF
I (15565) LED: 🔄 LED toggled from file: ./main/led.c, line: 38
```