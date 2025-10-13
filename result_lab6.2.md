# ทดสอบ Build และ Run 1

```
root@16dd5e8e4a72:/project/lab6_2_multiple_files# idf.py qemu
Adding "qemu"'s dependency "all" to list of commands with default set of options.
Executing action: all (aliases: build)
Running ninja in directory /project/lab6_2_multiple_files/build
Executing "ninja all"...
[1/4] cd /project/lab6_2_multiple_files/build && /opt/esp/python_env/...le.bin /project/lab6_2_multiple_files/build/lab6_2_multiple_files.bi 
lab6_2_multiple_files.bin binary size 0x28220 bytes. Smallest app partition is 0x100000 bytes. 0xd7de0 bytes (84%) free.
[1/1] cd /project/lab6_2_multiple_files/build/bootloader && /opt/esp/...0x1000 /project/lab6_2_multiple_files/build/bootloader/bootloader.bi 
Bootloader binary size 0x66b0 bytes. 0x950 bytes (8%) free.
[4/4] Completed 'bootloader'Executing action: qemu
Generating flash image: /project/lab6_2_multiple_files/build/qemu_flash.bin
esptool --chip=esp32 merge-bin --output=/project/lab6_2_multiple_files/build/qemu_flash.bin --pad-to-size=2MB --flash-mode dio --flash-freq 40m --flash-size 2MB 0x1000 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 lab6_2_multiple_files.bin
esptool v5.1.0
SHA digest in image updated.
Wrote 0x200000 bytes to file '/project/lab6_2_multiple_files/build/qemu_flash.bin', ready to flash to offset 0x0.
Generating efuse image: /project/lab6_2_multiple_files/build/qemu_efuse.bin
Running qemu (fg): qemu-system-xtensa -M esp32 -m 4M -drive file=/project/lab6_2_multiple_files/build/qemu_flash.bin,if=mtd,format=raw -drive file=/project/lab6_2_multiple_files/build/qemu_efuse.bin,if=none,format=raw,id=efuse -global driver=nvram.esp32.efuse,property=drive,value=efuse -global driver=timer.esp32.timg,property=wdt_disable,value=true -nic user,model=open_eth -nographic -serial mon:stdio
Adding SPI flash device
ets Jul 29 2019 12:21:46

rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0040,len:6376
load:0x40078000,len:15900
ho 0 tail 12 room 4
load:0x40080400,len:3920
entry 0x40080644
I (4960) boot: ESP-IDF v6.0-dev-2810-g800f141f94 2nd stage bootloader
I (4971) boot: compile time Oct 13 2025 16:45:52
I (4973) boot: Multicore bootloader
I (7028) boot: chip revision: v3.0
I (7043) boot.esp32: SPI Speed      : 40MHz
I (7048) boot.esp32: SPI Mode       : DIO
I (7055) boot.esp32: SPI Flash Size : 2MB
I (7277) boot: Enabling RNG early entropy source...
I (7495) boot: Partition Table:
I (7495) boot: ## Label            Usage          Type ST Offset   Length
I (7496) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (7497) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (7498) boot:  2 factory          factory app      00 00 00010000 00100000
I (7952) boot: End of partition table
I (25753) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09840h ( 38976) map
I (29742) esp_image: segment 1: paddr=00019868 vaddr=3ffb0000 size=02608h (  9736) load
I (30402) esp_image: segment 2: paddr=0001be78 vaddr=40080000 size=041a0h ( 16800) load
I (31010) esp_image: segment 3: paddr=00020020 vaddr=400d0020 size=1143ch ( 70716) map
I (31588) esp_image: segment 4: paddr=00031464 vaddr=400841a0 size=06d64h ( 28004) load
I (32217) esp_image: segment 5: paddr=000381d0 vaddr=50000000 size=00024h (    36) load
I (34378) boot: Loaded app from partition at offset 0x10000
I (34379) boot: Disabling RNG early entropy source...
I (34950) cpu_start: Multicore app
I (13951) cpu_start: GPIO 3 and 1 are used as console UART I/O pins
I (13976) cpu_start: Pro cpu start user code
I (13978) cpu_start: cpu freq: 160000000 Hz
I (13979) app_init: Application information:
I (13981) app_init: Project name:     lab6_2_multiple_files
I (13982) app_init: App version:      1
I (13993) app_init: Compile time:     Oct 13 2025 16:49:36
I (13993) app_init: ELF file SHA256:  559d86e0c...
I (13993) app_init: ESP-IDF:          v6.0-dev-2810-g800f141f94
I (13994) efuse_init: Min chip rev:     v0.0
I (13994) efuse_init: Max chip rev:     v3.99
I (13995) efuse_init: Chip rev:         v3.0
I (14009) heap_init: Initializing. RAM available for dynamic allocation:
I (14011) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (14013) heap_init: At 3FFB2EE0 len 0002D120 (180 KiB): DRAM
I (14014) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (14015) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (14016) heap_init: At 4008AF04 len 000150FC (84 KiB): IRAM
I (14501) spi_flash: detected chip: winbond
I (14583) spi_flash: flash io: dio
I (14831) main_task: Started on CPU0
I (15021) main_task: Calling app_main()
I (15021) MAIN: 🚀 Lab 6.2: Multiple Source Files Demo
I (15021) MAIN: 📍 Main function from file: ./main/lab6_2_multiple_files.c, line: 13
I (15031) MAIN: ESP-IDF Version: v6.0-dev-2810-g800f141f94
I (15051) SENSOR: 🔧 Sensor initialized from file: ./main/sensor.c, line: 12
I (15051) SENSOR: 📡 Sensor module ready for operation
I (15091) MAIN: === Loop 0 ===
I (15091) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (15361) SENSOR: 🌡️  Temperature: 30.6°C
I (15391) SENSOR: 💧 Humidity: 73.5%
I (17391) MAIN: === Loop 1 ===
I (17411) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (17411) SENSOR: 🌡️  Temperature: 31.9°C
I (17411) SENSOR: 💧 Humidity: 72.2%
I (19421) MAIN: === Loop 2 ===
I (19421) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (19421) SENSOR: 🌡️  Temperature: 34.2°C
I (19421) SENSOR: 💧 Humidity: 96.3%
I (19421) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (19421) SENSOR: 📈 All sensors operating normally
I (21421) MAIN: === Loop 3 ===
I (21421) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (21421) SENSOR: 🌡️  Temperature: 28.5°C
I (21421) SENSOR: 💧 Humidity: 85.2%
I (23421) MAIN: === Loop 4 ===
I (23421) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (23421) SENSOR: 🌡️  Temperature: 33.7°C
I (23421) SENSOR: 💧 Humidity: 86.8%
I (25421) MAIN: === Loop 5 ===
I (25421) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (25421) SENSOR: 🌡️  Temperature: 30.5°C
I (25421) SENSOR: 💧 Humidity: 66.7%
I (25421) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (25431) SENSOR: 📈 All sensors operating normally
I (27441) MAIN: === Loop 6 ===
I (27441) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (27441) SENSOR: 🌡️  Temperature: 34.4°C
I (27441) SENSOR: 💧 Humidity: 80.3%
I (29441) MAIN: === Loop 7 ===
I (29441) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (29441) SENSOR: 🌡️  Temperature: 33.0°C
I (29441) SENSOR: 💧 Humidity: 82.5%
I (31441) MAIN: === Loop 8 ===
I (31441) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (31441) SENSOR: 🌡️  Temperature: 34.1°C
I (31441) SENSOR: 💧 Humidity: 63.6%
I (31441) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (31441) SENSOR: 📈 All sensors operating normally
I (33451) MAIN: === Loop 9 ===
I (33451) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (33451) SENSOR: 🌡️  Temperature: 32.0°C
I (33451) SENSOR: 💧 Humidity: 78.8%
I (35451) MAIN: === Loop 10 ===
I (35451) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (35451) SENSOR: 🌡️  Temperature: 33.9°C
I (35451) SENSOR: 💧 Humidity: 70.9%
I (37451) MAIN: === Loop 11 ===
I (37451) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (37451) SENSOR: 🌡️  Temperature: 27.5°C
I (37451) SENSOR: 💧 Humidity: 66.4%
I (37451) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (37451) SENSOR: 📈 All sensors operating normally


```


