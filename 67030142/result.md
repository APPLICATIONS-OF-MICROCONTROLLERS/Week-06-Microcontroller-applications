# 📘 Lab 6 Summary

---
# 📘 Lab6_1 Result

![size](image.png)

![Result](image-1.png)

## 1) Docker vs Native

| แบบ | ข้อดี | ข้อสังเกต |
|-----|-------|-----------|
| **Docker** | - สภาพแวดล้อมคงที่<br>- ไม่รก host<br>- สลับเวอร์ชันง่าย<br>- เหมาะกับทีม/CI | - I/O อาจช้ากว่า<br>- ต้อง map serial |
| **Native** | - คอมไพล์เร็ว<br>- ต่ออุปกรณ์ง่าย<br>- IDE ใช้งานตรง | - เสี่ยง dependency ชนกัน<br>- สลับเวอร์ชันลำบาก |

---

## 2) Build Process ใน Docker
1. `idf.py build` → CMake configure (อ่าน `sdkconfig`, โหลด component)
2. Compile ด้วย Ninja + ccache
3. Link → `.elf`
4. Generate `.bin` (bootloader, partition, app)
5. Flash/Monitor (ต้อง map serial)

---

## 3) CMakeLists.txt
- **Root**: เริ่ม project, include ระบบ build IDF  
- **main/**: ลงทะเบียนไฟล์ `.c`/`.cpp` และ dependency  
- **IDF components**: วิธี build ไลบรารีระบบ  
> ใน Docker ทำงานเหมือน native ต่างกันแค่ path

---

## 4) `.gitignore`
- กันไฟล์ build/output/ไฟล์เฉพาะเครื่องเข้า git เช่น  
  `build/`, `*.bin`, `.vscode/`, `__pycache__/`

---

## 5) Container Persistence
- **อยู่ต่อ**: ไฟล์ใน bind mount/volume (source code, ccache ถ้าแมป)  
- **หาย**: ไฟล์ใน container layer ที่ไม่ใช่ volume, การติดตั้งเพิ่มที่ไม่ bake image

---

## 6) Workflow
- **Docker**: `docker run`/`compose` → แก้โค้ดบนโฮสต์ → `idf.py build flash` → reproducible เหมาะทีม/CI  
- **Native**: ติดตั้ง IDF บน host → build/flash ตรง → เร็ว, ง่ายต่ออุปกรณ์, เหมาะงานเดี่ยว

---

## 💡 บันทึกผลการทดลอง Lab 6_2

| ขั้นตอน | ไฟล์ Source | ขนาด Binary | การทำงาน |
|---------|-------------|-------------|-----------|
| **1** (sensor.c) | 2 | 163,253 bytes | อ่านค่าอุณหภูมิ/ความชื้นจาก sensor และแสดงบน console |
| **2** (+ display.c) | 3 | 163,981 bytes | แสดงค่าจาก sensor บนจอจำลอง |
| **3** (+ led.c) | 4 | 164,863 bytes | Task กระพริบ LED ทุก 3 วินาที และแสดงสถานะบนจอ |

---

## Lab 6_2:

1. **ทำไมต้องแยกหลายไฟล์?**  
   - โค้ดอ่านง่าย, แก้ไขสะดวก, แยกหน้าที่ชัด, ใช้ซ้ำได้
2. **เพิ่มไฟล์ใหม่ใน CMakeLists.txt ทำอย่างไร?**  
   - แก้ `main/CMakeLists.txt` → เพิ่มชื่อไฟล์ใน `SRCS`
3. **ไฟล์ .h ทำไมต้องมี?**  
   - ประกาศฟังก์ชัน/ตัวแปร ให้ไฟล์อื่นเรียกใช้, รองรับการคอมไพล์แยกไฟล์
4. **INCLUDE_DIRS คืออะไร?**  
   - บอกตำแหน่ง header ให้ compiler หาเจอ
5. **.gitignore ช่วยอะไร?**  
   - กันไฟล์ build/ชั่วคราว ไม่ให้เข้า repo
6. **FreeRTOS task ใน LED ทำไมใช้?**  
   - ให้ LED ทำงานขนานกับ loop หลัก, ไม่บล็อกการทำงานอื่น
7. **แยก sensor/display/led เป็นไฟล์แยกดีอย่างไร?**  
   - โค้ดชัดเจน, แก้ไขง่าย, ทำงานร่วมกันสะดวก
