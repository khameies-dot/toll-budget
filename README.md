# Toll Budget — Personal Expressway Expense & Budget Control

**แอป:** https://khameies-dot.github.io/toll-budget/
**เวอร์ชันปัจจุบัน:** v1.6 · **สถานะ:** ทดลองใช้จริง (ธ.ค. 2026)
**ประเภท:** Progressive Web App (PWA) — ติดตั้งบนมือถือได้, ใช้งาน offline ได้, ไม่มีค่าใช้จ่าย

---

## 1. เป้าหมาย

แอปส่วนตัวสำหรับ **บันทึกค่าทางด่วนให้เร็วที่สุด** และ **คุมงบค่าทางด่วนรายเดือน** โดยต้องตอบ 4 คำถามได้ทันทีที่เปิดแอป

| # | คำถาม | ตอบด้วย |
|---|---|---|
| 1 | เดือนนี้ใช้ไปเท่าไร? | `฿xxx spent this month` + Budget Used % |
| 2 | เหลือเงินเท่าไร? | **Remaining Budget** (ตัวเลขใหญ่สุดบนจอ) |
| 3 | ควรใช้ได้อีกไม่เกินกี่บาท/วัน? | Safe to spend / day + Today's Limit |
| 4 | งบจะพอถึงสิ้นเดือนไหม? | Projected Month-End + Budget Risk |

**หัวใจของ UX:** ผ่านทางด่วน → เปิดแอป → กด ฿70 → จบ (2 actions)

---

## 2. ติดตั้ง & ใช้งาน

**ติดตั้งบนมือถือ**
- Android: เปิดลิงก์ใน Chrome → ⋮ → *ติดตั้งแอป*
- iPhone: เปิดลิงก์ใน Safari → Share → *เพิ่มไปยังหน้าจอโฮม*

**ตั้งค่าครั้งแรก:** Budget → ใส่ Monthly Budget → แก้ Quick Amounts ให้ตรงด่านจริง → (ถ้ามี) ลงรายการย้อนหลังที่ History

**กฎสำคัญ**
- เปิดจาก **ไอคอนแอปเท่านั้น** — ข้อมูลในแอปกับในเบราว์เซอร์แยกกัน
- กด **Backup now ทุกสิ้นเดือน** — ข้อมูลอยู่ในมือถือเครื่องเดียว

---

## 3. ฟีเจอร์ (V1 Scope)

| หมวด | ฟีเจอร์ |
|---|---|
| **Capture** | Quick Add 8 ปุ่ม (บันทึกทันที + วันที่/เวลาอัตโนมัติ) · แก้ค่าปุ่มได้ · Undo 5 วินาที · กันกดเบิ้ล 0.8 วิ · + Other amount |
| **Budget Control** | Monthly Budget · Remaining · Safe/Day (Auto + Manual Override) · Today Spent vs Today's Limit · Budget Alert 5 ระดับ · Budget Risk |
| **Analysis** | History จัดกลุ่มรายวัน · ค้นหา (จำนวน/โน้ต/วันที่/เวลา) · Filter: This Month / Today / Date / Month / All · Monthly Summary (Total, Trips, Avg/Trip, Avg/Active Day) · **By amount: จำนวนใบต่อราคา** (แตะเพื่อกรอง) |
| **Data Management** | Edit · Delete (ยืนยันก่อนลบ) · ลงย้อนหลัง (Add past entry, ＋ รายวัน, Save + Next) · Backup / Restore (JSON) |
| **UX** | Mobile-first · Light / Dark · Modern Blue · Offline · ติดตั้งเป็นแอป |

---

## 4. Decision Log — ทำไมถึงเลือกแบบนี้

