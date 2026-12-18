# เว็บไซต์ผลงานจุลนิพนธ์ กลุ่ม DFHS ปีการศึกษา 2570

เว็บแบบ static: `index.html` (หน้ารวมผลงาน) และ `dfhs-01.html` ถึง `dfhs-06.html` (หน้าผลงานแต่ละกลุ่ม)
สไลด์นำเสนอและบทที่ 1 ลิงก์ไปที่ Google Drive (ไฟล์ต้องแชร์แบบ "ทุกคนที่มีลิงก์")

## วิธีเปิดบน GitHub Pages
1. สร้าง repository ใหม่บน GitHub (Public)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ไว้ที่หน้าแรกของ repository (index.html ต้องอยู่ชั้นนอกสุด)
3. ไปที่ Settings > Pages > Build and deployment เลือก Source: Deploy from a branch, Branch: main และโฟลเดอร์ / (root) แล้วกด Save
4. รอประมาณ 1–2 นาที เว็บจะอยู่ที่ https://<ชื่อผู้ใช้>.github.io/<ชื่อ repository>/

## แก้ไขข้อมูล
แก้ข้อความใน `src/works.json` แล้วรัน `python3 build.py works.json ../site` ในโฟลเดอร์ src (อยู่ในไฟล์ dfhs-site-source.zip)
