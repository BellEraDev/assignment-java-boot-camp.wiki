## คำอธิบาย
ออกแบบ RESTful API ของระบบงานตาม UI ที่กำหนดให้คือ
* [Shopping flow](https://github.com/up1/course_microservices-3-days/blob/master/slide/01-DESIGN-MICROSERVICE-WORKSHOP.pdf)


***

## E-commerce Flow
### Search by keyword "Adidas NMD"
![image](https://user-images.githubusercontent.com/67476386/155438633-3b166cb0-003f-4176-ad59-b2fa8b18efe9.png)
*** ลูกค้าสมัครสมาชิกและได้ login ระบบแล้ว
1. Search product by keyword
> ใส่ keyword ที่จะค้นหาสินค้า จากนั้นคลิกไอคอนสีส้มเพื่อทำการค้นหา
2. Choose a product
> จะแสดงรายการสินค้าที่ทำการค้นหาด้วย keyword จากนั้นคลิกที่สินค้าที่ต้องการ
3. Show product detail
> ระบบจะ redirect ไปยังหน้าข้อมูลสินค้าที่ต้องการ
4. Add product to basket
> คลิกปุ่ม "ใส่ตะกร้า" เพื่อเพิ่มสินค้าที่ต้องการลงใน basket
5. Show data in basket
> ระบบจะ redirect ไปยังหน้าแสดงข้อมูลสินค้าใน basket
6. Checkout
> คลิกปุ่ม "ชำระค่าสินค้า" เพื่อชำระค่าสินค้าที่จะสั่งซื้อ
7. Shipping
> ระบบจะ redirect ไปยังหน้า shipping ให้กรอกที่อยู่ที่จะจัดส่งสินค้า จากนั้นคลิกปุ่ม "ดำเนินการต่อ"
8. Payment
> จะแสดงหน้า payment ให้เลือกวิธีการชำระค่าสินค้าและใส่ข้อมูลตามที่ required
9. Confirm to order
> จากนั้นคลิกปุ่ม "สั่งซื้อสินค้า"
10. Summary
> ระบบจะ redirect ไปยังหน้า summary เพื่อแสดงใบแจ้งการชำระเงิน

***

## RESTful API
* API Search product by keyword
* API Product detail
* API Add to cart
* API Shopping detail
* API Add address for shipping
* API Payment

| Method | Url                             |     Description    | Sample Valid Request Body | Sample Valid Response Body |
|--------|---------------------------------|:------------------:|---------------------------|----------------------------|
| Get    | /api/v1/products/keyword/{keyword}       | ค้นหา product by keyword |                      |  [{ "_id": 01, "name": "POCA SHOE NMD Sneakers Fashion รองเท้า ลำลอง ผ้าใบ", "price": "1900", "salesPrice": "399", satisfiedScore: "3.5", "quantity": "70", "originalAddress": { "label": "30/167", "postalCode": "12110", "provinceCode": "01", "districtCode": "0116", "subDistrictCode": "011601" } , "description": "สวมใส่สบาย", "size": "30", "sizeUnit": "cm"}]  |
| Get    | /api/v1/products/{productID}    |  เรียก product detail by productID    |                  | { "_id": 01, "name": "POCA SHOE NMD Sneakers Fashion รองเท้า ลำลอง ผ้าใบ", "price": "1900", "salesPrice": "399", satisfiedScore: "3.5", "quantity": "70", "originalAddress": { "label": "30/167", "postalCode": "12110", "provinceCode": "01", "districtCode": "0116", "subDistrictCode": "011601" }, "description": "สวมใส่สบาย", "size": "30", "sizeUnit": "cm"} |

***

<img width="1198" alt="image" src="https://user-images.githubusercontent.com/67476386/155442494-9636fc0c-d8a6-49e9-b175-f8bc59ecfc00.png">