# ทดสอบ Build และ Run 2

```
root@16dd5e8e4a72:/project/lab6_2_multiple_files# idf.py qemu
Adding "qemu"'s dependency "all" to list of commands with default set of options.
Executing action: all (aliases: build)
Running ninja in directory /project/lab6_2_multiple_files/build
Executing "ninja all"...
[1/4] cd /project/lab6_2_multiple_files/build && /opt/esp/python_env/...le.bin /project/lab6_2_multiple_files/build/lab6_2_multiple_files.bi 
lab6_2_multiple_files.bin binary size 0x28590 bytes. Smallest app partition is 0x100000 bytes. 0xd7a70 bytes (84%) free.
[1/1] cd /project/lab6_2_multiple_files/build/bootloader && /opt/esp/...0x1000 /project/lab6_2_multiple_files/build/bootloader/bootloader.bi 
Bootloader binary size 0x66b0 bytes. 0x950 bytes (8%) free.
[4/4] Completed 'bootloader'Executing action: qemu
Generating flash image: /project/lab6_2_multiple_files/build/qemu_flash.bin
esptool --chip=esp32 merge-bin --output=/project/lab6_2_multiple_files/build/qemu_flash.bin --pad-to-size=2MB --flash-mode dio --flash-freq 40m --flash-size 2MB 0x1000 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 lab6_2_multiple_files.bin
esptool v5.1.0
SHA digest in image updated.
Wrote 0x200000 bytes to file '/project/lab6_2_multiple_files/build/qemu_flash.bin', ready to flash to offset 0x0.
Using existing efuse image: /project/lab6_2_multiple_files/build/qemu_efuse.bin
Running qemu (fg): qemu-system-xtensa -M esp32 -m 4M -drive file=/project/lab6_2_multiple_files/build/qemu_flash.bin,if=mtd,format=raw -drive file=/project/lab6_2_multiple_files/build/qemu_efuse.bin,if=none,format=raw,id=efuse -global driver=nvram.esp32.efuse,property=drive,value=efuse -global driver=timer.esp32.timg,property=wdt_disable,value=true -nic user,model=open_eth -nographic -serial mon:stdio
Adding SPI flash device
ets Jul 29 2019 12:21:46

rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0040,len:6376
load:0x40078000,len:15900
ho 0 tail 12 room 4
load:0x40080400,len:3920
entry 0x40080644
I (1845) boot: ESP-IDF v6.0-dev-2810-g800f141f94 2nd stage bootloader
I (1849) boot: compile time Oct 13 2025 16:45:52
I (1853) boot: Multicore bootloader
I (3706) boot: chip revision: v3.0
I (3710) boot.esp32: SPI Speed      : 40MHz
I (3710) boot.esp32: SPI Mode       : DIO
I (3711) boot.esp32: SPI Flash Size : 2MB
I (3966) boot: Enabling RNG early entropy source...
I (4105) boot: Partition Table:
I (4109) boot: ## Label            Usage          Type ST Offset   Length
I (4109) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (4110) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (4111) boot:  2 factory          factory app      00 00 00010000 00100000
I (4244) boot: End of partition table
I (5921) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09a30h ( 39472) map
I (6360) esp_image: segment 1: paddr=00019a58 vaddr=3ffb0000 size=02608h (  9736) load
I (6783) esp_image: segment 2: paddr=0001c068 vaddr=40080000 size=03fb0h ( 16304) load
I (7307) esp_image: segment 3: paddr=00020020 vaddr=400d0020 size=115c0h ( 71104) map
I (7784) esp_image: segment 4: paddr=000315e8 vaddr=40083fb0 size=06f54h ( 28500) load
I (8470) esp_image: segment 5: paddr=00038544 vaddr=50000000 size=00024h (    36) load
I (9799) boot: Loaded app from partition at offset 0x10000
I (9800) boot: Disabling RNG early entropy source...
I (9967) cpu_start: Multicore app
I (19095) cpu_start: GPIO 3 and 1 are used as console UART I/O pins
I (19104) cpu_start: Pro cpu start user code
I (19105) cpu_start: cpu freq: 160000000 Hz
I (19105) app_init: Application information:
I (19106) app_init: Project name:     lab6_2_multiple_files
I (19106) app_init: App version:      1
I (19107) app_init: Compile time:     Oct 13 2025 16:49:36
I (19108) app_init: ELF file SHA256:  c97b7cde4...
I (19108) app_init: ESP-IDF:          v6.0-dev-2810-g800f141f94
I (19109) efuse_init: Min chip rev:     v0.0
I (19113) efuse_init: Max chip rev:     v3.99
I (19114) efuse_init: Chip rev:         v3.0
I (19127) heap_init: Initializing. RAM available for dynamic allocation:
I (19129) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (19130) heap_init: At 3FFB2EE0 len 0002D120 (180 KiB): DRAM
I (19131) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (19134) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (19135) heap_init: At 4008AF04 len 000150FC (84 KiB): IRAM
I (19485) spi_flash: detected chip: winbond
I (19555) spi_flash: flash io: dio
I (19614) main_task: Started on CPU0
I (19644) main_task: Calling app_main()
I (19644) MAIN: 🚀 Lab 6.2: Multiple Source Files Demo
I (19644) MAIN: 📍 Main function from file: ./main/lab6_2_multiple_files.c, line: 14
I (19664) MAIN: ESP-IDF Version: v6.0-dev-2810-g800f141f94
I (19664) SENSOR: 🔧 Sensor initialized from file: ./main/sensor.c, line: 12
I (19664) SENSOR: 📡 Sensor module ready for operation
I (19664) DISPLAY: 🖥️  Display initialized from file: ./main/display.c, line: 9
I (19664) DISPLAY: 💡 Display module ready
I (19664) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (19664) DISPLAY: 📺 Message: System Starting...
I (19664) MAIN: === Loop 0 ===
I (19664) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (19664) DISPLAY: ✨ Display ready for new content
I (19664) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (19664) SENSOR: 🌡️  Temperature: 31.1°C
I (19764) SENSOR: 💧 Humidity: 80.8%
I (19764) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (19824) DISPLAY: 📈 Value 1: 26.50
I (19824) DISPLAY: 📉 Value 2: 61.00
I (21824) MAIN: === Loop 1 ===
I (21824) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (21824) DISPLAY: ✨ Display ready for new content
I (21824) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (21824) SENSOR: 🌡️  Temperature: 27.0°C
I (21824) SENSOR: 💧 Humidity: 77.8%
I (21844) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (21844) DISPLAY: 📈 Value 1: 27.50
I (21844) DISPLAY: 📉 Value 2: 62.00
I (23844) MAIN: === Loop 2 ===
I (23844) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (23844) DISPLAY: ✨ Display ready for new content
I (23844) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (23844) SENSOR: 🌡️  Temperature: 33.8°C
I (23844) SENSOR: 💧 Humidity: 66.1%
I (23844) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (23844) DISPLAY: 📈 Value 1: 28.50
I (23844) DISPLAY: 📉 Value 2: 63.00
I (23854) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (23854) SENSOR: 📈 All sensors operating normally
I (23854) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (23854) DISPLAY: 📺 Message: Status Check Complete
I (25854) MAIN: === Loop 3 ===
I (25854) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (25854) DISPLAY: ✨ Display ready for new content
I (25854) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (25854) SENSOR: 🌡️  Temperature: 31.0°C
I (25854) SENSOR: 💧 Humidity: 90.2%
I (25854) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (25854) DISPLAY: 📈 Value 1: 29.50
I (25854) DISPLAY: 📉 Value 2: 64.00
I (27854) MAIN: === Loop 4 ===
I (27854) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (27854) DISPLAY: ✨ Display ready for new content
I (27854) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (27854) SENSOR: 🌡️  Temperature: 27.7°C
I (27854) SENSOR: 💧 Humidity: 97.4%
I (27854) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (27854) DISPLAY: 📈 Value 1: 30.50
I (27854) DISPLAY: 📉 Value 2: 65.00
I (29854) MAIN: === Loop 5 ===
I (29854) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (29854) DISPLAY: ✨ Display ready for new content
I (29854) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (29854) SENSOR: 🌡️  Temperature: 29.1°C
I (29854) SENSOR: 💧 Humidity: 61.9%
I (29854) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (29854) DISPLAY: 📈 Value 1: 31.50
I (29854) DISPLAY: 📉 Value 2: 66.00
I (29854) SENSOR: ✅ Sensor status check from file: ./main/sensor.c, line: 30
I (29854) SENSOR: 📈 All sensors operating normally
I (29854) DISPLAY: 📢 Displaying from file: ./main/display.c, line: 15
I (29864) DISPLAY: 📺 Message: Status Check Complete
I (31864) MAIN: === Loop 6 ===
I (31864) DISPLAY: 🧹 Screen cleared from file: ./main/display.c, line: 28
I (31864) DISPLAY: ✨ Display ready for new content
I (31864) SENSOR: 📊 Reading sensor data from file: ./main/sensor.c, line: 18
I (31864) SENSOR: 🌡️  Temperature: 33.7°C
I (31864) SENSOR: 💧 Humidity: 61.2%
I (31864) DISPLAY: 📊 Data display from file: ./main/display.c, line: 21
I (31864) DISPLAY: 📈 Value 1: 32.50
I (31864) DISPLAY: 📉 Value 2: 67.00

```


