# Toll Budget v1.0 — วิธีติดตั้งบนมือถือ

## 1) เอาขึ้นเว็บ (ฟรี, ทำครั้งเดียว ~10 นาที) — GitHub Pages
1. สมัคร/ล็อกอิน github.com → New repository → ชื่อ `toll-budget` → Public → Create
2. กด **uploading an existing file** → ลากไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้นไป (index.html, sw.js, manifest.webmanifest, โฟลเดอร์ icons) → Commit
3. Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `(root)` → Save
4. รอ 1–2 นาที จะได้ลิงก์ `https://<username>.github.io/toll-budget/`

> ข้อมูลค่าทางด่วนไม่ได้อยู่บน GitHub — อยู่ในมือถือคุณเท่านั้น GitHub เก็บแค่ตัวแอป

## 2) ติดตั้งบนมือถือ
- **Android (Chrome):** เปิดลิงก์ → เมนู ⋮ → **Install app / ติดตั้งแอป** (หรือกดปุ่ม Install ในหน้า Budget) → ไอคอนจะอยู่ใน app drawer
- **iPhone (Safari):** เปิดลิงก์ → ปุ่ม Share → **Add to Home Screen**

หลังติดตั้ง แอปเปิดได้แม้ไม่มีเน็ต

## 3) ตั้งค่าครั้งแรก
1. หน้า Budget → ใส่ Monthly Budget → Save
2. Quick Amounts → แก้ 8 ปุ่มให้ตรงด่านที่ใช้จริง → Save
3. กด **Backup now** เดือนละครั้ง (ไฟล์ .json เก็บไว้ใน Google Drive/LINE Keep)

## 4) อัปเดตแอปในอนาคต
แก้ไฟล์ → อัปโหลดทับบน GitHub → เปลี่ยน `VERSION` ใน sw.js (เช่น v1.0.1) → มือถือจะอัปเดตเองเมื่อเปิดแอปครั้งถัดไป (อาจต้องเปิด 2 ครั้ง)

## Logic ที่ใช้
| KPI | สูตร |
|---|---|
| Remaining | Budget − ใช้ไปเดือนนี้ |
| Safe/Day (Auto) | Remaining ÷ วันที่เหลือ (นับวันนี้ด้วย), ปัดลง |
| Avg/Active Day | ใช้ไป ÷ จำนวนวันที่มีรายการจริง |
| Projected Month-End | ใช้ไป ÷ วันที่ผ่านมา × จำนวนวันในเดือน |
| Budget Risk | Projected > Budget (เริ่มเตือนตั้งแต่วันที่ 3 ของเดือน) |
| Limit too high | Manual limit > Auto recommendation |
| Status | ≥70% Warning · ≥85% Critical · ≥95% Almost Gone · >100% Over Budget |
