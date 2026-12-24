# khamphi-wetcha — คัมภีร์เวช

หน้ารวมคัมภีร์แพทย์แผนไทย (การ์ดย่อย = หนึ่งคัมภีร์ + สื่อภาพประกอบ)
Pages: https://jom-pharma.github.io/khamphi-wetcha/

| คัมภีร์ | ไฟล์ | เนื้อหา |
|---|---|---|
| สมุฏฐานวินิจฉัย | `samutthan-winitchai.html` | มหาพิกัดสมุฏฐาน 4 ประการ · ธาตุ 42 ประการ · ชาติ–จลนะ–ภินนะ · เทียบเคียงสรีรวิทยา · แบบทดสอบ |
| — สรุปหลัก (ภาพ) | `assets/samutthan-winitchai-summary.jpg` | ภาพสรุป 1 หน้า (1500px) |
| — ถอดรหัสคัมภีร์ (สไลด์) | `atlas-samutthan.html` | 15 สไลด์ → `assets/atlas/p01–p15.jpg` |
| — ธาตุในร่างกาย ทำไมรวนเป็นลูกโซ่ | `thatu-4-luk-so.html` | การ์ตูน 12 หน้า → `assets/thatu/p01–p12.jpg` |

## เพิ่มคัมภีร์ใหม่

1. วางไฟล์ HTML ของคัมภีร์นั้นที่ root (ตั้งชื่ออังกฤษคั่นขีด เช่น `samutthan-winitchai.html`) และใส่ `<nav class="kv-nav">` กลับมาหน้านี้
2. เพิ่ม `a.card main` ใน `index.html` (การ์ดคัมภีร์, เต็มแถว) แล้ววางสื่อภาพของคัมภีร์นั้นเป็น `a.card sub` (เส้นประ ↳) ต่อใน grid เดียวกัน — ไม่แยกหัวข้อ/กลุ่มใหม่
3. อัปเดต `JOM-Pharma.github.io` → `search-index.json` / `search-index-lite.json` / `search.html` + การ์ดใน hub

## PDF → ภาพ (สไลด์/การ์ตูน)

- ใช้ pypdfium2 ในvenv ของ Hermes: `hermes pm environment documents --extra documents --extra documents-pdf`
- `d[i].render(scale=...)` → PIL → JPEG q82 progressive
  - สไลด์ 16:9 (1344×756 pt) scale 1.2 → 1613×908 (~175 KB/ภาพ)
  - การ์ตูนแนวตั้ง (1512×2688 pt) scale 0.62 → 938×1667 (~310 KB/ภาพ)
- รวม 27 ภาพ ≈ 6.5 MB — ไม่ push PDF ต้นฉบับ (19 MB / 70 MB)
