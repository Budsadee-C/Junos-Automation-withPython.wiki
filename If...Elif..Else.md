### การใช้ If...Elif...Else  
  * if : ถ้าเงื่อนไขที่เป็น `จริง` จะเข้าไปทำงาน block if เลย เมื่อทำเสร็จจะหลุดออกจาก if ไปทำงานคำสั่งถัดไปเลย ต่อให้มี elif..else ต่ออีกมันก็จะไม่ทำ ยกเว้นแต่ว่าจะเจอ if ต่ออีก  
 
  * elif : เมื่อเงื่อนไขคำสั่ง `if` ด้านบน นั้น `ไม่เป็นจริง ` จะไล่เช็คเงื่อนไขลงมาเรื่อยๆ  
    ถ้าผลลัพธ์ของเงื่อนไข elif เป็น `จริง` มันจะเข้าไปทำคำสั่งใน block นี้ เมื่อทำเสร็จมันจะหลุดก็กลุ่ม if..elif ไล่ทำงานตามคำสั่งอื่นถัดไป  

  * else : เมื่อไล่เช็คไปทุกเงื่อนไขแล้ว else จะเป็นของที่เหลือจากที่ไม่ใช่เงื่อนไขที่ไล่เช็คไป เมื่อมี else ต่อให้ไม่ตรงตามเงื่อนไขอะไรเลย สุดท้ายมันจะเข้า else  

### ตัวอย่างการใช้ if..elif  

    a = 33  
    b = 33  
    if b > a:  
      print("b is greater than a")  
    elif a == b:  
      print("a and b are equal")  

ผลลัพธ์  

    a and b are equal

### ตัวอย่างการใช้ if..elif..else    

    a = 200  
    b = 33  
    if b > a:  
      print("b is greater than a")  
    elif a == b:  
      print("a and b are equal")  
    else:  
      print("a is greater than b")  

ผลลัพธ์  

    a is greater than b  

Note: ในการเขียน python นั้น จะมีแต่ if ก็ไล่ลงมาก็ได้แต่มันจะไล่  


***
  * [ย้อนกลับหน้า Python ฉบับผู้เริ่มต้น](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Python-%E0%B8%89%E0%B8%9A%E0%B8%B1%E0%B8%9A%E0%B8%9C%E0%B8%B9%E0%B9%89%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99#%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%82%E0%B8%B5%E0%B8%A2%E0%B8%99-python)
