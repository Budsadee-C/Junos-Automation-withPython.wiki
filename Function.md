### Function  
  * คือ block ของคำสั่งที่จะทำงานก็ต่อเมื่อมีการ เรียกใช้ฟังก์ชั่นนั้นๆ 
  * Syntax >> `def ตามด้วยชื่อฟังก์ชั่น(จะมีพารามิเตอร์หรือไม่มีก็ได้) :` เช่น    

       `def addValue(num1,num2): `  

  * ส่วนเวลาเรียกใช้ฟังก์ชั่นนั้น จะเรียกโดยใช้ `ชื่อฟังก์ชั่นที่ต้องการเรียก(ค่าที่ต้องการส่งไปในฟังก์ชั่นจะมีหรือไม่มีก็ได้)` เข่น  

    `addValue(3,5)  `

### ตัวอย่าง ฟังก์ชั่นการส่ง message และ พิมพ์ข้อความ  

    def sendMessage(word):   
      r = requests.post(url, headers=headers, data = {'message':word})  
      print(word)  

เวลาเรียกใช้ function  

    sendMessage("Hello world")  

### ตัวอย่าง ฟังก์ชั่นการบวกตัวเลข 

    def add_numbers(i1, i2):  
      return i1 + i2  

การเรียกใช้ function  

    print(add_numbers(5,7))  

ผลลัพธ์  

    12  


***
  * [ย้อนกลับหน้า Python ฉบับผู้เริ่มต้น](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Python-%E0%B8%89%E0%B8%9A%E0%B8%B1%E0%B8%9A%E0%B8%9C%E0%B8%B9%E0%B9%89%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99#%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%82%E0%B8%B5%E0%B8%A2%E0%B8%99-python)
