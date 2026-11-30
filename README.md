# ระบบเบิกจ่ายพัสดุ ผมต. บน GitHub Pages (เวอร์ชัน 2026-11-30.5)

หน้าเว็บอยู่ที่ GitHub Pages ส่วนข้อมูลยังอยู่ที่ Apps Script + Google Sheet เดิมทั้งหมด
(ชีต Register ร่วมกับ Dashboard, รูปใน Drive, อีเมล OTP, ลิงก์อนุมัติในอีเมล ใช้เหมือนเดิม)
หน้าเว็บไม่ได้อยู่ในกรอบของ Google แล้ว จึง **สแกนบาร์โค้ดด้วยกล้องสดได้** ใน Chrome / Safari

## ไฟล์ในโฟลเดอร์นี้
| ไฟล์ | หน้าที่ |
|---|---|
| index.html | หน้าเว็บระบบ (สร้างจาก apps-script/source/Index.source.html) |
| config.js | ที่อยู่ API (URL เว็บแอป Apps Script ที่ลงท้าย /exec) **ต้องแก้ 1 บรรทัด** |
| manifest.webmanifest, icon.svg | ให้กด "เพิ่มลงในหน้าจอหลัก" แล้วเปิดเหมือนแอป |
| .nojekyll | บอก GitHub ให้ใช้ไฟล์ตามที่วางไว้ |

## ขั้นที่ 1 อัปเดต Apps Script (ฝั่งข้อมูล)
1. เปิด Google Sheet ฐานข้อมูลระบบพัสดุ → Extensions → Apps Script
2. วาง `apps-script/Code.gs` ใหม่ทับทั้งไฟล์ และวาง `apps-script/Index.html` ใหม่ทับทั้งไฟล์ → บันทึก
3. Deploy → Manage deployments → ✏️ แก้ไข → Version: **New version** → Deploy
   (ต้องเป็น Execute as: **Me** และ Who has access: **Anyone** เหมือนเดิม)
4. คัดลอก **Web app URL** ที่ลงท้าย `/exec` เก็บไว้ (ใช้ในขั้นที่ 3)
5. ทดสอบ: เปิด `<URL /exec>?api=ping` ในเบราว์เซอร์ ต้องเห็น `{"ok":true,...}`

## ขั้นที่ 2 สร้างเว็บบน GitHub
1. สมัคร/เข้าสู่ระบบ https://github.com
2. มุมขวาบน **+ → New repository** ตั้งชื่อ เช่น `pmt-stock` เลือก **Public** → Create repository
   (GitHub Pages แบบฟรีต้องเป็น Public ข้อมูลพัสดุไม่ได้อยู่ในนี้ อยู่ใน Google Sheet ที่ต้องล็อกอินเท่านั้น)
3. ในหน้า repository กด **uploading an existing file** (หรือ Add file → Upload files)
   ลากไฟล์ทั้งหมดในโฟลเดอร์นี้ลงไป (index.html, config.js, manifest.webmanifest, icon.svg, .nojekyll, README.md) → **Commit changes**
   - ถ้าลาก `.nojekyll` ไม่ได้ (ไฟล์ซ่อน) ข้ามได้ ไม่กระทบการทำงาน
4. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save
5. รอ 1–2 นาที จะได้ที่อยู่เว็บ เช่น `https://<ชื่อผู้ใช้>.github.io/pmt-stock/`

## ขั้นที่ 3 ตั้งค่า config.js
1. ใน repository เปิดไฟล์ `config.js` → กดรูปดินสอ ✏️
2. แก้เป็น URL จากขั้นที่ 1 ข้อ 4
   ```js
   window.API_URL = 'https://script.google.com/macros/s/AKfy.../exec';
   ```
3. Commit changes รอประมาณ 1 นาที แล้วเปิดเว็บ GitHub Pages → เข้าสู่ระบบด้วยบัญชีเดิม

## ขั้นที่ 4 (แนะนำ) ให้ลิงก์เดิมพาไปเว็บใหม่
ชีต **Config** เพิ่ม key `FRONTEND_URL` = ที่อยู่เว็บ GitHub Pages (เช่น `https://<ชื่อผู้ใช้>.github.io/pmt-stock/`)
- คนที่เปิดลิงก์ `/exec` เดิม (เช่นที่ปักหมุดใน LINE) จะเห็นปุ่ม "เปิดระบบ" ไปหน้าใหม่
- `/exec?page=register` จะพาไปหน้าลงทะเบียนของเว็บใหม่
- ยังเปิดหน้าเดิมใน Apps Script ได้ที่ `/exec?legacy=1`
- ลิงก์ อนุมัติ/ไม่อนุมัติ ในอีเมล ยังทำงานที่ Apps Script เหมือนเดิม ไม่ต้องตั้งอะไรเพิ่ม
- ไม่ต้องกด Deploy ใหม่ ค่าใน Config มีผลทันที

## ใช้งานบนมือถือ
- เปิดใน **Chrome (Android)** หรือ **Safari (iPhone)** ครั้งแรกจะถามสิทธิ์กล้อง ให้กด **อนุญาต**
- เพิ่มเป็นไอคอนบนหน้าจอ: Chrome เมนู ⋮ → *เพิ่มลงในหน้าจอหลัก* / Safari ปุ่มแชร์ → *เพิ่มไปยังหน้าจอโฮม*
- เปิดจาก LINE: ระบบจะลองเปิดกล้องสดก่อน ถ้า LINE ไม่ยอม จะสลับเป็นปุ่ม "ถ่ายรูปบาร์โค้ด" อัตโนมัติ และมีปุ่มเปิดใน Chrome / Safari
- การเข้าสู่ระบบจำไว้ในแท็บนั้น 6 ชั่วโมงเหมือนเดิม

## เมื่อแก้หน้าจอในอนาคต
แก้ที่ `apps-script/source/Index.source.html` ไฟล์เดียว แล้วสร้างทั้ง 2 แบบ
```
cd apps-script/source
python3 build_index.py Index.source.html ../Index.html        # สำหรับ Apps Script
python3 build_pages.py Index.source.html ../../github-pages    # สำหรับ GitHub Pages (ไม่ทับ config.js)
```
จากนั้นอัปโหลด `index.html` ใหม่ทับใน GitHub (ไม่ต้องอัปโหลด config.js ซ้ำ)
ถ้าแก้ Code.gs ต้อง Deploy → New version เหมือนเดิม

## ถ้ามีปัญหา
| อาการ | สาเหตุ / วิธีแก้ |
|---|---|
| "ยังไม่ได้ตั้งค่า API_URL ในไฟล์ config.js" | แก้ config.js ตามขั้นที่ 3 |
| "เซิร์ฟเวอร์ไม่ได้ตอบเป็น JSON" | URL ต้องลงท้าย `/exec` (ไม่ใช่ `/dev`) และ Who has access ต้องเป็น Anyone |
| "เชื่อมต่อเซิร์ฟเวอร์ไม่ได้" | ยังไม่ได้ Deploy New version หลังวาง Code.gs ใหม่ หรือไม่มีอินเทอร์เน็ต |
| กล้องไม่เปิด | ตรวจว่าอนุญาตกล้องให้เว็บไซต์ (รูปแม่กุญแจหน้าที่อยู่เว็บ) และไม่ได้เปิดผ่าน `http://` |

## ย้อนกลับ
ลบ key `FRONTEND_URL` ในชีต Config ลิงก์ /exec จะกลับไปเปิดหน้าเดิมใน Apps Script ทันที
