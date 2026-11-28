# 3DGS 1st-Person Walk — Rimnam 1127

เว็บแอปพลิเคชันสำหรับเดินชมพื้นที่เสมือนจริงแบบ First-Person (1st-Person Walk) ที่สร้างจากเทคโนโลยี **3D Gaussian Splatting (3DGS)** รันบนเบราว์เซอร์ได้ทันทีโดยไม่ต้องติดตั้งโปรแกรมเสริม (Pure Static HTML/JS)

---

## ขั้นตอนการสร้างงาน (Workflow / Pipeline)

1. **ถ่ายวิดีโอ 360° (Equirectangular / ERP)**
   - เดินถ่ายวิดีโอ 360° ตามเส้นทางจริง (ช่วงความยาว 1 นาที สำหรับ Prototype ชุด `1127`)
2. **เตรียมภาพและหาตำแหน่งกล้อง (SfM / Camera Pose Estimation)**
   - แตกเฟรมจากวิดีโอ ERP และคำนวณตำแหน่งกล้อง (Camera Trajectory) พร้อมสร้าง Point Cloud ตั้งต้น
   - ดึงพิกัดเส้นทางการเดินของกล้องออกมาเป็นไฟล์ `data/walk_path.json` สำหรับใช้ทำระบบ **Auto-Walk**, **Minimap** และ **Corridor Lock**
3. **เทรนโมเดล 3D Gaussian Splatting (3DGS)**
   - เทรนและส่งออกเป็นไฟล์ `.splat` 2 ระดับความละเอียด เพื่อให้สลับเปรียบเทียบ (A/B Switch) ได้แบบเรียลไทม์:
     - `data/erp_1127_1m_hd.splat` (~90.9 MB) — รุ่น **run02_hd (4K)** คมชัดสูง
     - `data/erp_1127_1m.splat` (~59.4 MB) — รุ่น **run01 (div2)** ขนาดเบากว่า
4. **พัฒนา Web Viewer (`index.html`)**
   - ใช้ **Three.js** (`0.174.0`) ร่วมกับ **@sparkjsdev/spark** (`0.1.10`) ผ่าน CDN สำหรับเรนเดอร์ 3DGS บน WebGL
   - ไม่ต้องมี Build Step สามารถเปิดผ่าน Static Web Server หรือ Deploy ขึ้น Vercel ได้ทันที

---

## ฟีเจอร์หลัก

- **เดินชมแบบ 1st-Person 360°** รองรับทั้งคีย์บอร์ด/เมาส์ และปุ่มสัมผัสบนมือถือ (Touch Pad)
- **สลับโมเดล A/B แบบสดๆ** ระหว่างรุ่น `run02_hd (4K)` และ `run01 (div2)`
- **Auto-Walk (`Space`)** เดินอัตโนมัติตามเส้นทางจริงที่ถ่ายทำ (`CatmullRomCurve3`)
- **Corridor Lock** ล็อกขอบเขตให้อยู่บนทางเดินและระดับสายตาธรรมชาติ (หรือปิดเพื่อบินอิสระได้)
- **Minimap Interactive** แสดงตำแหน่ง มุมมองกล้อง และคลิกบนเส้นทางเพื่อวาร์ปไปยังจุดที่ต้องการได้ทันที
- **แสดง FPS และเปอร์เซ็นต์ระยะทาง** พร้อมปุ่มซ่อน UI (`H`) สำหรับชมแบบเต็มจอ

---

## การควบคุม (Controls)

| ปุ่ม / การกระทำ | หน้าที่ |
| :--- | :--- |
| `W` `A` `S` `D` หรือปุ่มลูกศร | เดินหน้า / ถอยหลัง / ซ้าย / ขวา |
| คลิกลากเมาส์ (หรือแตะลากบนมือถือ) | หันมองรอบทิศทาง 360° |
| `Shift` (กดค้าง) | เดินเร็ว |
| `Q` / `E` | ปรับระดับความสูงกล้อง ต่ำ / สูง |
| `Space` | เปิด/ปิด Auto-Walk ตามเส้นทาง |
| `H` | ซ่อน/แสดง UI |
| คลิกบน Minimap | วาร์ปไปยังตำแหน่งนั้นบนเส้นทาง |

---

## โครงสร้างไฟล์

```text
.
├── index.html                  # หน้าเว็บหลัก (Three.js + SparkJS + UI)
├── vercel.json                 # ตั้งค่า Cache-Control สำหรับไฟล์ใน /data/*
├── README.md                   # เอกสารอธิบายโปรเจกต์
└── data/
    ├── erp_1127_1m_hd.splat    # โมเดล 3DGS รุ่น HD (90.91 MB)
    ├── erp_1127_1m.splat       # โมเดล 3DGS รุ่น Base (59.39 MB)
    └── walk_path.json          # พิกัดเส้นทางเดินของกล้อง
```

---

## การรันบนเครื่อง (Local Development)

เนื่องจากเว็บโหลดไฟล์ผ่าน `fetch()` และ ES Modules ต้องรันผ่าน Local HTTP Server (ไม่เปิดไฟล์ `index.html` ตรงๆ):

```bash
# ตัวอย่างด้วย Python
python -m http.server 8080

# หรือด้วย Node.js
npx serve .
```

จากนั้นเปิดเบราว์เซอร์ไปที่ `http://localhost:8080`

---

## การ Deploy บน Vercel

1. เชื่อมต่อ Repository นี้ใน [Vercel](https://vercel.com/new)
2. เลือก Framework Preset เป็น **Other** (ไม่ต้องตั้ง Build Command หรือ Output Directory)
3. กด **Deploy** — ไฟล์ `vercel.json` จะตั้งค่า Cache สำหรับ `/data/*` ให้อัตโนมัติเพื่อให้การเปิดชมซ้ำโหลดได้รวดเร็วและประหยัด Bandwidth
