## ความสามารถต่าง ๆ

1. แสดงโพสต์ต่าง ๆ ของเหล่าสมาชิก BNK48 โดยดึงข้อมูลจากเพจเฟสบุ้คสาธารณะของสมาชิกทั้งหมด 28 คนมาแสดงผลบน Feed ที่เดียว เรียงตามเวลาจากใหม่ไปเก่า
2. Bookmark โพสต์ที่ชื่นชอบได้ และสามารถกลับมาดูโพสต์ที่ตนเอง bookmark ไว้ได้
3. กรองการแสดงผลข้อมูลโพสต์ของสมาชิก BNK48 ได้ว่าต้องการเลือกดูใครโดยเฉพาะ

## การออกแบบหน้าจอ

1. หน้าหลัก หรือ New Feed

   <img src="https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/Screenshot_1511535828.png" width="300px">

2. หน้า Filter สำหรับเลือกดูโพสต์เฉพาะสมาชิกที่ต้องการ

   <img src="https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/Screenshot_1511535833.png" width="300px">

3. หน้า Bookmark เพื่อดูโพสต์ที่ Bookmark ไว้

   <img src="https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/Screenshot_1511535846.png" width="300px">

   <img src="https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/Screenshot_1511535863.png" width="300px">

## APIs ที่ใช้งาน

แอพได้ใช้งาน Graph API ของเฟสบุ้ค แต่เพื่อความสะดวกต่าง ๆ จึงได้พัฒนาเซิร์ฟเวอร์แยกขึ้นมาอีกตัวสำหรับทำหน้าที่เป็น **ผู้ส่งต่อ** ข้อมูลจาก Graph API โดยเซิร์ฟเวอร์ถูกติดตั้งไว้บนเซิร์ฟเวอร์ส่วนตัวซึ่งอยู่บน Digital ocean โดยใช้ Flask พัฒนาขึ้น

**URL:** http://www.cloudian.in.th/bnk48

#### ร้องขอข้อมูลโพสต์เฉพาะสมาชิก

**Parameter:** GET /<member_name>

**Response:**

![](https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/feed-example.png)

ด้านล่าง คือส่วนของ **"data": Array[25]**

![](https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/data-example.png)

**Example:** http://cloudian.in.th/bnk48/cherprang

#### ร้องขอข้อมูลโพสต์ชุดถัดไป (เรียกได้ทีละ 25 โพสต์)

**Parameter:** Get /next/<base64_next_paging_url>

**Response:**

![](https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/next-example.png)

![](https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/next-example2.png)

**Example:** http://cloudian.in.th/bnk48/next/aHR0cHM6JTJGJTJGZ3JhcGguZmFjZWJvb2suY29tJTJGdjIuMTElMkYxNjM5NjYxMjU2MzI5MTQ4JTJGZmVlZCUzRmFjY2Vzc190b2tlbj03MjgyMDY1OTQwNTExNTQlMjU3Q2IwZmZmZTUzZTQ0NTViNjc0MWQwODY0MTliNDM1ZWNjJmZpZWxkcz1jcmVhdGVkX3RpbWUlMjUyQ21lc3NhZ2UlMjUyQ3Blcm1hbGlua191cmwlMjUyQ2F0dGFjaG1lbnRzJTI1N0J0eXBlJTI1MkN0YXJnZXQlMjUyQ21lZGlhJTI1MkNzdWJhdHRhY2htZW50cyUyNTdEJmxpbWl0PTI1JmFmdGVyPVEyYzRVMXBYTlRCWU0wWXhXbGhLTlZnelRqQmlNMG8xV0RKc2EwUjVVWGhPYWswMVRtcFpBZUUxcVZUSk5la2sxVFZSUk5FOXFTVFZOZW10NVQwUlZORTlVVlRGTmVtTTBUVVJKZVUxNmExQkVSMFpBM1lWWTVlbVJIT1hsbFZqbHdXa0U0YUUxVVdYcFBWRmt5VFZSSk1VNXFUWGxQVkVVd1QwWTRlRTU2U1hwTlZGVjRUMFJqTTA5VVpBM2ROUkdjeFJIZFNNR0ZYTVd4Q2JHNUlaQVZkSlFnWkRaRA==

## Unit Testing

![](https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/testing.png)

## Download App

**APK Link:** https://drive.google.com/open?id=11zEly-3GSRt4Gg2tnYTw5KTOJ7T6k581

**Play store link:** https://play.google.com/store/apps/details?id=kmitl.fina.boonyarith58070077.bnk48feed

แอพพลิเคชันใน Play store เป็นไฟล์ที่ยังไม่อัพเดต เนื่องจากมีปัญหาเรื่องลิขสิทธิ์ที่ทาง Play store เข้าใจผิดว่าภาพของ BNK48 เป็นภาพที่ผิดกฏ ได้ส่งเมล์ติดต่อทาง Google เรียบร้อยแล้ว กำลังรอคำตอบครับ

## Video
Not done yet