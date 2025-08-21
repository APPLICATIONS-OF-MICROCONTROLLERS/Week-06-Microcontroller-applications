# Lab6_1_ผลการทดลอง

### การวิเคราะห์ Build Output (ใน Docker Container)
#### ดูขนาด binary


#### บันทึกภาพตาราง ใส่ในไฟล์ส่งงาน
```bash
                     Memory Type Usage Summary
┏━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Memory Type/Section   ┃ Used [bytes] ┃ Used [%] ┃ Remain [bytes] ┃ Total [bytes] ┃
┡━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ Flash Code            │        61286 │          │                │               │
│    .text              │        61286 │          │                │               │
│ IRAM                  │        53139 │    40.54 │          77933 │        131072 │
│    .text              │        52111 │    39.76 │                │               │
│    .vectors           │         1028 │     0.78 │                │               │
│ Flash Data            │        38532 │          │                │               │
│    .rodata            │        38276 │          │                │               │
│    .appdesc           │          256 │          │                │               │
│ DRAM                  │        11948 │     6.61 │         168788 │        180736 │
│    .data              │         9700 │     5.37 │                │               │
│    .bss               │         2248 │     1.24 │                │               │
│ RTC SLOW              │           60 │     0.73 │           8132 │          8192 │
│    .force_slow        │           36 │     0.44 │                │               │
│    .rtc_slow_reserved │           24 │     0.29 │                │               │
└───────────────────────┴──────────────┴──────────┴────────────────┴───────────────┘
Total image size: 162693 bytes (.bin may be padded larger)
```
---
#### แล้วแนบไฟล์ size-components.txt ในโฟลเดอร์ส่งงาน
[size-components.txt](Lab6/lab6_1_basic_build/size-components.txt)

---
#### แล้วแนบไฟล์ size-files.txt ในโฟลเดอร์ส่งงาน
[size-files.txt](Lab6/lab6_1_basic_build/size-files.txt)

