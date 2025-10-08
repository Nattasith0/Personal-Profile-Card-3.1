# 🧑‍💻 Personal Profile Card – React Challenge Lab

โปรเจกต์นี้เป็นส่วนหนึ่งของการฝึกพัฒนาเว็บด้วย **React.js**  
โดยมุ่งเน้นการฝึกใช้ **Component, State, Props, Event, Conditional Rendering**  
พร้อมปรับแต่ง **UI/UX** ให้สวยงามและมีความเป็น Interactive

---

## 🚀 โครงสร้างไฟล์หลัก

personal-profile-lab/
│
├── src/
├── ProfileCard.jsx 
├── ProfileCard.css 
└── App.jsx 


---

## 🧩 Challenge ที่ทำครบ

### ✅ Challenge 1: Basic Info + Social Links
- แสดงข้อมูลพื้นฐานของนักศึกษา (ชื่อ, สาขา, ปี, GPA ฯลฯ)
- ใช้ props จาก object `profile` ที่ส่งจาก App.jsx
- เพิ่ม Social Media icons (Twitter, GitHub, Instagram, Facebook)

### ✅ Challenge 2: Theme Toggle + Achievements
- เพิ่ม **ปุ่มสลับโหมด Light/Dark**  
  → ใช้ `useState` และบันทึกค่าลง `localStorage`
- เพิ่ม **Achievement Badges**  
  → แสดงเมื่อ GPA ≥ 3.5 หรือมีทักษะ ≥ 5 รายการ
- ใช้ CSS gradient และ pulse animation

### ✅ Challenge 3: Interactive Features
- เพิ่มตัวนับ **View Count** เมื่อคลิกการ์ด
- สามารถคลิก **Hobbies** เพื่อเพิ่ม/ลบ “⭐ Favorite”
- ปรับ Contact ปุ่มให้เปิด **Contact Form แบบ Modal**
- เมื่อส่งฟอร์มจะแสดงข้อความ “ส่งสำเร็จ” (mock submission)

---

## 🧠 ฟีเจอร์เพิ่มเติม (Extra Credit)
- โมดัล Contact Form มีพื้นหลังเบลอและแอนิเมชัน fade-in
- ปุ่ม hover มีการเคลื่อนไหว smooth
- รองรับ Responsive ทั้งจอคอมและมือถือ
- โหมดมืดใช้ `:root.dark` เพื่อควบคุมธีมทั้งหมดด้วย class เดียว

---

## 🛠️ วิธีรันโปรเจกต์

```bash
# 1. ติดตั้ง dependencies
npm install

# 2. รันโปรเจกต์ (พัฒนา)
npm run dev

# 3. เปิดเบราว์เซอร์ไปที่
http://localhost:5173



