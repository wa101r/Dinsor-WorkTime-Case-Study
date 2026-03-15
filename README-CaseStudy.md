# 🏢 Dinsor WorkTime - Leave Management System

*(Technical Case Study)*

> **Disclaimer (คำเตือน):**
> โปรเจกต์นี้จัดทำขึ้นเพื่อเป็น **Case Study** สำหรับใช้อธิบายสถาปัตยกรรมระบบ (System Architecture) และกระบวนการคิด (Problem Solving) เท่านั้น **จะไม่มีการเปิดเผย Source Code ของจริง ไม่มีการใช้ข้อมูลจริงของบริษัท และไม่มีภาพใดๆ ที่ปรากฏโลโก้ขององค์กรเด็ดขาด** เพื่อให้เป็นไปตามแนวทางการรักษาข้อมูลที่เป็นความลับ

---

## 📌 Project Overview

**Dinsor WorkTime** คือ Web Application ที่พัฒนาขึ้นมาเพื่อใช้เป็นระบบจัดการการลางานภายใน (Leave Management System) โดยมีเป้าหมายหลักเพื่อ **Digital Transformation** เปลี่ยนกระบวนการลางานแบบเดิมที่ใช้กระดาษและตรวจสอบยาก ให้เป็นระบบออนไลน์ทั้งหมด

**ปัญหาที่ระบบนี้เข้ามาแก้ไข (Core Problem Solved):**

- **พนักงาน (Employees):** ลดความซ้ำซ้อนในการเขียนใบลา สามารถเช็คโควต้าวันลาที่เหลือ และประวัติการลางานได้ด้วยตัวเองแบบ Real-time
- **หัวหน้างาน (Approvers):** ตรวจสอบและอนุมัติการลางานได้สะดวกขึ้น พร้อมมองเห็นภาพรวมของทีมเพื่อป้องกันไม่ให้พนักงานลางานชนกันในวันที่สำคัญ
- **ฝ่ายบุคคล (HR):** ลดขั้นตอนงานเอกสาร (Paperwork) ตรวจสอบง่ายขึ้น และสามารถสรุปผลเพื่อใช้ในการทำ Payload/Payroll ประจำเดือนได้อย่างถูกต้องและรวดเร็ว

---

## ⚙️ Tech Stack & Technologies

- **Frontend:** Vue.js (Nuxt.js 3), Tailwind CSS
- **Backend:** PHP (Laravel Framework), RESTful API
- **Database:** MySQL
- **3rd-Party APIs:** Google Calendar API, LINE Notify API

---

## 🏗️ System Architecture

ในโปรเจกต์นี้ ผมได้ออกแบบสถาปัตยกรรมระบบเป็นแบบ **Client-Server Architecture** เพื่อแยกส่วนการทำงานให้ชัดเจน (Separation of Concerns) ช่วยให้ง่ายต่อการขยายระบบ (Scalability) และการดูแลรักษา (Maintainability)

1. **Frontend (Nuxt.js 3):**
   - ทำงานในส่วนของ **User Interface (UI)** จัดการเรื่อง Routing และ State Management โดยใช้ Nuxt.js เพื่อให้ได้ระบบที่รวดเร็ว (Optimized Performance)
   - หน้าจอออกแบบตามหลัก Responsive Design ด้วย **Tailwind CSS**
   - ส่ง Request ไปยังระบบหลังบ้านผ่าน **RESTful API**

2. **Backend (Laravel):**
   - ทำหน้าที่เป็น **API Gateway** รับคำขอจาก Frontend และนำไปประมวลผลด้วย **Business Logic** ที่ซับซ้อน (เช่น การคำนวณวันหยุดชดเชย การหักโควต้า และการตรวจสอบสิทธิ์)
   - ตรวจสอบความปลอดภัยด้วย **Authentication & Authorization** กำหนดสิทธิ์ผู้ใช้งานให้แตกต่างกัน (Role-Based Access Control) ระหว่างพนักงาน, หัวหน้างาน และฝ่ายบุคคล

3. **Database (MySQL):**
   - ออกแบบฐานข้อมูลแบบ **Relational Database** กำหนดตารางและ Foreign Keys อย่างเป็นระบบเพื่อให้ข้อมูลเรื่อง โควต้า, ประวัติการลา, แผนก และข้อมูลพนักงานมีความสัมพันธ์กันอย่างถูกต้องและมี Data Integrity

**Flow การทำงานภาพรวม:**
`Frontend (Nuxt 3)  <── HTTP/REST ──>  Backend API (Laravel)  <── Query (Eloquent ORM) ──>  Database (MySQL)`

