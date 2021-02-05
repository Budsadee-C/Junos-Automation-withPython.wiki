### การทำงานของ Loop ใน Python  
 มี 2 ประเภทคือ` For` และ `While`  

  * While : จะเข้าไปทำงานใน loop นี้ได้เงื่อนไขที่เข้ามาต้องเป็น `จริง` เท่านั้นถึงจะทำใน loop  
          ถ้า `ไม่จริง` จะไม่เข้ามาทำ (เช็คเงื่อนไขก่อนเข้าไปทำ) 

Syntax >>  `while เงื่อนไข :`   

### ตัวอย่างการใช้ while ในการวนลูป  

    i = 3  
    while i < 6:  
      print(i)  
      i += 1  

ผลลัพธ์  

    3,4,5  

***

  * For : เป็นการวนลูปแบบเป็นรอบๆ มีลำดับการวน มักจะใช้กับตัวแปรประเภท List, Tuple, Dictionary, Set หรือ String  

Syntax >> `for ตัวแปรที่จะมาเก็บค่า in ตัวแปรที่ต้องวนเข้าไปถึงเข้ามูล :  `

### ตัวอย่างการใช้ for ในการวนลูป  

    fruits = ["apple", "banana", "cherry"]  
    for x in fruits:  
      print(x)  

ผลลัพธ์  

    apple,banana,cherry  


***

### Method ที่สำคัญที่ใช้ในลูป for  

`range()` : เมื่อใช้ range คู่กับ for แล้วนั่นหมายถึงจำนวนรอบที่จะวน เช่น  

    for x in range(6):  
      print(x)  

ผลลัพธ์จากตัวอย่างนี้จะ print `0,1,2,3,4,5`  

### ตัวอย่างการใช้ range()

    for x in range(2, 6):  
      print(x)  

ผลลัพธ์จากตัวอย่างนี้จะพิมพ์ `2,3,4,5`  

    for x in range(2, 30, 3):  
      print(x)  

ผลลัพธ์ที่ได้จากตัวอย่างนี้จะพิมพ์ `2,5,8,11,14,17,20,23,26,29`  


***
  * [ย้อนกลับหน้า Python ฉบับผู้เริ่มต้น](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Python-%E0%B8%89%E0%B8%9A%E0%B8%B1%E0%B8%9A%E0%B8%9C%E0%B8%B9%E0%B9%89%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99#%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%82%E0%B8%B5%E0%B8%A2%E0%B8%99-python)
