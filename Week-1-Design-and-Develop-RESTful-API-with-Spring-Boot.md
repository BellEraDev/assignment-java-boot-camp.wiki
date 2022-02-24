## คำอธิบาย
ออกแบบ RESTful API ของระบบงานตาม UI ที่กำหนดให้คือ
* [Shopping flow](https://github.com/up1/course_microservices-3-days/blob/master/slide/01-DESIGN-MICROSERVICE-WORKSHOP.pdf)

## E-commerce Flow
search by keyword "Adidas NMD"
* Search product by keyword
** ใส่ keyword ที่จะค้นหาสินค้า จากนั้นคลิกไอคอนสีส้มเพื่อทำการค้นหา
* Choose a product
** จะแสดงรายการสินค้าที่ทำการค้นหาด้วย keyword จากนั้นคลิกที่สินค้าที่ต้องการ
* Show product detail
** ระบบจะ redirect ไปยังหน้าข้อมูลสินค้าที่ต้องการ
* Add product to basket
** คลิกปุ่ม "ใส่ตะกร้า" เพื่อเพิ่มสินค้าที่ต้องการลงใน basket
* Show data in basket
** ระบบจะ redirect ไปยังหน้าแสดงข้อมูลสินค้าใน basket
* Checkout
** คลิกปุ่ม "ชำระค่าสินค้า" เพื่อชำระค่าสินค้าที่จะสั่งซื้อ
* Shipping
** ระบบจะ redirect ไปยังหน้า shipping ให้กรอกที่อยู่ที่จะจัดส่งสินค้า จากนั้นคลิกปุ่ม "ดำเนินการต่อ"
* Payment
** จะแสดงหน้า payment ให้เลือกวิธีการชำระค่าสินค้าและใส่ข้อมูลตามที่ required
* Confirm to order
** จากนั้นคลิกปุ่ม "สั่งซื้อสินค้า"
* Summary
** ระบบจะ redirect ไปยังหน้า summary เพื่อแสดงใบแจ้งการชำระเงิน

![image](https://user-images.githubusercontent.com/67476386/155435435-2036180d-d467-497f-a558-92ad8121ef0e.png)


