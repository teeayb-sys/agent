[ayb_project_context (1).md](https://github.com/user-attachments/files/36767793/ayb_project_context.1.md)
# PROJECT_CONTEXT.md — AYB Virtual AI Office (3D Live Workflow Simulator)

เอกสารบริบทกลางสำหรับ **บริษัท อยุธยา สร้างบ้าน จำกัด (AYB)** เพื่อรักษาความต่อเนื่องของสถาปัตยกรรมระบบ ลิงก์แอปพลิเคชัน และการเชื่อมต่อ AI ข้ามสภาพแวดล้อม (Cloud AI / Local AI)

---

## 1. ภาพรวมและเทคโนโลยี (Technical Stack)
- **ไฟล์หลัก:** `index.html` (Standalone Single-File Application)
- **UI & Styling:** Tailwind CSS (Dark Cyber Theme), Google Fonts (`Kanit`, `JetBrains Mono`)
- **3D Engine:** Three.js (`r128`) + OrbitControls สำหรับจำลองห้องทำงาน 3 มิติทั้ง 6 ฝ่ายแบบ Isometric/360°
- **ระบบเชื่อมต่อข้อมูล:** Google Sheets Central Sync Engine (รองรับ Apps Script `/exec` และ CSV) สำหรับแท็บ `Daily_Report` และ `Progress`
- **กลไกวิเคราะห์สด:** Live Case Engine, 5M Bottleneck Detector, Overall Action Plan Checklist และ AYB Recovery Matrix

---

## 2. โครงสร้างโต๊ะทำงาน 3 มิติทั้ง 6 ฝ่าย & ลิงก์ระบบที่เชื่อมโยง

| ลำดับ/รหัสโต๊ะ | ฝ่าย / บทบาท | หน้าที่หลัก | ลิงก์ระบบ GitHub Pages ที่ผูกไว้ |
| :--- | :--- | :--- | :--- |
| **01 (`sales`)** | Sales & Content | รับลูกค้าใหม่, ดึงข้อมูลบ้านตัวอย่าง, สื่อสารความคืบหน้า | • `https://teeayb-sys.github.io/AYB/new1.html`<br>• `https://teeayb-sys.github.io/Recovery/` |
| **02 (`design`)** | Design & Law | ตรวจระยะร่น, ผังเมือง, เงื่อนไขพื้นที่ทำงาน | • `https://teeayb-sys.github.io/law/`<br>• `https://teeayb-sys.github.io/Recovery/` |
| **03 (`pm`)** | PM & BOQ • 5M | ถอด BOQ, ตรวจ 5M, แผนงาน, กระแสเงินสด, QC และแผนกู้คืน | • `https://teeayb-sys.github.io/AYB_PLANNER/`<br>• `https://teeayb-sys.github.io/cashflow/`<br>• `https://teeayb-sys.github.io/5m/`<br>• `https://teeayb-sys.github.io/QC/`<br>• `https://teeayb-sys.github.io/Recovery/`<br>• `https://teeayb-sys.github.io/agent/` |
| **04 (`site`)** | Site Engineer • 5M | บันทึก Daily Report, ตรวจ QC, 5M, กู้คืนแผนงาน และซิงก์เข้าชีตกลาง | • `https://teeayb-sys.github.io/daily_report/`<br>• `https://teeayb-sys.github.io/progress/`<br>• `https://teeayb-sys.github.io/5m/`<br>• `https://teeayb-sys.github.io/QC/`<br>• `https://teeayb-sys.github.io/Recovery/` |
| **06 (`cm`)** | Senior CM • 5M | คุมภาพรวมทุกโครงการ, เทียบ Progress กับ 5M, QC และสั่ง Recovery Plan | • `https://teeayb-sys.github.io/progress/`<br>• `https://teeayb-sys.github.io/AYB_PLANNER/`<br>• `https://teeayb-sys.github.io/cashflow/`<br>• `https://teeayb-sys.github.io/5m/`<br>• `https://teeayb-sys.github.io/QC/`<br>• `https://teeayb-sys.github.io/Recovery/`<br>• `https://teeayb-sys.github.io/agent/` |
| **05 (`backoffice`)** | Back Office | รวมเช็กลิสต์เอกสาร QC/Recovery รออนุมัติผู้บริหารและประสาน Agent | • `https://teeayb-sys.github.io/daily_report/`<br>• `https://teeayb-sys.github.io/progress/`<br>• `https://teeayb-sys.github.io/cashflow/`<br>• `https://teeayb-sys.github.io/QC/`<br>• `https://teeayb-sys.github.io/Recovery/`<br>• `https://teeayb-sys.github.io/agent/` |

---

## 3. ปุ่มทางลัดหลักบนหน้าเว็บ (Top Bar & Action Panels)
- **AYB Recovery:** `https://teeayb-sys.github.io/Recovery/` (ปุ่มสีชมพูแดง `rose`) — ปรากฏบน Top Bar, กล่อง Overall Action Plan, กล่อง AYB Recovery และทุกโต๊ะทำงาน
- **AYB QC:** `https://teeayb-sys.github.io/QC/` (ปุ่มสีม่วงคราม `indigo`) — ปรากฏบน Top Bar, กล่อง AYB Recovery และโต๊ะ `pm`, `site`, `cm`, `backoffice`
- **AYB Agent:** `https://teeayb-sys.github.io/agent/` (ปุ่มสีฟ้า `cyan`) — ปรากฏในกล่อง AYB Recovery และโต๊ะ `pm`, `cm`, `backoffice`

---

## 4. สถานะการทำงานของ Local AI Context
- **ฮาร์ดแวร์อ้างอิง:** NVIDIA RTX 3060 12GB VRAM
- **โมเดลที่แนะนำสำหรับงานวิเคราะห์ในเครื่อง:** `gemma4:12b` หรือ `qwen2.5:14b`
- **การใช้งานร่วมกับระบบ:** ใช้สรุปรายงาน `Daily_Report`, วิเคราะห์สาเหตุความล่าช้าตามหลัก 5M (`Man`, `Material`, `Money`, `Method`, `Machine`) และร่างแนวทางแก้ไขสำหรับ `AYB Recovery` และ `AYB QC`

---

## 5. แนวทางการอัปเดตไฟล์ (Maintenance Guidelines)
1. ทุกครั้งที่มีการเพิ่มลิงก์ GitHub Pages ใหม่ ให้แก้ไขพร้อมกันใน:
   - ตัวแปร `githubLinks` ใน `index.html`
   - ปุ่มทางลัดใน `<header>` (ถ้าเป็นระบบหลักที่ต้องเปิดใช้บ่อย)
   - ตารางในข้อ 2 ของ `PROJECT_CONTEXT.md`
2. หลังอัปโหลดขึ้น GitHub Pages ให้ทดสอบเปิดหน้าเว็บด้วยการกด `Ctrl + F5` เพื่อล้างแคชเบราว์เซอร์
