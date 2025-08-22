## 🔍 คำถามทบทวน

### 1. **Docker vs Native Setup**: อธิบายข้อดีของการใช้ Docker เปรียบเทียบกับการติดตั้ง ESP-IDF บน host system

- Docker: ติดตั้งง่าย (มีทุกอย่างพร้อม), ทำงานได้เหมือนกันทุกเครื่อง, ไม่ต้องยุ่งกับ dependency บน host
- Native: เร็วกว่า, ใช้ resource น้อยกว่า, แต่ติดตั้งยากกว่าและอาจเจอปัญหา dependency

### 2. **Build Process**: อธิบายขั้นตอนการ build ของ ESP-IDF ใน Docker container ตั้งแต่ source code จนได้ binary

1. Source code + CMakeLists.txt เข้า container
2. cmake สร้าง build system
3. ninja หรือ make compile source → object files
4. Linker รวมไฟล์ → ได้ binary (.elf, .bin)
5. esptool.py ใช้ binary ไป flash ลง ESP32

### 3. **CMake Files**: บทบาทของไฟล์ CMakeLists.txt แต่ละไฟล์คืออะไร และทำงานอย่างไรใน Docker environment?

- Top-level CMakeLists.txt: ตั้งค่าโปรเจค (ชื่อ, เวอร์ชัน, SDK)
- Component CMakeLists.txt: บอก source (.c), header (.h), include dirs ของโมดูล
- ใน Docker: ใช้งานเหมือน native เพียงแต่ทำงานใน container ที่มี ESP-IDF พร้อมแล้ว

### 4. **Git Ignore**: ไฟล์ .gitignore มีความสำคัญอย่างไรสำหรับ ESP32 project development?

- กันไม่ให้ commit ไฟล์ build (/build/), binary (.elf, .bin), ไฟล์ชั่วคราว
- ทำให้ repo สะอาด และ clone ไปเครื่องอื่น build ได้ทันที

### 5. **Container Persistence**: ข้อมูลใดบ้างที่จะหายไปเมื่อ restart container และข้อมูลใดที่จะอยู่ต่อ?

- หายไปเมื่อ restart/remove: build cache, temporary files, environment ที่ไม่ mount ออกมา
- อยู่ต่อได้ ถ้า mount: source code (โฟลเดอร์ที่ bind mount), git repo, config ที่เก็บใน volume

### 6. **Development Workflow**: เปรียบเทียบ workflow การพัฒนาระหว่างการใช้ Docker กับการทำงานบน native system

Docker:
- Pros: Setup ง่าย, environment เหมือนกันทุกที่, ทำงานเป็นทีมสะดวก
- Cons: ช้ากว่านิดหน่อย, ต้องเข้า container ทุกครั้งที่จะ build

Native:
- Pros: Build เร็ว, integrate กับเครื่องง่าย
- Cons: ติดตั้งยุ่งยาก, dependency พังง่าย, ย้ายเครื่องลำบาก