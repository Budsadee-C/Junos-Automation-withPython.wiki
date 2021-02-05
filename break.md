### Breaks  
  *  เป็นคำสั่งที่ใช้สำหรับ `หยุดการทำงานใน loop` เมื่อเข้าเงื่อนไขและเจอคำสั่ง break จะหลุดออกมาจาก loop นั้นทันที ไม่มีการทำงาน แต่จะกระโดดไปทำงานในคำสั่งต่อมา นอกเหนือจาก block ของ loop  

### ตัวอย่างการใช้ break ร่วมกับคำสั่ง `while` และ `if ` 
  
    i = 1  
    while i < 6:  
      print(i)  
      if i == 3:  
        break  
      i += 1  

ผลลัพธ์  

    1,2,3   

### ตัวอย่างการใช้ break ร่วมกับ `for` และ `if`  

    fruits = ["apple", "banana", "cherry"]  
    for x in fruits:  
      if x == "banana":  
        break  
      print(x)  

ผลลัพธ์  

    apple  


***
  * [ย้อนกลับหน้า Python ฉบับผู้เริ่มต้น](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Python-%E0%B8%89%E0%B8%9A%E0%B8%B1%E0%B8%9A%E0%B8%9C%E0%B8%B9%E0%B9%89%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99#%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%82%E0%B8%B5%E0%B8%A2%E0%B8%99-python)
