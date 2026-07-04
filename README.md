# TaThip 🚗 — ค้นหา & ติดตามยานพาหนะข้ามกล้อง CCTV

ระบบช่วยเจ้าหน้าที่ **ค้นหารถต้องสงสัยและไล่เส้นทางการเดินทางข้ามกล้องวงจรปิด** ของเมือง —
เลือกรถเป้าหมาย 1 คัน ระบบ AI คัดรถที่หน้าตาเหมือนจากทุกกล้องมาให้ **เจ้าหน้าที่ติ๊กยืนยันเอง**
(human-in-the-loop) แล้วลากเส้นทางบนแผนที่จริง

> Smart City · ขอนแก่น · prototype · Desktop app (offline-first)

---

## ✨ ฟีเจอร์
- **เพิ่มกล้อง (+ ประมวลผลในตัว)** — เลือกไฟล์วิดีโอ → ปักหมุด → **OCR อ่านเวลาจริง** → วาด ROI → กดเซฟ
  → ระบบรัน **YOLO26 + ByteTrack + Re-ID** บนวิดีโอกล้องนั้นทันที (background + progress bar) · เลือกช่วงเวลา (ทั้งคลิป/จำกัดนาที)
- **ค้นหา & ติดตาม** — กรอง (ประเภท/สี/กล้อง/วันที่/ช่วงเวลา) → เลือกรถเป้าหมาย → จัดอันดับด้วย **Re-ID cosine** → ติ๊กยืนยันเอง
- **Visualize** — หมุดกล้อง + รูป + เวลา · **ลูกศรวิ่งตามถนนจริง (OSRM)** ตามลำดับเวลา
- **บันทึกเส้นทาง** — เก็บลง SQLite เปิดดูภายหลัง
- **ตั้งค่า / ลบ / ประมวลผลใหม่** — แก้ชื่อ/พิกัด/เวลา, ลบกล้อง (sync DB + ลบ track), สั่งประมวลผลซ้ำ

---

## 🚀 วิธีรัน

### แบบที่ 1 — Desktop App (แนะนำ, เลือกไฟล์วิดีโอจริงได้)
```bash
pip install -r requirements.txt
python app.py
```
> Windows ใช้ Edge WebView2 (มีมากับ Win10/11) · ต้องต่อเน็ตเพื่อโหลดแผนที่/เส้นทาง

### แบบที่ 2 — เปิดในเบราว์เซอร์ (ดู UI เฉย ๆ)
ดับเบิลคลิก `index.html` (ขั้นเลือกไฟล์/OCR จะเป็นตัวอย่าง mock)

### แพ็กเป็น .exe
```bash
pip install pyinstaller
python build_exe.py     # ได้ dist/TaThip/TaThip.exe (UI-only)
```

---

## 🧠 เทคโนโลยีเบื้องหลัง

| ส่วน | ใช้ |
|------|-----|
| ตรวจจับรถ | **YOLO26** (COCO: car/motorcycle/bus/truck) — ป้อนทุกเฟรม |
| ติดตามในกล้อง | **ByteTrack** + คัด crop คุณภาพ (คมชัด×ขนาด×ไม่ติดขอบ) |
| จับคู่ข้ามกล้อง — **รถ** | **VeRi** ResNet50-IBN (2048-D) |
| จับคู่ข้ามกล้อง — **มอเตอร์ไซค์** | **OSNet-AIN** person Re-ID (512-D) จับ "คนขี่" |
| เทียบความเหมือน | Cosine (เทียบเฉพาะ space เดียวกัน) + Union-Find |
| อ่านเวลา | EasyOCR (timestamp ในคลิป) |
| แผนที่ / เส้นทาง | Leaflet + OpenStreetMap + **OSRM** (เส้นทางถนนจริง) |
| UI | pywebview + Edge WebView2 + HTML/CSS/JS |

> **ทำไมแยก Re-ID รถ/มอเตอร์ไซค์:** VeRi เทรนบนรถ 4 ล้อล้วน แยกมอไซค์ไม่ออก → มอไซค์ใช้ person Re-ID จับ "คนขี่" (เสื้อ/หมวก/ท่านั่ง) ซึ่งคงที่ภายในวันเดียว

---

## 📊 ผลวัดความแม่นยำ (ดู `docs/EVAL_REPORT.html`)
| ด้าน | ตัวเลข |
|---|---|
| Detection recall (YOLO26 บน Thai test 467 ภาพ) | **67.3%** · type accuracy **78.3%** |
| Re-ID รถ (VeRi) — AUC / EER | **0.989** / 0.046 |
| Re-ID มอไซค์ (OSNet) — AUC / EER | **0.986** / 0.041 (ดีกว่าใช้ VeRi ชัดเจน) |

---

## 📁 โครงไฟล์
```
├── app.py            # ตัวเปิดแอป (pywebview) + Python API + pipeline (OCR/YOLO/ByteTrack/Re-ID)
├── index.html        # UI ทั้งหมด (single-file) + Leaflet + OSRM
├── tracks_data.js    # ข้อมูลรถที่ตรวจพบ (เริ่มต้นว่าง — เติมจากการประมวลผล)
├── route.js          # cache geometry เส้นทางถนน (เริ่มต้นว่าง)
├── requirements.txt
├── build_exe.py
├── img/              # เฟรมตัวอย่าง (browser mock)
└── docs/             # AI_MODEL_FLOW · SYSTEM_ARCHITECTURE · EVAL_REPORT · DOCS
```

---

## 📌 หมายเหตุ / dependency
- แอปเริ่มมาเป็น **สถานะว่าง** — เพิ่มกล้องที่หน้า "จัดการกล้อง" แล้วระบบประมวลผลให้เอง
- **Re-ID weights ไม่รวมในรีโพ** (ไฟล์ใหญ่): `veri_sbs_R50-ibn.pth`, `osnet_ain_x1_0_dg.pth` + `veri_extractor.py`
  อยู่โฟลเดอร์ `BDI_hackathon/.../pipeline` — ตั้ง path ด้วย **env `TATHIP_BDI`** (หรือแก้ตัวแปร `BDI` ใน `app.py`)
- `yolo26s.pt` — ultralytics ดาวน์โหลดให้อัตโนมัติครั้งแรก
- มี GPU (CUDA) จะเร็ว — ถ้าไม่มีจะ fallback CPU อัตโนมัติ
- ประมวลผลได้ **ทั้งคลิป** (ค่าเริ่มต้น) หรือจำกัดนาที เลือกได้ตอนเพิ่มกล้อง
- เป็น batch processing (ประมวลผลวิดีโอที่บันทึกไว้) ยังไม่ใช่ real-time
