# Features หลัก
- [1. ค้นหาหลักสูตรระดับปริญญาเอก]()
- [2. เพิ่มข้อมูลหลักสูตร]()

# Project management tools
<p align="center">
<a href="https://trello.com/th"><img src="https://github.com/Po-Pon/SW-Development-Tool-And-Environments-Group1/blob/main/Tasks/Task%201/trello_logo.png?raw=true" /></a>
</p>

* [ลิ้งค์ไปยังหน้า Trello (Project management tool)](https://trello.com/b/Mmikfal6/devtoolfinal)

# UI & User Flow
<p align="center">
<img src="https://github.com/Vichayuth/Devtool_Final/blob/main/picture/01.PNG?raw=true?raw=true" /></a>
</p>

## Techical
ในด้าน technical ของ feature การค้นหาหลักสูตรระดับปริญญาเอก สามารถอธิบายและแบ่งออกเป็นหัวข้อย่อยๆได้ ดังนี้

**Frontend**

ในส่วน Frontend เราจะมีการกำหนดขั้นตอนการพัฒนาอยู่ทั้งหมด 5 ขั้นตอน พร้อมกำหนดรายละเอียดคร่าวๆ ลงในแต่ละขั้นตอน ดังนี้

1. ออกแบบ UI เป็นการออกแบบหน้าตา UI ของการทำงานต่างๆ ที่เกี่ยวข้องกับ Feature การค้นหาหลักสูตรระดับปริญญาเอก โดยจมีหน้าหลักคือ

    - หน้าค้นหาหลักสูตรที่เปิด


2. ออกแบบ Business Logic เป็นการออกแบบตัว Frontend ให้ตอบสนองกับตัว Business ที่ต้องการจาก feature ตัวนี้
3. ทำการเขียนโค้ดเพื่อพัฒนาหน้า UI ต่างๆขึ้นมา ตามที่ได้ออกแบบไว้ใน 2 ขั้นตอนที่กล่าวไปข้างต้น โดยในส่วนนี้จะใช้ React.JS ในการพัฒนาเป็นหลัก โดยที่อาจจะมีการใช้เครื่องมืออื่นๆในการพัฒนาร่วมด้วย ยกตัวอย่างเช่น

    - HTML
    - CSS


4. ทำการ Test หรือก็คือ ทำการทดสอบตัว Frontend ที่พัฒนาจนเสร็จสิ้นแล้วในแต่ละส่วน ว่าสามารถทำงานได้สมบูรณ์ตามที่คาดหวังไว้หรือไม่ ไปจนถึงการทดสอบส่วนของ Frontend ที่เกี่ยวข้องทั้งหมด เพื่อทำการยืนยันความสมบูรณ์ในขั้นสุดท้าย
5. ทำการ Deploy เป็นขั้นตอนสุดท้ายในขั้นตอนการพัฒนาที่ได้กำหนดไว้ โดยเมื่อทำการทดสอบตัว Frontend จนสมบูรณ์แล้ว จะทำการ Deploy Frontend ในส่วนนั้นๆ โดยใช้ HEROKU

**Backend**

1. Findcourse API : API สำหรับการค้นหาหลักสูตรทั้งหมด

Design API

- End point: /course
- Request: GET
- Response: JSON

Develop

- ExpressJs เว็บเฟรมเวิร์คจาก NPM ที่ใช้สำหรับพัฒนาเว็บแอพพลิเคชันหรือเว็บไซต์บน Node.js




