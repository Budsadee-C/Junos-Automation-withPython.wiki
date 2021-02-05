### input ฟังก์ชั่น  
  * ในบางการทำงานต้องมีการรับค่าข้อมูลมาจากผู้ใช้งานโดยผ่าน Keyboard ฟังก์ชั่นที่ใช้ในการเรียกการรับค่าข้อมูลจากผู้ใช้ทาง keyboard คือ `input` และประเภทของข้อมูลที่รับเข้ามานั้น ไม่ว่าค่าที่รับเข้ามาจะเป็นตัวเลขล้วนหมดเลยก็ตาม จะจัดอยู่ในรูปแบบ String ดังนั้นก่อนการนำไปใช้ต้องมีการ Covert/Casting Type ก่อน  

Syntax >> `ตัวแปรที่มารับค่า = input("ข้อความที่จะปรากฏบนหน้าจอ")`  

### ตัวอย่างการรับค่าจากทางหน้าจอ ผ่านคำสั่ง `input  `

    name = input("What's your name? ")  
    print("Nice to meet you " + name + "!")  
    age = input("Your age? ")  
    print("So, you are already " + age + " years old, " + name + "!")   

ผลลัพธ์  

    What's your name? Melisa  
    Nice to meet you Melisa!  
    So, you are already 26 years old, Melisa!  

 * Note : function ที่ใช้ดูชนิดของตัวแปรใช้คำสั่ง `type(ตัวแปร)`  

***

### Convert / Casting type  
>  คือการกำหนดหรือเปลี่ยนชนิดของข้อมูลที่จัดเก็บ โดยส่วนใหญ่แล้ว  
>  * int()   
>  * float()  
>  * str()  
 
  * Note : เราสามารถ convert string -> int/float/oct/hex ได้ `แต่เราไม่สามารถ convert จาก type อื่นไปหา type อื่นได้`  
  เช่น ไม่สามารถ covert int -> float หรือ float -> int  

### ตัวอย่างการ `convert` ข้อมูล  

    a = "53" #เป็นตัวแปรชนิด String  
    a = int(a) # เปลี่ยนชนิดตัวแปรเป็น integer   
    b = int("0x12F", base=16) # คำสั่งนี้ต้องการแปลงจากฐาน 16 เป็นฐาน 10  

Note :`0x` เป็น prefix ที่บอกว่าค่าข้อมูลนีจัดอยู่ในรูปฐาน 16 ส่วน ถ้ามี `0o` นำหน้าค่าตัวเลขจะเป็นฐาน 8  
สามารถศึกษาเพิ่มเติมได้จาก [convert type](https://www.digitalocean.com/community/tutorials/how-to-convert-data-types-in-python-3)  


***
  * [ย้อนกลับหน้า Python ฉบับผู้เริ่มต้น](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Python-%E0%B8%89%E0%B8%9A%E0%B8%B1%E0%B8%9A%E0%B8%9C%E0%B8%B9%E0%B9%89%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99#%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%82%E0%B8%B5%E0%B8%A2%E0%B8%99-python)