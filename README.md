
# Tadika Curriculum Static Site

เว็บไซต์สถิตสำหรับเผยแพร่หลักสูตรตาดีกา พร้อมโครงหน้าและสไตล์พื้นฐาน

## โครงสร้างโฟลเดอร์
- `index.html` หน้าแรก
- `about.html` เกี่ยวกับหลักสูตร
- `subjects/` 9 สาระและหน้ารวม
- `standards/` มาตรฐานและตัวชี้วัด
- `time-structure.html` โครงสร้างเวลาเรียน
- `resources/` ดาวน์โหลด/ใบงาน/สื่อ
- `for-teachers/` แนวทางประเมินและเทมเพลตแผนการสอน
- `activities/` กิจกรรมผู้เรียน
- `css/styles.css` ไฟล์สไตล์หลัก
- `assets/` รูปภาพและเอกสาร PDF

## การดีพลอยขึ้น Cloudflare Pages
1. สร้าง Git repo ใหม่ (GitHub/GitLab) แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้
2. ไปที่ Cloudflare Dashboard → Pages → Create a project → Connect to Git
3. เลือก repo → Framework preset: **None** (เพราะเป็นเว็บสถิตล้วน)
4. Build command: *(ปล่อยว่าง)*, Output directory: `/` (root) หรือระบุเป็นโฟลเดอร์ที่มี `index.html`
5. กด Deploy
6. (ตัวเลือก) เชื่อมโดเมน → ตั้งค่า Custom Domain
7. อัปเดต `robots.txt` และ `sitemap.xml` โดยเปลี่ยน `https://example.org` เป็นโดเมนจริง

## การแก้ไขชื่อ/สี/ฟอนต์
- ปรับได้ใน `css/styles.css` และหัวข้อของแต่ละหน้า HTML

## หมายเหตุ
- ไฟล์ PDF หลักสูตรถูกวางไว้ที่ `assets/pdf/curriculum-fardu-ain-2559.pdf` และลิงก์จากหน้า `resources/downloads/` แล้ว
