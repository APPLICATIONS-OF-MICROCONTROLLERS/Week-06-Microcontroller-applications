## 🔍 คำถามทบทวน

### 1. **Multiple Source Files**: เหตุใดต้องแยก source code เป็นหลายไฟล์?

- เพื่อ แยกหน้าที่ของโค้ด (modularity) เช่น sensor จัดการอ่านค่า, display จัดการแสดงผล, led ควบคุมการกระพริบ ทำให้ โค้ดอ่านง่าย, ค้นหา/แก้ไขสะดวก ลดความซับซ้อน ของ main.c สามารถ นำโมดูลไปใช้ซ้ำ ในโปรเจคอื่น ๆ ได้

### 2. **CMakeLists.txt Management**: การเพิ่มไฟล์ source ใหม่ต้องแก้ไขอะไรบ้าง?

- ต้องเพิ่มชื่อไฟล์ .c ลงใน idf_component_register ถ้าไม่เพิ่ม → CMake จะไม่ compile ไฟล์นั้นเข้ามา ทำให้ build ไม่เจอฟังก์ชัน

### 3. **Header Files**: บทบาทของไฟล์ .h คืออะไร และทำไมต้องมี?

- ไฟล์ .h ใช้สำหรับ:ประกาศ ฟังก์ชัน (function prototypes) ที่ไฟล์อื่นจะเรียกใช้ ประกาศ ตัวแปร global / struct / macro

- ถ้าไม่มี .h → main.c จะไม่รู้จักฟังก์ชันของ sensor.c, display.c, led.c ทำให้การ เชื่อมโยงระหว่างโมดูล เป็นระบบ และป้องกันการเขียนโค้ดซ้ำ

### 4. **Include Directories**: เหตุใด CMakeLists.txt ต้องระบุ INCLUDE_DIRS?

- เพื่อบอก compiler ว่าจะหาไฟล์ .h ได้จากโฟลเดอร์ใดบ้าง เช่น INCLUDE_DIRS "." หมายถึงหา header ได้ในโฟลเดอร์ main/ ถ้าไม่ระบุ → คำสั่ง #include "sensor.h" อาจหาไฟล์ไม่เจอ

### 5. **Git Ignore**: ไฟล์ .gitignore ช่วยอะไรในการจัดการ ESP32 project?

- ใช้สำหรับ บอก Git ว่าไฟล์/โฟลเดอร์ไหนไม่ต้อง track เช่น:
    - ไฟล์ build (/build/)
    - ไฟล์ binary (*.bin, *.elf)
    - ไฟล์ชั่วคราวจาก VSCode, OS
- ช่วยให้ repository สะอาด, มีแต่ไฟล์โค้ดที่จำเป็น, clone มาครั้งใหม่ก็ build ได้

### 6. **Task Management**: การใช้ FreeRTOS task ในโมดูล LED ช่วยอะไร?

- ทำให้ LED กะพริบ แบบแยก thread จาก main task
- Main task ยังทำ sensor + display ได้โดยไม่ต้องรอ delay ของ LED
- ระบบมีความ responsive และ multitasking
- ตัวอย่าง: LED กระพริบทุก 3 วิ → แต่ sensor อ่านค่าได้ทุก 1 วิ โดยไม่ติดขัด

### 7. **Code Organization**: ข้อดีของการแยกโมดูล sensor, display, led เป็นไฟล์แยกคืออะไร?

- อ่านง่าย → ไม่ต้องเลื่อนหาโค้ดหลายร้อยบรรทัด
- แก้ไขสะดวก → ถ้า sensor error ก็แก้เฉพาะ sensor.c
- นำกลับมาใช้ซ้ำได้ → โมดูล LED หรือ Display นำไปใส่โปรเจคอื่นได้เลย
- ทำงานเป็นทีมง่าย → แต่ละคนรับผิดชอบไฟล์ของตัวเอง (เช่น เพื่อน A ทำ sensor, เพื่อน B ทำ display, เพื่อน C ทำ led)
- สอดคล้องกับแนวคิด OOP / SOLID → แยกความรับผิดชอบ (SRP) ออกจากกัน