## คำถามทบถวน

1. **Multiple Source Files** : เหตุใดต้องแยก source code เป็นหลายไฟล์?: เหตุใดต้องแยก source code เป็นหลายไฟล์?

**ตอบ**  
  - เพราะทำให้โค้ดเป็นระเบียบ แก้ทีละส่วนได้ง่าย และแต่ละไฟล์รับผิดชอบหน้าที่ของตัวเอง

2. **CMakeLists.txt Management** : การเพิ่มไฟล์ source ใหม่ต้องแก้ไขอะไรบ้าง?

**ตอบ** 
  - ต้องเพิ่มชื่อไฟล์ใหม่ในส่วน SRCS เพื่อให้ระบบรู้ว่าต้อง compile รวมด้วย


3.**Header Files** : บทบาทของไฟล์ .h คืออะไร และทำไมต้องมี?

**ตอบ** 
  - ใช้ประกาศฟังก์ชันและตัวแปรให้ไฟล์อื่นเรียกใช้ได้ ช่วยแยกส่วนประกาศกับส่วนทำงานออกจากกัน


4. **Include Directories** : เหตุใด CMakeLists.txt ต้องระบุ INCLUDE_DIRS?

**ตอบ**  
  - เพราะต้องบอกให้ compiler รู้ว่าไฟล์ header (.h) อยู่ที่ไหน จะได้ include มาใช้ได้ถูกต้อง


5.**Git Ignore** : ไฟล์ .gitignore ช่วยอะไรในการจัดการ ESP32 project?


**ตอบ** 
  - ช่วยกันไฟล์ไม่สำคัญอย่าง build output หรือไฟล์ชั่วคราวไม่ให้ถูก push ขึ้น GitHub


6.**Task Management** : การใช้ FreeRTOS task ในโมดูล LED ช่วยอะไร?


**ตอบ** 
  - ทำให้ LED ทำงานแยกจากส่วนอื่นได้ เช่น กระพริบอิสระ โดยไม่รบกวนการทำงานของโค้ดหลัก


7.**Code Organization** : ข้อดีของการแยกโมดูล sensor, display, led เป็นไฟล์แยกคืออะไร?


**ตอบ**  
  - ทำให้เข้าใจง่าย แก้ไขหรือเพิ่มฟีเจอร์ได้เร็ว และแต่ละส่วนของระบบไม่รบกวนกัน
