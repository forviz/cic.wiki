# Release 1
ทำให้ระบบสามารถออกแบบและเพิ่มลบข้อมูลได้และ Export ข้อมูลได้อย่างถูกต้อง
- User ต้องสามารถ Login เพื่อใช้งานระบบได้
- User ต้องสามารถจัดการ Organization ได้ (เพิ่ม/ลบ/แก้ไข)
- User ที่เป็น Admin ของ Organization ต้องสามารถเพิ่ม/ลบ User ใน Organization ได้ และแต่งตั้งให้คนอื่นเป็น Role ต่างๆ ได้
- User ต้องสามารถเพิ่ม Space ใหม่ได้
- User ต้องสามารถเพิ่มลด ContentType ใหม่ได้
- User ต้องสามารถเพิ่มลด Field ใน ContentType ได้
- User ต้องสามารถเพิ่มลบ Entry ตาม ContentType ที่สร้างขึ้นมาได้
- User ต้องสามารถสร้าง APIKEY เพื่อใช้กับ Content Delivery API ได้
- User ต้องสามารถใช้ Content Delivery API เพื่อดึงข้อมูล JSON ออกไปใช้ได้

# Release 2
พัฒนาระบบโควต้าเพื่อวัดการใช้งานและเตรียมระบบจ่ายเงิน
- User สามารถ Register Client App เพื่อใช้งาน Content Management API ได้
- User สามารถใช้งาน Content Preview API ได้
- ระบบ สามารถบันทึกปริมาณการใช้งานของ Space/Organization ได้
- ระบบสามารถทำการตัดเงินค่าบริการอัตโนมัติจากผู้ใช้ได้ 