---
### การ Flash และทดสอบ (ต้องออกจาก Docker หรือใช้ QEMU)
```bash
idf.py qemu 
```
```bash
root@b5315d47584d:/project/lab6_1_basic_build# idf.py qemu
Adding "qemu"'s dependency "all" to list of commands with default set of options.
Executing action: all (aliases: build)
Running ninja in directory /project/lab6_1_basic_build/build
Executing "ninja all"...
[1/4] cd /project/lab6_1_basic_build/build && /opt/esp/python_env/idf6.0_py3.12_env/bin...tion_table/partition-table.bin /project/lab6_1_basic_build/build/lab6_1_basic_build.bin 
lab6_1_basic_build.bin binary size 0x27c00 bytes. Smallest app partition is 0x100000 bytes. 0xd8400 bytes (84%) free.
[1/1] cd /project/lab6_1_basic_build/build/bootloader && /opt/esp/python_env/idf6.0_py3...et 0x8000 bootloader 0x1000 /project/lab6_1_basic_build/build/bootloader/bootloader.bin 
Bootloader binary size 0x6690 bytes. 0x970 bytes (8%) free.
[4/4] Completed 'bootloader'Executing action: qemu
Generating flash image: /project/lab6_1_basic_build/build/qemu_flash.bin
esptool.py --chip=esp32 merge_bin --output=/project/lab6_1_basic_build/build/qemu_flash.bin --fill-flash-size=2MB --flash_mode dio --flash_freq 40m --flash_size 2MB 0x1000 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 lab6_1_basic_build.bin
esptool.py v4.9.1
SHA digest in image updated
Wrote 0x200000 bytes to file /project/lab6_1_basic_build/build/qemu_flash.bin, ready to flash to offset 0x0
Generating efuse image: /project/lab6_1_basic_build/build/qemu_efuse.bin
Running qemu (fg): qemu-system-xtensa -M esp32 -m 4M -drive file=/project/lab6_1_basic_build/build/qemu_flash.bin,if=mtd,format=raw -drive file=/project/lab6_1_basic_build/build/qemu_efuse.bin,if=none,format=raw,id=efuse -global driver=nvram.esp32.efuse,property=drive,value=efuse -global driver=timer.esp32.timg,property=wdt_disable,value=true -nic user,model=open_eth -nographic -serial mon:stdio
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
I (960) boot: ESP-IDF v6.0-dev-1489-g4e036983a7 2nd stage bootloader
I (962) boot: compile time Aug 21 2025 13:42:25
I (962) boot: Multicore bootloader
I (1368) boot: chip revision: v3.0
I (1371) boot.esp32: SPI Speed      : 40MHz
I (1371) boot.esp32: SPI Mode       : DIO
I (1372) boot.esp32: SPI Flash Size : 2MB
I (1422) boot: Enabling RNG early entropy source...
I (1475) boot: Partition Table:
I (1475) boot: ## Label            Usage          Type ST Offset   Length
I (1476) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (1477) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (1478) boot:  2 factory          factory app      00 00 00010000 00100000
I (1527) boot: End of partition table
I (1878) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09684h ( 38532) map
I (2066) esp_image: segment 1: paddr=000196ac vaddr=3ffb0000 size=025e4h (  9700) load
I (2287) esp_image: segment 2: paddr=0001bc98 vaddr=40080000 size=04380h ( 17280) load
I (2479) esp_image: segment 3: paddr=00020020 vaddr=400d0020 size=0ef68h ( 61288) map
I (2674) esp_image: segment 4: paddr=0002ef90 vaddr=40084380 size=08c14h ( 35860) load
I (2859) esp_image: segment 5: paddr=00037bac vaddr=50000000 size=00024h (    36) load
I (3487) boot: Loaded app from partition at offset 0x10000
I (3487) boot: Disabling RNG early entropy source...
I (3563) cpu_start: Multicore app
I (6692) cpu_start: GPIO 3 and 1 are used as console UART I/O pins
I (6698) cpu_start: Pro cpu start user code
I (6700) cpu_start: cpu freq: 160000000 Hz
I (6701) app_init: Application information:
I (6702) app_init: Project name:     lab6_1_basic_build
I (6703) app_init: App version:      1
I (6703) app_init: Compile time:     Aug 21 2025 13:42:04
I (6704) app_init: ELF file SHA256:  721e6b85f...
I (6704) app_init: ESP-IDF:          v6.0-dev-1489-g4e036983a7
I (6705) efuse_init: Min chip rev:     v0.0
I (6705) efuse_init: Max chip rev:     v3.99
I (6705) efuse_init: Chip rev:         v3.0
I (6707) heap_init: Initializing. RAM available for dynamic allocation:
I (6709) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (6710) heap_init: At 3FFB2EB0 len 0002D150 (180 KiB): DRAM
I (6710) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (6711) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (6712) heap_init: At 4008CF94 len 0001306C (76 KiB): IRAM
I (6788) spi_flash: detected chip: winbond
I (6793) spi_flash: flash io: dio
I (6813) main_task: Started on CPU0
I (6823) main_task: Calling app_main()
I (6823) LAB6_1: Lab 6.1: Basic ESP32 Project Structure
I (6823) LAB6_1: ESP-IDF Version: v6.0-dev-1489-g4e036983a7
I (6823) LAB6_1: Free heap size: 304628 bytes
I (6823) LAB6_1: Build system test - Counter: 0
I (8823) LAB6_1: Build system test - Counter: 1
I (10823) LAB6_1: Build system test - Counter: 2
I (12823) LAB6_1: Build system test - Counter: 3
I (14823) LAB6_1: Build system test - Counter: 4
I (16823) LAB6_1: Build system test - Counter: 5
I (18823) LAB6_1: Build system test - Counter: 6
I (20823) LAB6_1: Build system test - Counter: 7
I (22823) LAB6_1: Build system test - Counter: 8
I (24823) LAB6_1: Build system test - Counter: 9
I (26823) LAB6_1: Build system test - Counter: 10
I (28823) LAB6_1: Build system test - Counter: 11
I (30823) LAB6_1: Build system test - Counter: 12
I (32823) LAB6_1: Build system test - Counter: 13
I (34823) LAB6_1: Build system test - Counter: 14
I (36823) LAB6_1: Build system test - Counter: 15
I (38823) LAB6_1: Build system test - Counter: 16
I (40823) LAB6_1: Build system test - Counter: 17
I (42823) LAB6_1: Build system test - Counter: 18
I (44823) LAB6_1: Build system test - Counter: 19
I (46823) LAB6_1: Build system test - Counter: 20
I (48823) LAB6_1: Build system test - Counter: 21
I (50823) LAB6_1: Build system test - Counter: 22
I (52823) LAB6_1: Build system test - Counter: 23
I (54823) LAB6_1: Build system test - Counter: 24
I (56823) LAB6_1: Build system test - Counter: 25
I (58823) LAB6_1: Build system test - Counter: 26
I (60823) LAB6_1: Build system test - Counter: 27
I (62823) LAB6_1: Build system test - Counter: 28
I (64823) LAB6_1: Build system test - Counter: 29
I (66823) LAB6_1: Build system test - Counter: 30
I (68823) LAB6_1: Build system test - Counter: 31
I (70823) LAB6_1: Build system test - Counter: 32
I (72823) LAB6_1: Build system test - Counter: 33
I (74823) LAB6_1: Build system test - Counter: 34
I (76823) LAB6_1: Build system test - Counter: 35
I (78823) LAB6_1: Build system test - Counter: 36
I (80823) LAB6_1: Build system test - Counter: 37
I (82823) LAB6_1: Build system test - Counter: 38
I (84823) LAB6_1: Build system test - Counter: 39
I (86823) LAB6_1: Build system test - Counter: 40
I (88823) LAB6_1: Build system test - Counter: 41
I (90823) LAB6_1: Build system test - Counter: 42
I (92823) LAB6_1: Build system test - Counter: 43
I (94823) LAB6_1: Build system test - Counter: 44
I (96823) LAB6_1: Build system test - Counter: 45
I (98823) LAB6_1: Build system test - Counter: 46
I (100823) LAB6_1: Build system test - Counter: 47
I (102823) LAB6_1: Build system test - Counter: 48
I (104823) LAB6_1: Build system test - Counter: 49
I (106823) LAB6_1: Build system test - Counter: 50
```

