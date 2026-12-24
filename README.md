# khamphi-wetcha — คัมภีร์เวช

หน้ารวมคัมภีร์แพทย์แผนไทย (การ์ดย่อย = หนึ่งคัมภีร์)
Pages: https://jom-pharma.github.io/khamphi-wetcha/

| คัมภีร์ | ไฟล์ | เนื้อหา |
|---|---|---|
| สมุฏฐานวินิจฉัย | `samutthan-winitchai.html` | มหาพิกัดสมุฏฐาน 4 ประการ · ธาตุ 42 ประการ · ชาติ–จลนะ–ภินนะ · เทียบเคียงสรีรวิทยา · แบบทดสอบ + `assets/samutthan-winitchai-summary.jpg` (ภาพสรุป) |

## เพิ่มคัมภีร์ใหม่

1. วางไฟล์ HTML ของคัมภีร์นั้นที่ root (ตั้งชื่ออังกฤษคั่นขีด เช่น `samutthan-winitchai.html`) และใส่ `<nav class="kv-nav">` กลับมาหน้านี้
2. เพิ่ม `a.card` ใน `index.html` (มี `data-k` = คำค้น) และอัป title/description ถ้าจำนวนเปลี่ยน
3. เพิ่มแหล่งใน `JOM-Pharma.github.io` → `search-index.json` / `search-index-lite.json` / `search.html` sources + การ์ดใน hub
