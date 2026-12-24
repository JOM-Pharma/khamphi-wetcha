# khamphi-wetcha — คัมภีร์เวช

หน้ารวมคัมภีร์แพทย์แผนไทย (การ์ดหลัก = หนึ่งคัมภีร์, การ์ดย่อยเส้นประ = สื่อภาพของคัมภีร์นั้น)
Pages: https://jom-pharma.github.io/khamphi-wetcha/

| คัมภีร์ | ไฟล์ | เนื้อหา |
|---|---|---|
| 1. สมุฏฐานวินิจฉัย | `samutthan-winitchai.html` | มหาพิกัดสมุฏฐาน 4 ประการ · ธาตุ 42 ประการ · ชาติ–จลนะ–ภินนะ · เทียบเคียงสรีรวิทยา · แบบทดสอบ |
| — สรุปหลัก (ภาพ) | `assets/samutthan-winitchai-summary.jpg` | ภาพสรุป 1 หน้า (1500px) |
| — ถอดรหัสคัมภีร์ (สไลด์) | `atlas-samutthan.html` | 15 สไลด์ → `assets/atlas/p01–p15.jpg` |
| — ธาตุในร่างกาย ทำไมรวนเป็นลูกโซ่ | `thatu-4-luk-so.html` | การ์ตูน 12 หน้า → `assets/thatu/p01–p12.jpg` |
| 2. โรคนิทาน | `rok-nithan.html` | วินิจฉัยโรคตามเวชกรรมไทย · กำเริบ–หย่อน–พิการ–แตก · มรณะ 2 ประเภท · อาโป 12 + ปถวี 20 · แบบฝึกหัดคัดกรอง |
| — สรุปหลัก (ภาพ) | `assets/rok-nithan-summary.jpg` | ภาพสรุป 1 หน้า (1500px) |
| — ถอดรหัสคัมภีร์โรคนิทาน (สไลด์) | `atlas-roknithan.html` | 15 สไลด์ → `assets/roknithan-atlas/p01–p15.jpg` |
| — ไขความจริงธาตุแตกและสมดุลร่างกาย | `thatu-taek-balance.html` | การ์ตูน 12 หน้า → `assets/thatu-taek/p01–p12.jpg` |

## เพิ่มคัมภีร์ใหม่

1. วางไฟล์ HTML ของคัมภีร์นั้นที่ root (ตั้งชื่ออังกฤษคั่นขีด เช่น `rok-nithan.html`) และใส่ `<style id="kv-nav">` + `<nav class="kv-nav">` (ปุ่ม ← คัมภีร์เวช, สรุปหลัก (ภาพ), สไลด์, การ์ตูน) — ก๊อป block จากหน้าคัมภีร์เดิมได้เลย
2. แปลง PDF เป็นภาพ: pypdfium2 (`hermes pm environment documents --extra documents --extra documents-pdf`)
   - สไลด์ 16:9 (1344×756 pt) scale 1.2 → 1613×908 JPEG q82 (~170 KB/ภาพ)
   - แนวตั้ง (1512×2688 pt) scale 0.62 → 938×1667 (~330 KB/ภาพ)
   - PNG สรุป: PIL thumbnail 1500px → JPEG q86 (~480 KB)
3. หน้าแกลเลอรี: ก๊อป `atlas-samutthan.html` แล้วสร้างใหม่จาก template เดิม (grid + lightbox) — หน้าแกลเลอรีทุกอันใช้บล็อกสคริปต์เดียวกัน; สไลด์ใช้ grid `repeat(auto-fill, minmax(330px,1fr))`, การ์ตูนใช้ `minmax(0, 560px)`
4. เพิ่ม `a.card main` (คัมภีร์, เต็มแถว) + `a.card sub` (สื่อภาพ, เส้นประ ↳) ใน grid เดียวกันใน `index.html` — ไม่แยกหัวข้อ/กลุ่มใหม่; อัปเดต placeholder ช่องค้นหา + footer
5. อัปเดต hub `JOM-Pharma.github.io`: `search-index.json` + `search-index-lite.json` (source ใหม่ + items จาก heading หน้าเนื้อหา / 1 item ต่อหน้าแกลเลอรี) แล้ว push