---

## 🚀 Key Features & Technical Challenges

ไฮไลท์และส่วนที่ท้าทายที่สุดของโปรเจกต์นี้ คือการเชื่อมโยงระบบ (Integration) เข้ากับ External Services ระดับองค์กร

### 🔴 Challenge 1: Google Calendar API Integration

**Concept:** เมื่อมีพนักงานกดลางานสำเร็จ ระบบจะต้องนำข้อมูลการลานั้นไปลงในปฏิทินส่วนกลางของทีมแบบอัตโนมัติ เพื่อให้ทุกคนเห็นความเคลื่อนไหว

- **Technical Solution & Problem Solving:**
  - **Authentication Mechanism:** ผมตัดสินใจใช้ **Service Account** เสียบเข้ากับ Google API แทนการใช้ OAuth 2.0 แบบปกติ (User-level) เพื่อทำ **Server-to-Server Authentication** ทำให้ Backend สามารถเขียน Event ลงใน Calendar กลางได้โดยตรง โดยที่พนักงานทุกคนไม่ต้องคอยกด Login with Google
  - **Overlapping Time Management:** ก่อนที่จะยิง API เพื่อทำจองตาราง ระบบต้องตรวจสอบ **Concurrency** และวันเวลาการลาที่ทับซ้อนกัน โดยคัดกรองตั้งแต่หน้า UI และเช็คย้ำอีกครั้งที่ Backend Logic นอกจากนี้ยังต้องจัดการเรื่อง Timezone Converter ให้ตรงกันระหว่างฝั่ง Server, ฝั่ง Database และฝั่ง Google Calendar เพื่อความแม่นยำที่สุด

### 🟢 Challenge 2: LINE Notify API Integration

**Concept:** เมื่อพนักงานกดลางาน หรือเมื่อมีการอนุมัติ/ปฏิเสธ ระบบจำเป็นต้องส่งข้อความแจ้งเตือนไปที่ "กลุ่ม LINE ของแผนก" นั้นๆ ทันทีแบบ **Real-time**

- **Technical Solution & Problem Solving:**
  - **Dynamic Targets:** การส่งแจ้งเตือนนี้ไม่ได้ตายตัวที่กลุ่มเดียว ผมจึงออกแบบ Database ให้เก็บ **LINE Notify Tokens** ที่ผูกกับ Table `departments` ทำให้ระบบสามารถระบุตัวตน (Identify) ได้ทันทีว่าพนักงานคนนี้อยู่แผนกไหน และยิง Request แจ้งเตือนไปยัง Token ของแผนกนั้นได้อย่างถูกต้อง
  - **Event-Driven Architecture:** ผมประยุกต์ใช้ Observer Pattern / Event Listeners ใน Laravel ทันทีที่การอัปเดตสถานะของเรคคอร์ดใน Database สำเร็จ (เช่น State เปลี่ยนเป็น `approved`) ระบบจะ Trigger โค้ดส่วน Notify ขึ้นมาทำงาน 백กกราวด์ เพื่อไม่ให้บล็อก (Block) การตอบกลับ Response ของฝั่ง Frontend ทำให้ได้ประสบการณ์ใช้งานที่ลื่นไหล

---

## 💡 What I Learned (Lessons Learned)

การพัฒนาโปรเจกต์ระดับ End-to-End นี้ เป็นประโยชน์อย่างมากต่อการยกระดับทักษะ **Seniority** ของผม โดยเฉพาะใน 3 ด้านนี้:

1. **System Design:** เห็นภาพชัดเจนถึงกระบวนการออกแบบสถาปัตยกรรมแบบแยกส่วน (Decoupled System) ระหว่างเทคโนโลยีที่ต่างสายกันอย่าง Laravel และ Nuxt 3 รวมถึงการคุยกันผ่าน JSON HTTP Request
2. **Third-Party Integrations:** ฝึกฝนการอ่าน Official Documentation อย่างละเอียด และเข้าใจระบบ Security / Auth protocols ของนักพัฒนาระดับโลก (Google Service Accounts)
3. **Business Logic into Code:** เข้าใจหลักการเปลี่ยนจาก "ความต้องการฝั่ง HR (Business Rules)" เช่น ลดโควต้าตามสัดส่วนเวลา ลางานล่วงหน้า การตรวจวันหยุดนักขัตฤกษ์ ให้ออกมาเป็น "Algorithms & Conditions" ที่มีประสิทธิภาพในฐานข้อมูล

---
*(End of Case Study)*
