### Function  
  * คือ block ของคำสั่งที่จะทำงานก็ต่อเมื่อมีการ เรียกใช้ฟังก์ชั่นนั้นๆ 
  * Syntax >> `def ตามด้วยชื่อฟังก์ชั่น(จะมีพารามิเตอร์หรือไม่มีก็ได้) :`  
  * ส่วนเวลาเรียกใช้ฟังก์ชั่นนั้น จะเรียกโดยใช้ `ชื่อฟังก์ชั่นที่ต้องการเรียก(ค่าที่ต้องการส่งไปในฟังก์ชั่นจะมีหรือไม่มีก็ได้)`  

ตัวอย่าง  

    def sendMessage(word):   
      r = requests.post(url, headers=headers, data = {'message':word})  
      print(word)  

เวลาเรียกใช้ function  

    sendMessage("Hello world")