# MGT33267 Final Project — Thai Union Group PCL (`SET: TU`) Executive Business Dashboard

**รายวิชา:** MGT33267 การวิเคราะห์ธุรกิจเพื่อการตัดสินใจเชิงกลยุทธ์  
**หัวข้อ:** Business Insight to Strategic Action  
**กรณีศึกษา:** บริษัท ไทยยูเนี่ยน กรุ๊ป จำกัด (มหาชน) (`SET: TU`)  
**จัดทำโดย:** กลุ่มไดโนปาร์ค
1. `67137480` วิชญาพร อาภาวุฒิภาคย์
2. `68040402` ณชาศิลป์ นาเคณฑ์
3. `67135853` พัชรพร ทองเฟื่อง
4. `68063361` วัชรปกรณ์ โพธิ์พา

---

## 📊 Interactive Business Dashboard (`index.html`)
เปิดใช้งานเว็บไซต์ Dashboard เชิงโต้ตอบผ่าน **GitHub Pages** หรือเปิดไฟล์ `index.html` บนเบราว์เซอร์ได้ทันที (Zero build step, Single-file HTML/SVG):
- **4 Core Strategic KPIs:** รายได้รวม (`132,719 ลบ. → 162,000 ลบ.`), อัตรากำไรขั้นต้น GPM (`18.9% → 20.2%`), สัดส่วนธุรกิจมาร์จิ้นสูง (`20.6% → 30.0%`), และสัดส่วนตลาดสหรัฐฯ (`38.5% → ≤32.0%`)
- **Risk Stress Test Simulator:** จำลองผลกระทบแบบเรียลไทม์สำหรับ 2 สถานการณ์ความเสี่ยง (*กำแพงภาษีสหรัฐฯ 19%* และ *ราคาทูน่า Skipjack >$1,800/ตัน + บาทแข็ง 5%*)
- **Strategic Decision Simulator:** เปรียบเทียบผลลัพธ์ระยะ 3 ปีของ *ทางเลือกที่ 1 (Portfolio Shift)*, *ทางเลือกที่ 2 (Diversify + Project Sonar)*, และ *กลยุทธ์ที่แนะนำ (Phased Dual-Track)*

## 📁 โครงสร้างไฟล์ใน Repository
- `index.html` — Interactive Executive Business Dashboard
- `data/thai_union_strategic_data.xlsx` — ไฟล์ฐานข้อมูล Excel 6 ชีตเชื่อมสูตรคำนวณจริง
- `data/thai_union_dataset.csv` — ชุดข้อมูล CSV ประกอบการวิเคราะห์
- `data/thai_union_2021_2025_data.json` — Single Source of Truth JSON
- `assets/` — ภาพ Dashboard และกราฟวิเคราะห์ความละเอียด 300 DPI ทั้ง 5 รูปแบบ

## 📚 แหล่งข้อมูลอ้างอิงหลัก
- แบบ 56-1 One Report และงบการเงินรวม บมจ. ไทยยูเนี่ยน กรุ๊ป (`SET: TU`) ปี 2564–2568
- คำอธิบายและวิเคราะห์ของฝ่ายจัดการ (MD&A) และแผนยุทธศาสตร์ Strategy 2030 (Project Sonar & Project Tailwind)
- สถิติราคาปลาทูน่า Skipjack (WPO Bangkok Landings) จาก Thai Union Investor Relations
