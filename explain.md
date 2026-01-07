🚀 JavaScript Modern Syntax: Code Explanation
สรุปการทำงานของโค้ดทั้ง 5 กิจกรรม (Activity 1 - 5) เพื่อให้เข้าใจพื้นฐานและการประยุกต์ใช้ JavaScript อย่างมืออาชีพ! 💻✨

🟢 Activity 1: Variables & Data Types
"รากฐานสำคัญของโปรแกรมมิ่ง"

const vs let: โค้ดแสดงการใช้ const สำหรับค่าคงที่ (Constants) และ let สำหรับตัวแปรที่เปลี่ยนค่าได้

Template Literals: ใช้ ${} เพื่อนำตัวแปรไปใส่ใน String ได้อย่างสวยงาม

Type Coercion: การทดสอบความแปลกของ JS เช่น "5" + 2 ได้ "52" (String) แต่ "5" - 2 ได้ 3 (Number)

Truthy & Falsy: เข้าใจว่าค่าไหนบ้างที่ JS มองว่าเป็น false (เช่น 0, "", null)

Key takeaway: การเลือกใช้ const เป็นหลักช่วยให้โค้ดมีบั๊กน้อยลง

🔵 Activity 2: Functions & Arrow Functions
"เขียนฟังก์ชันให้สั้นและทรงพลัง"

Arrow Functions: ใช้ Syntax แบบ => ทำให้โค้ดสั้นลงมาก (Shorthand)

Rest Parameters (...): วิธีการรับพารามิเตอร์แบบไม่จำกัดจำนวนเข้ามาเป็น Array

Destructuring: การดึงข้อมูลจาก Object ออกมาใช้ในพารามิเตอร์โดยตรง เช่น { name, age }

Callbacks: การส่งฟังก์ชันหนึ่งเข้าไปทำงานในอีกฟังก์ชันหนึ่ง

Highlight: โค้ดมีการทำ Challenge: Calculator ที่ใช้ Object เก็บฟังก์ชันการคำนวณไว้ด้วยกัน

🟡 Activity 3: Control Flow & Logic
"การตัดสินใจและตรรกะของโปรแกรม"

Logic Rules: ใช้ if/else และ switch ในการแยกแยะเงื่อนไข (เช่น ช่วงอายุ หรือ เกรด)

Optional Chaining (?.): ป้องกันโปรแกรมพังเมื่อพยายามเข้าถึง Property ของค่าที่เป็น null

Short-Circuit (||): การกำหนดค่า Default ให้ตัวแปรอย่างรวดเร็ว

Form Validation: ตัวอย่างการใช้ Logic ตรวจสอบความถูกต้องของข้อมูลก่อนสมัครสมาชิก

🟠 Activity 4: Loops & Array Methods
"จัดการชุดข้อมูล (Array) อย่างมือโปร"

The Big Three:

map(): แปลงข้อมูลทุกตัวใน Array เป็นรูปแบบใหม่

filter(): คัดกรองเฉพาะข้อมูลที่ต้องการตามเงื่อนไข

reduce(): ยุบรวมข้อมูลทั้ง Array ให้เหลือค่าเดียว (เช่น ผลรวม หรือสถิติ)

Method Chaining: การเขียนคำสั่งต่อกันเป็นสาย เช่น กรองข้อมูลก่อนแล้วค่อยแปลง

🔴 Activity 5: Integration (Quiz App)
"การนำทุกอย่างมาประกอบร่างเป็นโปรเจกต์"

Logic: ใช้ forEach วนลูปโจทย์, ใช้ Math.random จำลองการตอบคำถาม

Reporting: ใช้ filter นับจำนวนข้อที่ถูก และคำนวณเกรดด้วยเงื่อนไข

Stats: ใช้ reduce สรุปภาพรวมว่าตอบถูก/ผิดกี่ข้อ

✅ บทสรุปสิ่งที่ได้เรียนรู้
Modern Syntax: ช่วยให้โค้ดอ่านง่ายและเขียนน้อยลง ✍️

Data Management: การใช้ Array Methods สำคัญมากในการจัดการข้อมูลจริง 📊

Code Quality: การใช้ Early Return และ Validation ช่วยให้โปรแกรมแข็งแกร่ง 🛡️
