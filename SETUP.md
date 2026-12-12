# คู่มือติดตั้ง "ไฟบ้านเรา" (ฟรี ทำครั้งเดียว ~20 นาที)

## 1. สร้าง Firebase (ฐานข้อมูล)
1. เข้า https://console.firebase.google.com → Create project (ปิด Google Analytics ได้)
2. **Build → Authentication → Get started** แล้วเปิด 2 อย่าง: **Anonymous** และ **Google**
3. **Build → Firestore Database → Create database** → เลือก location `asia-southeast1` → Production mode
4. แท็บ **Rules** → ลบของเดิม วางเนื้อหาไฟล์ `firestore.rules` → แก้ `your@gmail.com` เป็นอีเมล Google ของคุณ → Publish
5. ⚙️ **Project settings → Your apps → </> (Web)** → ตั้งชื่อ → คัดลอกค่า `apiKey, authDomain, projectId, appId`

## 2. ใส่ค่าลงแอป
เปิด `index.html` หาบรรทัด `const firebaseConfig=` วางค่าจากข้อ 1.5 และแก้ `ADMIN_EMAIL` เป็นอีเมลเดียวกับข้อ 1.4

## 3. ขึ้นเว็บฟรีด้วย GitHub Pages
1. สมัคร https://github.com → New repository (Public) ชื่อเช่น `fitfam`
2. **Add file → Upload files** → ลากทุกไฟล์ในโฟลเดอร์นี้ → Commit
3. **Settings → Pages** → Branch `main` / root → Save → รอ 1–2 นาที ได้ลิงก์ `https://ชื่อคุณ.github.io/fitfam/`
4. กลับไป Firebase → **Authentication → Settings → Authorized domains → Add** `ชื่อคุณ.github.io`

## 4. ใช้งาน
- **หลังบ้าน (คุณ):** `https://ชื่อคุณ.github.io/fitfam/#admin` → เข้าด้วย Google → เพิ่มท่า → เพิ่มสมาชิก → จัดตาราง
- **คนในบ้าน:** ส่งลิงก์ `https://ชื่อคุณ.github.io/fitfam/` ทาง LINE → เปิดด้วย **Chrome** → เลือกชื่อตัวเอง → เมนู ⋮ → **เพิ่มลงในหน้าจอหลัก / ติดตั้งแอป**

## หมายเหตุ
- คลิปของตัวเอง: อัป YouTube แบบ **Unlisted** หรือ Google Drive (แชร์ "ทุกคนที่มีลิงก์") แล้วใส่ลิงก์ในช่องวิดีโอ
- ถ้าแก้ไฟล์แล้วอัปใหม่ เปิดแอปปิด-เปิด 1 ครั้งเพื่อรับเวอร์ชันใหม่
