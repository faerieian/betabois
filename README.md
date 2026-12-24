# หลังเขาbois — website (preview)

เว็บนิ่งสำหรับ deploy บน Render (Static Site)

- `/` — Normal / Effect ver (ปุ่ม ✦ Effect สลับโหมด, `?fx=1` เปิด Effect)
- `/hub/` — Hub ver

ไฟล์ใน `site/` สร้างจาก `build_client.py` ในโฟลเดอร์ต้นทาง — อย่าแก้ใน `site/` โดยตรง
แก้ `index.html` / `hub.html` ต้นทาง แล้วรัน `python build_client.py` จากนั้น commit + push

Render: New → Static Site → เลือก repo นี้ → Publish directory `site` (หรือใช้ Blueprint จาก `render.yaml`)
ตอนนี้ตั้ง noindex ไว้ (ยังเป็น mockup) — ลบออกจาก `build_client.py` และ `render.yaml` เมื่อพร้อมเปิดจริง