| # | เรื่อง | ตัวเลือกที่พิจารณา | ตัดสินใจ | เหตุผล |
|---|---|---|---|---|
| D1 | **Platform** | Power Apps + Dataverse / Power Apps Wrap → Play Store / Native app บน Play Store / **PWA** | **PWA + GitHub Pages** | Dataverse ต้องใช้ Premium license · Play Store บัญชีใหม่ต้องมี tester 12 คน × 14 วัน + ค่าสมัคร · PWA ฟรี, เปิด <1 วิ, **ใช้ offline ได้** (สำคัญบนทางด่วนที่สัญญาณหลุด) |
| D2 | **Data storage** | Cloud DB / **Local (localStorage)** | Local + Backup JSON | แอปคนเดียว, ไม่ต้อง login, ไม่มีค่าใช้จ่าย · Trade-off: มือถือหาย = ข้อมูลหาย → แก้ด้วย Backup + เตือนเมื่อไม่ backup เกิน 30 วัน |
| D3 | **Budget Risk logic** | spec เดิม: Avg/Active Day > Safe/Day | **Projected Month-End > Budget** | spec เดิมเทียบคนละหน่วย (ต่อวันที่ใช้จริง vs ต่อวันปฏิทิน) → ถ้าไม่ขึ้นทางด่วนเสาร์-อาทิตย์ จะเตือนผิดเกือบทุกวัน · เริ่มเตือนวันที่ 3 ของเดือน (ต้นเดือนข้อมูลน้อย ตัวเลขเหวี่ยง) |
| D4 | **Undo** | spec เดิม: ไม่มี Undo | Toast + Undo 5 วิ | กดพลาดบนมือถือง่าย · ไม่เพิ่ม action ใน flow หลัก (ยัง 2 actions) |
| D5 | **วันที่/เวลา** | แยก 2 field | Timestamp เดียว | Filter/Sort ง่าย ไม่มีปัญหา timezone · แยกแสดงผลตอน render |
| D6 | **Budget รายเดือน** | ตั้งใหม่ทุกเดือน | ตั้งครั้งเดียว **ใช้ต่อเนื่อง** จนกว่าจะแก้ | ไม่ต้องตั้งซ้ำทุกต้นเดือน · Quick Amounts ไม่ผูกกับเดือน |
| D7 | **KPI ช่องที่ 2** | Auto Recommend ตลอด (ตาม mockup) | Auto mode → **Projected Month-End** · Manual mode → **Auto Recommend** | ใน Auto mode, Safe/Day = Auto Recommend เสมอ → เสีย 1 ช่อง · Projected ตอบคำถามข้อ 4 ตรงที่สุด |
| D8 | **Today's Limit** | ใช้ Safe/Day เทียบ | คิดจากยอด **ต้นวัน** (คงที่ทั้งวัน) | Safe/Day ลดลงทุกครั้งที่กด → เทียบแล้วดูเหมือนเกินเร็วกว่าจริง |
| D9 | **Quick Add layout** | 4 ปุ่ม × 2 คอลัมน์ (mockup) | **8 ปุ่ม × 4 คอลัมน์** | ล็อก 8 ปุ่มไว้ใน spec · 2 คอลัมน์ × 4 แถวดัน KPI ตกจอ |
| D10 | **Budget Risk สี** | เขียว (mockup) | **เหลือง** (เตือน) / เขียว = On pace | คำเตือนสีเขียวสื่อผิดว่าปลอดภัย |
| D11 | **ลงย้อนหลัง** | ใช้ Other amount อย่างเดียว | เพิ่มใน History + ปุ่ม ＋ รายวัน + Save + Next + ห้ามวันอนาคต | ลง backfill ทีละหลายรายการได้เร็ว ลดการพิมพ์ผิด |
| D12 | **วันทำงาน** | หารด้วยทุกวันในเดือน | **หารเฉพาะวันจันทร์–ศุกร์** · เสาร์-อาทิตย์ = ไม่ใช้ทางด่วน (Today's Limit = ฿0) | ใช้ทางด่วนเฉพาะวันทำงาน → ถ้าหารทุกวัน ลิมิตวันทำงานต่ำกว่าจริง เตือนผิดทุกวัน · วันในสัปดาห์คำนวณจากปฏิทินอัตโนมัติ (ไม่ต้องตั้งค่า) · ยังไม่รวมวันหยุดนักขัตฤกษ์ |

---

## 5. สูตรคำนวณ

| KPI | สูตร | หมายเหตุ |
|---|---|---|
| Spent | ผลรวมรายการเดือนปัจจุบัน | |
| Remaining | Budget − Spent | ติดลบ = Over Budget |
| Workdays Left | จำนวนวัน จ.–ศ. ตั้งแต่วันนี้ถึงสิ้นเดือน | **นับวันนี้ด้วย** ถ้าวันนี้เป็นวันทำงาน · คำนวณจากปฏิทินอัตโนมัติ |
| Safe/Workday (Auto) | ⌊ Remaining ÷ Workdays Left ⌋ | ปัดลง (conservative) · ต่ำสุด 0 |
| Safe/Workday (Manual) | ค่าที่ผู้ใช้ตั้ง | ยังแสดง Auto ให้เทียบ |
| Today's Limit | วันทำงาน — Auto: ⌊ (Remaining + Today Spent) ÷ Workdays Left ⌋ · Manual: My Limit · **เสาร์-อาทิตย์: ฿0** | คงที่ทั้งวัน |
| Avg / Active Day | Spent ÷ จำนวนวันที่มีรายการ | ตัวส้มเมื่อ > Safe/Day |
| Budget Used | Spent ÷ Budget | |
| Projected Month-End | Spent ÷ วันทำงานที่ผ่านมา × วันทำงานทั้งเดือน | pace-based |

**Budget Alert**

| สถานะ | เงื่อนไข |
|---|---|
| 🟢 On Track | Used < 70% |
| 🟡 Warning | Used ≥ 70% |
| 🟠 Critical | Used ≥ 85% |
| 🔴 Almost Gone | Used ≥ 95% |
| 🔴 Over Budget | Spent > Budget |

**Risk signals**
- ⚠ **Budget Risk:** Projected > Budget (หลังผ่านวันทำงานอย่างน้อย 2 วัน, ยังไม่เกินงบ)
- ⚠ **Limit too high:** Manual Limit > Auto Recommendation

---

## 6. โครงสร้างข้อมูล

เก็บใน `localStorage` key `tollbudget.v1` (ไฟล์ Backup มีโครงสร้างเดียวกัน)

```json
{
  "tx": [
    { "id": "m4x9k2abc", "ts": 1796370660000, "amount": 70, "note": "Quick Add" }
  ],
  "budgets": { "2026-12": 3000 },
  "settings": {
    "quick": [50, 70, 100, 150, 40, 60, 80, 120],
    "safeMode": "auto",
    "manualDaily": 100,
    "theme": "system",
    "lastBackup": 1796370660000
  }
}
```

- `ts` = epoch ms (เวลาท้องถิ่นของเครื่อง)
- `budgets` = budget ที่ตั้งในแต่ละเดือน · เดือนที่ไม่ได้ตั้งใช้ค่าล่าสุดก่อนหน้า

---

## 7. โครงสร้างไฟล์

```
toll-budget/
├── index.html             # ทั้งแอป (HTML + CSS + JS ในไฟล์เดียว)
├── sw.js                  # Service worker → offline + auto-update
├── manifest.webmanifest   # ชื่อแอป ไอคอน สี (สำหรับติดตั้ง)
├── icons/                 # 192, 512, maskable, apple-touch-icon
└── README.md              # เอกสารนี้
```

---

## 8. วิธีอัปเดตแอป

1. แก้ `index.html`
2. **เปลี่ยน `VERSION` ใน `sw.js`** (เช่น `toll-budget-v1.5.0`) — ถ้าไม่เปลี่ยน มือถือจะไม่โหลดเวอร์ชันใหม่
3. เปลี่ยนเลขเวอร์ชันท้ายหน้า Budget ใน `index.html` (`Toll Budget v1.x`)
4. GitHub → **Add file → Upload files** → อัปโหลดทับ → Commit
5. รอ 1–2 นาที → มือถือ: ปิด-เปิดแอป 1–2 ครั้ง → เช็คเลขเวอร์ชันท้ายหน้า Budget

**ทดสอบบนคอมก่อน:** เปิดลิงก์ใน Chrome → F12 → Ctrl+Shift+M (จอมือถือ) · ข้อมูลบนคอมแยกจากมือถือ

**ย้อนเวอร์ชัน:** GitHub → History ของไฟล์ → เลือก commit เก่า → copy โค้ดกลับมาอัปโหลด

---

## 9. Backup & Restore

- **Backup:** Budget → *Backup now* → ได้ไฟล์ `toll-budget-backup-YYYY-MM-DD.json` → เก็บใน Google Drive / LINE Keep
- **Restore:** Budget → *Restore* → เลือกไฟล์ → ยืนยัน (แทนที่ข้อมูลทั้งหมดในเครื่อง)
- **ย้ายเครื่อง:** Backup เครื่องเก่า → ติดตั้งแอปเครื่องใหม่ → Restore

---

## 10. ข้อจำกัดที่รู้อยู่แล้ว

| ข้อจำกัด | ผลกระทบ | ทางออก |
|---|---|---|
| ข้อมูลอยู่เครื่องเดียว | มือถือหาย/ล้าง Chrome = ข้อมูลหาย | Backup รายเดือน · Phase 2: cloud sync |
| ไม่ sync ข้ามอุปกรณ์ | คอมกับมือถือเห็นข้อมูลต่างกัน | ใช้มือถือเป็นหลักเครื่องเดียว |
| Repository เป็น Public | คนอื่นเห็น **โค้ด** ได้ (ไม่เห็นข้อมูลค่าทางด่วน) | ยอมรับได้ — ไม่มีข้อมูลส่วนตัวในโค้ด |
| วันหยุดนักขัตฤกษ์ยังนับเป็นวันทำงาน | ลิมิตต่อวันต่ำกว่าจริงเล็กน้อยในเดือนที่มีวันหยุด | Phase 2: เพิ่มรายการวันหยุด |
| Projected เหวี่ยงต้นเดือน | เตือนเกินจริงช่วงแรก | เริ่มเตือนหลังวันทำงานที่ 2 · ทบทวนหลังใช้ 1 เดือน |
| iPhone อาจลบข้อมูลแอปที่ไม่ได้เปิดนาน ๆ | เสี่ยงข้อมูลหาย | เปิดใช้สม่ำเสมอ + Backup |

---

## 11. Changelog

| เวอร์ชัน | วันที่ | การเปลี่ยนแปลง |
|---|---|---|
| v1.0 | 4 Dec 2026 | Core: Quick Add 8 ปุ่ม, Budget, Safe/Day Auto+Manual, Alert, History (ค้นหา/filter/summary/daily group), Edit/Delete, Backup/Restore, Light/Dark, Offline |
| v1.1 | 4 Dec 2026 | Redesign หน้า Home ตาม mockup: header + ปุ่ม Dark, hero card สีน้ำเงิน, Quick Add สีฟ้าอ่อน, KPI "This Month" |
| v1.2 | 4 Dec 2026 | KPI ช่อง 2 เปลี่ยนตามโหมด (Auto → Projected Month-End / Manual → Auto Recommend) |
| v1.3 | 4 Dec 2026 | กล่อง Today Spent vs Today's Limit ใน hero card |
| v1.6 | 5 Dec 2026 | History: สรุปจำนวนใบแยกตามราคา (By amount) + แตะเพื่อกรองเฉพาะราคานั้น |
| v1.5 | 5 Dec 2026 | คำนวณตามวันทำงาน (จ.–ศ.): Safe/Workday, Today's Limit (เสาร์-อาทิตย์ = ฿0), Projected, Budget Risk |
| v1.4 | 4 Dec 2026 | ลงรายการย้อนหลังใน History: ปุ่ม Add past entry, ＋ รายวัน, ปุ่มจำนวนเงินลัด, Save + Next, ห้ามวันอนาคต |

---

## 12. Review หลังทดลองใช้ 2 สัปดาห์

ใช้ 3 คำถามนี้ตัดสินว่าจะทำอะไรต่อ (ไม่เลือกจาก wish list)

1. **บันทึกได้ภายใน 5 วินาทีไหม?** ถ้าไม่ → ปรับ Quick Add ก่อนอย่างอื่น
2. **ลืมบันทึก / ใช้ Other amount บ่อยไหม?** ถ้าบ่อย → Quick Amounts ไม่ตรงเส้นทาง หรือเป็นเรื่องนิสัย
3. **Budget Risk ทำให้เปลี่ยนการตัดสินใจจริงไหม?** ถ้าไม่เคย → ปรับเกณฑ์หรือวิธีเตือน

**ทบทวนความแม่นของ Projected:** สิ้นเดือนเทียบ Projected (กลางเดือน) กับยอดจริง — คลาดเกิน ~15% → ทบทวนสูตร

---

## 13. Phase 2 Backlog (ยังไม่ทำ — ตั้งใจตัดออกเพื่อคุม scope)

| ไอเดีย | คุณค่า | ความยาก | หมายเหตุ |
|---|---|---|---|
| Cloud sync / auto backup | สูง | กลาง | แก้ความเสี่ยงข้อมูลหาย |
| Previous Month Comparison | กลาง | ต่ำ | |
| วันหยุดนักขัตฤกษ์ / วันลา | กลาง | ต่ำ | เพิ่มรายการวันหยุดให้ไม่นับเป็นวันทำงาน |
| Export Excel / CSV | กลาง | ต่ำ | |
| Charts รายวัน / รายเดือน | กลาง | กลาง | |
| เลือกด่านทางด่วน / เส้นทาง | กลาง | กลาง | |
| Push notification เตือนงบ | ต่ำ–กลาง | กลาง | iPhone ข้อจำกัดเยอะ |
| เชื่อม Easy Pass / M-Flow | สูง | สูงมาก | ขึ้นกับ API ภายนอก |
| GPS / OCR / AI / Multi-user | ต่ำ | สูง | ไม่คุ้มสำหรับแอปส่วนตัว |
| ขึ้น Play Store (TWA) | ต่ำ | กลาง | ใช้ PWA ตัวเดิมห่อได้ ไม่ต้องเขียนใหม่ |
