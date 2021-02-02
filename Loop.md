### การทำงานของ Loop ใน Python  
  * มี 2 ประเภทคือ` For` และ `While`  

While : จะเข้าไปทำงานใน loop นี้ได้เงื่อนไขที่เข้ามาต้องเป็น `จริง` เท่านั้นถึงจะทำใน loop ถ้า `ไม่จริง` จะไม่เข้ามาทำ (เช็คเงื่อนไขก่อนเข้าไปทำ) 

Syntax >>  `while เงื่อนไข :`   

ตัวอย่าง  

    i = 3  
    while i < 6:  
      print(i)  
      i += 1  

ผลลัพธ์  

    3,4,5  

For : เป็นการวนลูปแบบเป็นรอบๆ มีลำดับการวน มักจะใช้กับตัวแปรประเภท List, Tuple, Dictionary, Set หรือ String  

Syntax >> `for ตัวแปรที่จะมาเก็บค่า in ตัวแปรที่ต้องวนเข้าไปถึงเข้ามูล :  `

ตัวอย่าง  

    fruits = ["apple", "banana", "cherry"]  
    for x in fruits:  
      print(x)  

ผลลัพธ์  

    apple,banana,cherry  

