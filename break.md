### Breaks  
  *  เป็นคำสั่งที่ใช้สำหรับ `หยุดการทำงานใน loop` เมื่อเข้าเงื่อนไขและเจอคำสั่ง break จะหลุดออกมาจาก loop นั้นทันที ไม่มีการทำงาน แต่จะกระโดดไปทำงานในคำสั่งต่อมา นอกเหนือจาก block ของ loop  

ตัวอย่าง  
  
    i = 1  
    while i < 6:  
      print(i)  
      if i == 3:  
        break  
      i += 1  

ผลลัพธ์  

    1,2,3   

ตัวอย่าง  

    fruits = ["apple", "banana", "cherry"]  
    for x in fruits:  
      if x == "banana":  
        break  
      print(x)  

ผลลัพธ์  

    apple