# 📘 คู่มือการ Deploy ขึ้น GitHub Pages

คู่มือนี้จะนำคุณไปสู่การ Upload ไฟล์แผนงานนี้ขึ้น GitHub และเปิดให้เข้าถึงผ่าน Web URL

---

## 🎯 วิธีที่ 1: ผ่านหน้าเว็บ GitHub (ง่ายที่สุด)

### ขั้นตอนที่ 1: สร้าง Repository ใหม่

1. ไปที่ [github.com](https://github.com) แล้ว Login
2. คลิกปุ่ม **"+"** มุมขวาบน → เลือก **"New repository"**
3. ตั้งชื่อ Repository เช่น `utcc-marketing-plan-2569`
4. เลือก **Public** (ถ้าต้องการให้คนทั่วไปดูได้) หรือ **Private**
5. ✅ ติ๊ก **"Add a README file"** ไม่ต้องเลือก เพราะเราจะ upload เอง
6. คลิก **"Create repository"**

### ขั้นตอนที่ 2: Upload ไฟล์ทั้งหมด

1. ในหน้า Repository ใหม่ คลิก **"uploading an existing file"**
2. ลากไฟล์ทั้งหมดจากโฟลเดอร์นี้ลงไป:
   - `index.html`
   - `README.md`
   - `_config.yml`
   - `.gitignore`
3. ในช่อง Commit Message พิมพ์: `Initial commit — UTCC Marketing Plan 2569`
4. คลิก **"Commit changes"**

### ขั้นตอนที่ 3: เปิด GitHub Pages

1. ใน Repository ของคุณ ไปที่ **Settings** (แท็บบนสุด)
2. ในเมนูซ้าย คลิก **"Pages"**
3. ใต้หัวข้อ **"Build and deployment"**:
   - **Source**: เลือก **"Deploy from a branch"**
   - **Branch**: เลือก **`main`** / Folder: **`/ (root)`**
4. คลิก **"Save"**
5. รอประมาณ **1-2 นาที**
6. URL ของแผนงานจะปรากฏที่ด้านบนของหน้า เช่น:
   ```
   https://[your-username].github.io/utcc-marketing-plan-2569/
   ```

✅ เสร็จแล้ว! เปิด URL นี้ในเบราว์เซอร์ใดก็ได้ — แผนงานจะแสดงผลทันที

---

## 🛠️ วิธีที่ 2: ผ่าน Terminal / Command Line (สำหรับผู้ใช้ Git)

```bash
# 1. เข้าไปในโฟลเดอร์นี้
cd utcc_plan_2569_github

# 2. Initialize Git
git init

# 3. Add ไฟล์ทั้งหมด
git add .

# 4. Commit
git commit -m "Initial commit — UTCC Marketing Plan 2569"

# 5. Set main branch
git branch -M main

# 6. เชื่อมกับ Repository ที่สร้างไว้บน GitHub
git remote add origin https://github.com/[username]/[repo-name].git

# 7. Push ขึ้น GitHub
git push -u origin main
```

จากนั้นทำตามขั้นตอนที่ 3 ในวิธีที่ 1 เพื่อเปิด GitHub Pages

---

## 🔧 การแก้ไขเนื้อหา

หากต้องการแก้ไขเนื้อหาในแผน:

1. แก้ไขไฟล์ `index.html` (ใช้ Text Editor เช่น VS Code, Notepad++)
2. Save ไฟล์
3. Upload ไฟล์ใหม่ขึ้น GitHub (ใช้วิธีที่ 1 หรือ Git commands)
4. GitHub Pages จะอัพเดทอัตโนมัติภายใน 1-2 นาที

---

## 🌐 การเพิ่ม Custom Domain (ถ้าต้องการ)

หากต้องการใช้ Domain ของตัวเอง เช่น `plan2569.utcc.ac.th`:

1. ไปที่ Settings → Pages
2. ในช่อง **Custom domain** พิมพ์โดเมนของคุณ
3. คลิก Save
4. ตั้งค่า DNS Record (A หรือ CNAME) ที่ผู้ให้บริการโดเมน

---

## 📱 การแชร์

เมื่อ Deploy เสร็จแล้ว สามารถแชร์ URL ได้ทาง:
- LINE, Email
- ใส่ใน Slide นำเสนอ
- QR Code (ใช้เครื่องมือเช่น qr-code-generator.com)
- ลิงก์ในเอกสารทางการ

---

## ❓ ปัญหาที่พบบ่อย

### ภาษาไทยแสดงผลไม่ถูกต้อง
- เปิดด้วยเบราว์เซอร์สมัยใหม่ (Chrome, Edge, Safari)
- ตรวจสอบว่ามี Internet สำหรับโหลด Google Fonts

### GitHub Pages ไม่เปิด
- รอ 5-10 นาที (บางครั้งใช้เวลานานกว่าปกติ)
- ตรวจสอบว่าไฟล์ชื่อ `index.html` (ตัวเล็ก)
- ตรวจสอบว่าเลือก Branch `main` ใน Settings → Pages

### ต้องการให้เป็น Private
- ใช้ GitHub Pro plan
- หรือใช้บริการ Hosting อื่น เช่น Netlify, Vercel (รองรับ Private)

---

## 📞 สนับสนุน

หากมีคำถามเกี่ยวกับ:
- เนื้อหาแผนงาน → ฝ่ายสื่อสารการตลาด UTCC
- การใช้งาน Technical → ติดต่อ IT มหาวิทยาลัย

---

**Built with ❤️ for UTCC Marketing Communication Division**