## การทดลองเพิ่มเติม
### เพิ่ม Build Information (ใน Docker Container)

บันทึกผลการ simulate ในโฟลเดอร์ส่งงาน
```bash
root@4d9584306f40:/project/lab6_1_basic_build# idf.py qemu
Adding "qemu"'s dependency "all" to list of commands with default set of options.
Executing action: all (aliases: build)
Running ninja in directory /project/lab6_1_basic_build/build
Executing "ninja all"...
[1/1] cd /project/lab6_1_basic_build/build/bootloader && /opt/esp/python_env/idf6.0_py3...et 0x8000 bootloader 0x1000 /project/lab6_1_basic_build/build/bootloader/bootloader.bin 
Bootloader binary size 0x6690 bytes. 0x970 bytes (8%) free.
[8/9] Generating binary image from built executable
esptool.py v4.9.1
Creating esp32 image...
Merged 2 ELF sections
Successfully created esp32 image.
Generated /project/lab6_1_basic_build/build/lab6_1_basic_build.bin
[9/9] cd /project/lab6_1_basic_build/build && /opt/esp/python_env/idf6.0_py3.12_env/bin...tion_table/partition-table.bin /project/lab6_1_basic_build/build/lab6_1_basic_build.bin 
lab6_1_basic_build.bin binary size 0x27d50 bytes. Smallest app partition is 0x100000 bytes. 0xd82b0 bytes (84%) free.
Executing action: qemu
Generating flash image: /project/lab6_1_basic_build/build/qemu_flash.bin
esptool.py --chip=esp32 merge_bin --output=/project/lab6_1_basic_build/build/qemu_flash.bin --fill-flash-size=2MB --flash_mode dio --flash_freq 40m --flash_size 2MB 0x1000 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 lab6_1_basic_build.bin
esptool.py v4.9.1
SHA digest in image updated
Wrote 0x200000 bytes to file /project/lab6_1_basic_build/build/qemu_flash.bin, ready to flash to offset 0x0
Using existing efuse image: /project/lab6_1_basic_build/build/qemu_efuse.bin
Running qemu (fg): qemu-system-xtensa -M esp32 -m 4M -drive file=/project/lab6_1_basic_build/build/qemu_flash.bin,if=mtd,format=raw -drive file=/project/lab6_1_basic_build/build/qemu_efuse.bin,if=none,format=raw,id=efuse -global driver=nvram.esp32.efuse,property=drive,value=efuse -global driver=timer.esp32.timg,property=wdt_disable,value=true -nic user,model=open_eth -nographic -serial mon:stdio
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
I (961) boot: ESP-IDF v6.0-dev-1489-g4e036983a7 2nd stage bootloader
I (963) boot: compile time Aug 21 2025 13:42:25
I (964) boot: Multicore bootloader
I (1335) boot: chip revision: v3.0
I (1338) boot.esp32: SPI Speed      : 40MHz
I (1338) boot.esp32: SPI Mode       : DIO
I (1338) boot.esp32: SPI Flash Size : 2MB
I (1388) boot: Enabling RNG early entropy source...
I (1438) boot: Partition Table:
I (1438) boot: ## Label            Usage          Type ST Offset   Length
I (1439) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (1440) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (1440) boot:  2 factory          factory app      00 00 00010000 00100000
I (1485) boot: End of partition table
I (1858) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=09734h ( 38708) map
I (2055) esp_image: segment 1: paddr=0001975c vaddr=3ffb0000 size=025e4h (  9700) load
I (2260) esp_image: segment 2: paddr=0001bd48 vaddr=40080000 size=042d0h ( 17104) load
I (2459) esp_image: segment 3: paddr=00020020 vaddr=400d0020 size=0f010h ( 61456) map
I (2655) esp_image: segment 4: paddr=0002f038 vaddr=400842d0 size=08cc4h ( 36036) load
I (2849) esp_image: segment 5: paddr=00037d04 vaddr=50000000 size=00024h (    36) load
I (3411) boot: Loaded app from partition at offset 0x10000
I (3412) boot: Disabling RNG early entropy source...
I (3510) cpu_start: Multicore app
I (6578) cpu_start: GPIO 3 and 1 are used as console UART I/O pins
I (6584) cpu_start: Pro cpu start user code
I (6585) cpu_start: cpu freq: 160000000 Hz
I (6585) app_init: Application information:
I (6586) app_init: Project name:     lab6_1_basic_build
I (6586) app_init: App version:      1
I (6587) app_init: Compile time:     Aug 21 2025 13:42:04
I (6587) app_init: ELF file SHA256:  7c742fa00...
I (6588) app_init: ESP-IDF:          v6.0-dev-1489-g4e036983a7
I (6588) efuse_init: Min chip rev:     v0.0
I (6589) efuse_init: Max chip rev:     v3.99
I (6589) efuse_init: Chip rev:         v3.0
I (6591) heap_init: Initializing. RAM available for dynamic allocation:
I (6593) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (6594) heap_init: At 3FFB2EB0 len 0002D150 (180 KiB): DRAM
I (6594) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (6596) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (6598) heap_init: At 4008CF94 len 0001306C (76 KiB): IRAM
I (6662) spi_flash: detected chip: winbond
I (6668) spi_flash: flash io: dio
I (6686) main_task: Started on CPU0
I (6696) main_task: Calling app_main()
I (6696) LAB1: === Build Information ===
I (6696) LAB1: Project Name: lab6_1_basic_build
I (6696) LAB1: ESP-IDF Version: v6.0-dev-1489-g4e036983a7
I (6706) LAB1: Compile Date: Aug 21 2025
I (6706) LAB1: Compile Time: 14:04:33
I (6706) LAB1: Chip Model: esp32
I (6706) LAB1: Free Heap: 304628 bytes
I (6706) LAB1: Running... Counter: 0
I (7706) LAB1: Running... Counter: 1
I (8706) LAB1: Running... Counter: 2
I (9706) LAB1: Running... Counter: 3
I (10706) LAB1: Running... Counter: 4
I (11706) LAB1: Running... Counter: 5
I (12706) LAB1: Running... Counter: 6
I (13706) LAB1: Running... Counter: 7
I (14706) LAB1: Running... Counter: 8
I (15706) LAB1: Running... Counter: 9
I (15706) LAB1: Current free heap: 304628 bytes
I (16706) LAB1: Running... Counter: 10
I (17706) LAB1: Running... Counter: 11
I (18706) LAB1: Running... Counter: 12
I (19706) LAB1: Running... Counter: 13
I (20706) LAB1: Running... Counter: 14
I (21706) LAB1: Running... Counter: 15
I (22706) LAB1: Running... Counter: 16
I (23706) LAB1: Running... Counter: 17
I (24706) LAB1: Running... Counter: 18
I (25706) LAB1: Running... Counter: 19
I (25706) LAB1: Current free heap: 304628 bytes
I (26706) LAB1: Running... Counter: 20
I (27706) LAB1: Running... Counter: 21
I (28706) LAB1: Running... Counter: 22
I (29706) LAB1: Running... Counter: 23
I (30706) LAB1: Running... Counter: 24
I (31706) LAB1: Running... Counter: 25
I (32706) LAB1: Running... Counter: 26
I (33706) LAB1: Running... Counter: 27
I (34706) LAB1: Running... Counter: 28
I (35706) LAB1: Running... Counter: 29
I (35706) LAB1: Current free heap: 304628 bytes
I (36706) LAB1: Running... Counter: 30
I (37706) LAB1: Running... Counter: 31
I (38706) LAB1: Running... Counter: 32
I (39706) LAB1: Running... Counter: 33
I (40706) LAB1: Running... Counter: 34
I (41706) LAB1: Running... Counter: 35
I (42706) LAB1: Running... Counter: 36
I (43706) LAB1: Running... Counter: 37
I (44706) LAB1: Running... Counter: 38
I (45706) LAB1: Running... Counter: 39
I (45706) LAB1: Current free heap: 304628 bytes
I (46706) LAB1: Running... Counter: 40
I (47706) LAB1: Running... Counter: 41
I (48706) LAB1: Running... Counter: 42
I (49706) LAB1: Running... Counter: 43
I (50706) LAB1: Running... Counter: 44
I (51706) LAB1: Running... Counter: 45
I (52706) LAB1: Running... Counter: 46
I (53706) LAB1: Running... Counter: 47
I (54706) LAB1: Running... Counter: 48
I (55706) LAB1: Running... Counter: 49
I (55706) LAB1: Current free heap: 304628 bytes
I (56706) LAB1: Running... Counter: 50
I (57706) LAB1: Running... Counter: 51
I (58706) LAB1: Running... Counter: 52
I (59706) LAB1: Running... Counter: 53
I (60706) LAB1: Running... Counter: 54
I (61706) LAB1: Running... Counter: 55
I (62706) LAB1: Running... Counter: 56
I (63706) LAB1: Running... Counter: 57
I (64706) LAB1: Running... Counter: 58
I (65706) LAB1: Running... Counter: 59
I (65706) LAB1: Current free heap: 304628 bytes
```