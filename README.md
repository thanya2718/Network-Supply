# Network Supply – deployable storefront template

เว็บไซต์ใหม่ที่อ้างอิงโครงสร้างการใช้งานของ https://www.satsdigital.com/ (ตรวจสอบ 15 ธันวาคม 2026) ไม่ใช่ source code หรือสำเนาภาพ/แบรนด์ของเว็บไซต์ต้นฉบับ ไม่มีการเชื่อมต่อกับเว็บไซต์ดังกล่าว ข้อมูลสินค้า ราคา สต๊อก และภาพ SVG เป็นตัวอย่างสำหรับแก้ไขก่อนใช้งานจริง

## Deploy
1. แตก ZIP แล้วเปิดโฟลเดอร์ network-store-source
2. Netlify manual deploy: ลากโฟลเดอร์ `public` ไปที่ https://app.netlify.com/drop (ไฟล์ตั้งค่า root netlify.toml จะไม่ถูกใช้ในวิธีนี้ ให้ใช้ _headers ใน public ซึ่งจัดให้แล้ว)
3. หรืออัปโหลด network-store-source ทั้งโฟลเดอร์ไป GitHub แล้ว Import repository ใน Netlify: Build command ว่าง, Publish directory = `public` (netlify.toml ตั้งไว้แล้ว)
4. Hosting ทั่วไป: อัปโหลดเนื้อหาภายใน `public` ไปยัง document root เช่น public_html; ตั้ง security headers ตาม hosting
5. Preview ในเครื่อง: `python -m http.server 8000 --directory public` แล้วเปิด http://localhost:8000 หรือเปิด public/index.html โดยตรง (บางเบราว์เซอร์อาจจำกัด localStorage)

## ปรับแต่ง
- `public/assets/catalog.js`: ชื่อแบรนด์, contactEmail, contactPhone, vatRate (ตัวอย่าง 7%), categories, products. ใช้ SKU ไม่ซ้ำ, category/sub ตรงกับรายการ, stock เป็นจำนวนเต็ม, price/oldPrice เป็นตัวเลขไม่ติดลบ, image เป็น path ภายใน public, group = featured/new/best
- `public/assets/style.css`: สีและ responsive layout
- `public/index.html`: โลโก้ ข้อความหน้าแรก เมนู metadata และฟอร์ม
- `public/assets/app.js`: การทำงาน หน้าเนื้อหาและ banner
- `public/assets/*.svg`: ภาพประกอบวาดด้วย SVG เปลี่ยนเป็นภาพที่มีสิทธิ์ใช้ได้

## สิ่งที่ใช้งานได้
หน้าแรก แบนเนอร์ 3 ชุด (กดสลับ), หมวดสินค้า 16 หมวด, หมวดย่อย, สินค้าตัวอย่าง 24 รายการ, ค้นหาชื่อ/SKU/หมวด, กรองสต๊อก, เรียงราคา, รายละเอียดสินค้า, ตะกร้าบันทึกในเบราว์เซอร์, เพิ่ม/ลด/ลบจำนวน, VAT ประมาณการ, export CSV, พิมพ์รายการ, หน้าข้อมูลร้านค้าแบบ placeholder, แบบฟอร์มขอราคาโหมดสาธิต

## เปิดรับคำขอราคาจริง (Netlify เท่านั้น)
ค่าเริ่มต้น `enableNetlifyForms: false` ไม่ส่งข้อมูลผู้ใช้ไปเซิร์ฟเวอร์และไม่มีการจัดเก็บข้อมูลติดต่อใน JavaScript. เมื่อพร้อม ให้เปิด Form detection ใน Netlify, deploy ใหม่ให้ระบบตรวจจับ `quote-request`, ตรวจสอบฟอร์มใน dashboard, ตั้งนโยบายข้อมูลส่วนบุคคลจริง, เปลี่ยน `enableNetlifyForms: true` และ deploy อีกครั้ง จากนั้นส่งข้อมูลทดสอบและตรวจใน dashboard ว่าได้รับจริง ก่อนเปิดรับลูกค้า. การตั้งค่าบัญชี Netlify อาจต่างกันตามแผน. สำหรับ hosting อื่น ต้องพัฒนา endpoint รับฟอร์มเอง. ระบบไม่ยืนยันราคา/สต๊อกฝั่ง server; คำขอราคาเป็น non-binding และผู้ดูแลต้องตรวจสอบใหม่ทุกครั้ง. ไม่ได้ทดสอบส่งฟอร์มไป Netlify จริง

## ข้อจำกัดก่อนเปิดขายจริง
ไม่มีระบบสมาชิกจริง, admin/database, inventory synchronization, payment gateway, tax invoice, shipping calculation, checkout ที่ผูกพัน, payment verification, หรือการย้ายรายการจากต้นฉบับ. ต้องแทนข้อมูลตัวอย่างทั้งหมด, เติมช่องทางติดต่อจริง, ปรับนโยบายและ VAT ให้ตรงธุรกิจ, ทดสอบความปลอดภัยและข้อมูลส่วนบุคคล และพิจารณาใช้ระบบ e-commerce เช่น OpenCart หากต้องการระบบหลังบ้านครบถ้วน. การใช้โลโก้ ภาพ หรือเนื้อหาต้นฉบับต้องมีสิทธิ์จากเจ้าของ.

## การตรวจสอบก่อนส่งมอบ
ผ่าน Node.js syntax check, ตรวจ SKU/หมวด/ไฟล์รูปครบ, ทดสอบ UI ด้วย Chromium โดยโหลด HTML/CSS/JS แบบ inline เนื่องจากสภาพแวดล้อมบล็อกการเปิด URL และ file URL โดยตรง: แสดงสินค้า, ค้นหา, รายละเอียด, ตะกร้า, VAT, CSV, ฟอร์มสาธิต, ลบสินค้า, หมวด, sort/filter และความกว้างมือถือผ่าน. การทดสอบนี้ใช้ localStorage จำลอง ไม่ได้ยืนยันการโหลดจริงหลัง deploy หรือ persistence หลัง reload ใน origin จริง. ต้องทดสอบซ้ำบน hosting ก่อนใช้งานจริง.
