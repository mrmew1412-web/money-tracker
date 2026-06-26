# 💰 บัญชีรายรับรายจ่าย

เว็บแอพจดบันทึกรายรับรายจ่ายรายเดือน ใช้งานได้ทั้งมือถือและคอมพิวเตอร์

## ฟีเจอร์

- ✅ บันทึกรายรับ/รายจ่าย แยกตามหมวดหมู่
- ✅ ดูรายการตามวันและเดือน
- ✅ Dashboard สรุปยอด 6 เดือนย้อนหลัง
- ✅ ตั้งงบประมาณรายเดือน พร้อม progress ring
- ✅ แสดงสัดส่วนรายจ่ายตามหมวด
- ✅ บันทึกข้อมูลในเครื่อง (localStorage)
- ✅ รองรับมือถือและคอมพิวเตอร์ (Responsive)

## วิธีโฮสต์บน GitHub Pages

### ขั้นตอน

1. **สร้าง Repository ใหม่บน GitHub**
   - ไปที่ https://github.com/new
   - ตั้งชื่อ เช่น `money-tracker`
   - เลือก **Public**
   - กด **Create repository**

2. **อัพโหลดไฟล์**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: money tracker app"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/money-tracker.git
   git push -u origin main
   ```

3. **เปิด GitHub Pages**
   - ไปที่ Settings → Pages
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)**
   - กด **Save**

4. **เข้าใช้งาน**
   - รอ 1-2 นาที แล้วเข้าที่:
   - `https://YOUR_USERNAME.github.io/money-tracker`

### ติดตั้งเป็นแอพบนมือถือ (PWA)
- **iOS**: เปิดใน Safari → Share → Add to Home Screen
- **Android**: Chrome จะแสดง popup ให้ติดตั้งอัตโนมัติ

## โครงสร้างไฟล์

```
money-tracker/
├── index.html      # แอพหลัก (ไฟล์เดียว)
├── manifest.json   # PWA manifest
└── README.md       # คู่มือนี้
```

## หมายเหตุ

ข้อมูลจะถูกเก็บไว้ใน browser (localStorage) ไม่มีการส่งข้อมูลออกไปที่ server
ถ้าล้าง cache browser ข้อมูลจะหายไป หากต้องการสำรองข้อมูล แนะนำให้ screenshot หรือพัฒนาต่อให้ export CSV ได้
