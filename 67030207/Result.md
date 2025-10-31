🔍 คำถามทบทวน 6_1

1.Docker vs Native Setup: อธิบายข้อดีของการใช้ Docker เปรียบเทียบกับการติดตั้ง ESP-IDF บน host system
Docker เหมาะกับทีมและการพัฒนาแบบหลายโปรเจกต์/หลายเวอร์ชัน 
Native เหมาะกับผู้ที่ต้องการ build บ่อย ๆ และ optimize ประสิทธิภาพสูงสุด

2.Build Process: อธิบายขั้นตอนการ build ของ ESP-IDF ใน Docker container ตั้งแต่ source code จนได้ binary
2.1Source Code
-อยู่ใน volume ที่ mount เข้ามา เช่น ./project → /project
-Docker ใช้ environment ที่มี toolchain (เช่น xtensa-esp32-elf-gcc) และ IDF ติดตั้งไว้แล้ว
2.2CMake Configuration
-idf.py build เรียก cmake เพื่ออ่าน CMakeLists.txt
-ตรวจสอบ target (เช่น esp32, esp32s3)
-สร้างไฟล์ build system ในโฟลเดอร์ build/
2.3Compile
-CMake เรียก ninja หรือ make เพื่อ compile ทุก source file
-Output intermediate object files (.o) และ libraries (.a)
2.4Link
-รวม object files ทั้งหมดเป็น binary (.elf)
2.5Generate Flash Files
-แปลง .elf → .bin หลายไฟล์ (bootloader, partition table, app binary)
2.6output
-ไฟล์สำคัญอยู่ใน build/ เช่น project.elf,project.bin,bootloader.bin,partition-table.bin

3.CMake Files: บทบาทของไฟล์ CMakeLists.txt แต่ละไฟล์คืออะไร และทำงานอย่างไรใน Docker environment?
| ไฟล์                                  | บทบาท                                                                | การทำงานใน Docker                                                   |
| ------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **/project/CMakeLists.txt**           | ไฟล์หลักของโปรเจกต์ เรียก `idf_build_process()` เพื่อเริ่มระบบ build | Docker จะใช้ไฟล์นี้เป็น entry point ของ build                       |
| **/project/main/CMakeLists.txt**      | กำหนด source code หลัก (`src/*.c`), สร้าง target ของแอป              | Docker อ่านไฟล์นี้ระหว่างขั้นตอน `cmake`                            |
| **/components/<name>/CMakeLists.txt** | ใช้เมื่อมี component แยก เช่น driver, library                        | Docker รวมทุก component เข้า build system                           |
| **ESP-IDF core CMake files**          | อยู่ใน `/opt/esp/idf/tools/cmake` (ภายใน container)                  | ควบคุม logic ทั้งหมด เช่น การสร้าง binary, partition, linker script |

4.Git Ignore: ไฟล์ .gitignore มีความสำคัญอย่างไรสำหรับ ESP32 project development?
-ลดขนาด repo
-ป้องกัน conflict ของไฟล์ build
-เก็บเฉพาะ source code และ configuration ที่จำเป็น

5.Container Persistence: ข้อมูลใดบ้างที่จะหายไปเมื่อ restart container และข้อมูลใดที่จะอยู่ต่อ?
| ประเภทข้อมูล                                | อยู่ต่อหลัง restart         | คำอธิบาย                                               |
| ------------------------------------------- | --------------------------- | ------------------------------------------------------ |
| **Source code (mount volume)**              | ✅ อยู่ต่อ                   | เพราะ mount จาก host เช่น `./project:/project`         |
| **Build output (ใน volume)**                | ✅ ถ้าอยู่ใน volume เดียวกัน | เช่น `build/` อยู่ใน project เดียวกับ source           |
| **Package ที่ติดตั้งเพิ่มใน container**     | ❌ หายไป                     | เพราะ container ใหม่ถูกสร้างจาก image เดิม (stateless) |
| **Environment variables ที่ตั้งใน session** | ❌ หายไป                     | ต้องกำหนดใน `Dockerfile` หรือ `.env`                   |
| **Logs หรือ temp files ใน container**       | ❌ หายไป                     | เก็บใน memory ของ container                            |

6.Development Workflow: เปรียบเทียบ workflow การพัฒนาระหว่างการใช้ Docker กับการทำงานบน native system
| ขั้นตอน                  | Docker Workflow                               | Native Workflow                         |
| ------------------------ | --------------------------------------------- | --------------------------------------- |
| **เริ่มต้นโปรเจกต์**     | `docker-compose up` → `idf.py create-project` | ติดตั้ง IDF, export PATH, สร้างโปรเจกต์ |
| **Build**                | `docker exec <container> idf.py build`        | `idf.py build`                          |
| **Flash (เชื่อม ESP32)** | ต้อง mount พอร์ต `/dev/ttyUSBx`               | ใช้พอร์ตตรงจากเครื่อง                   |
| **Debug / Monitor**      | `docker exec -it ... idf.py monitor`          | `idf.py monitor`                        |
| **อัปเดตเวอร์ชัน IDF**   | เปลี่ยน image version เช่น `esp-idf:v5.2`     | ต้อง re-install และตั้งค่า PATH ใหม่    |
| **ทำงานเป็นทีม**         | ทุกคนใช้ environment เดียวกันผ่าน Docker      | ต้องจัดการเวอร์ชันของแต่ละเครื่องเอง    |

