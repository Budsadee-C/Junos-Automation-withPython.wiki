### Function  
  * คือ block ของคำสั่งที่จะทำงานก็ต่อเมื่อมีการ เรียกใช้ฟังก์ชั่นนั้นๆ 
  * Syntax >> `def ตามด้วยชื่อฟังก์ชั่น(จะมีพารามิเตอร์หรือไม่มีก็ได้) :`  
  * ส่วนเวลาเรียกใช้ฟังก์ชั่นนั้น จะเรียกโดยใช้ `ชื่อฟังก์ชั่นที่ต้องการเรียก(ค่าที่ต้องการส่งไปในฟังก์ชั่นจะมีหรือไม่มีก็ได้)`  

ตัวอย่าง ฟังก์ชั่นการส่ง message และ พิมพ์ข้อความ  

    def sendMessage(word):   
      r = requests.post(url, headers=headers, data = {'message':word})  
      print(word)  

เวลาเรียกใช้ function  

    sendMessage("Hello world")  

ตัวอย่าง ฟังก์ชั่นการบวกตัวเลข 

    def add_numbers(i1, i2):  
      return i1 + i2  

การเรียกใช้ function  

    print(add_numbers(5,7))  

ผลลัพธ์  

    12