🔍 คำถามทบทวน 6_2

1.Multiple Source Files: เหตุใดต้องแยก source code เป็นหลายไฟล์?
-การแยกไฟล์คือ “การจัดระเบียบความคิดของนักพัฒนาให้กลายเป็นโครงสร้างที่คอมไพล์ได้อย่างเป็นระบบ”

2.CMakeLists.txt Management: การเพิ่มไฟล์ source ใหม่ต้องแก้ไขอะไรบ้าง?
เมื่อคุณเพิ่มไฟล์ใหม่ เช่น sensor.c → ต้องให้ CMake รู้ว่าไฟล์นี้ต้องถูก compile
🔧 วิธีเพิ่ม:
ใน main/CMakeLists.txt
idf_component_register(
    SRCS "main.c" "led.c" "sensor.c" "display.c"
    INCLUDE_DIRS "."
)
SRCS คือรายชื่อไฟล์ source (.c) ที่จะ compile
เมื่อเพิ่มไฟล์ใหม่ → ต้องเพิ่มชื่อไฟล์เข้าใน list นี้
💡 ถ้าโมดูลเยอะมาก:
สามารถใช้ตัวแปรหรือ wildcard ได้ เช่น:
file(GLOB SRC_FILES "*.c")
idf_component_register(SRCS ${SRC_FILES} INCLUDE_DIRS ".")

3.Header Files: บทบาทของไฟล์ .h คืออะไร และทำไมต้องมี?
✅ ข้อดีของการมี header file:
-ทำให้โค้ด โมดูลาร์ (modular) — ไฟล์อื่นไม่ต้องรู้รายละเอียดภายใน
-ลดการเขียนซ้ำ (reuse code)
-ช่วยให้ compiler ตรวจสอบชนิดข้อมูลได้ (type checking)
-ป้องกัน error จากการประกาศฟังก์ชันผิดพลาด

4.Include Directories: เหตุใด CMakeLists.txt ต้องระบุ INCLUDE_DIRS?
-INCLUDE_DIRS คือเส้นทางที่ compiler ใช้ในการ “มองหา” ไฟล์ header ที่ต้องใช้

5.Git Ignore: ไฟล์ .gitignore ช่วยอะไรในการจัดการ ESP32 project?
ประโยชน์:
-ลดขนาดของ repository
-ป้องกันการ commit ไฟล์ binary ที่ไม่จำเป็น
-ทำให้ repo สะอาด เหลือแต่ source code และ configuration ที่สำคัญ

6.Task Management: การใช้ FreeRTOS task ในโมดูล LED ช่วยอะไร?
-การใช้ task ในโมดูล LED ช่วยให้ระบบทำงานพร้อมกันหลายอย่าง โดยไม่ต้องใช้ delay ยาว ๆ ที่ block CPU

7.Code Organization: ข้อดีของการแยกโมดูล sensor, display, led เป็นไฟล์แยกคืออะไร?
✅ ข้อดีรวม:
-เพิ่มความ ยืดหยุ่น (flexibility)
-ปรับแต่ง/เปลี่ยนโมดูลใดก็ได้โดยไม่กระทบส่วนอื่น
-ง่ายต่อการทดสอบ (unit testing)
-ทำงานเป็นทีมได้ง่าย — แต่ละคนดูแลโมดูลของตนเอง

💡 บันทึกผลการทดลอง

ขั้นตอนที่ 1 (เฉพาะ sensor.c):
จำนวนไฟล์ source: 2
ขนาด binary: 163273 bytes
การทำงาน: อ่านค่าจากเซ็นเซอร์และพิมพ์ใน Serial Monitor

ขั้นตอนที่ 2 (เพิ่ม display.c):
จำนวนไฟล์ source: 3
ขนาด binary: 163981 bytes
การทำงาน: อ่านค่า sensor แล้วแสดงบนจอ

ขั้นตอนที่ 3 (เพิ่ม led.c):
จำนวนไฟล์ source: 4
ขนาด binary: 165,301 bytes
การทำงาน: อ่านค่า sensor → แสดงผลบนจอ → กระพริบ LED

สังเกต:
การเพิ่มไฟล์ source ส่งผลต่อขนาด binary อย่างไร?
Ans: เมื่อมีการเพิ่มไฟล์ source (.c) เช่น display.c และ led.c เข้าไปในโปรเจกต์ จะทำให้ขนาด binary เพิ่มขึ้นตามเนื้อหาที่เพิ่ม เช่น ฟังก์ชัน, ตัวแปร, และโค้ดที่ต้อง compile
LED กะพริบทุกกี่วินาที?
Ans: LED จะกะพริบ ทุก 3 วินาที
แต่ละโมดูลแสดงข้อมูล file และ line อย่างไร?
Ans: โมดูลต่างๆ จะใช้ FILE และ LINE เพื่อแสดงข้อมูลชื่อไฟล์และบรรทัดในข้อความ Log ซึ่งช่วยให้สามารถติดตามได้ว่าข้อความ Log มาจากส่วนใดของโค้ด