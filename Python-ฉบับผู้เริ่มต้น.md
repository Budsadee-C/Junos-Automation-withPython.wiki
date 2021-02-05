### Python 
  * คือภาษาคอมพิวเตอร์ระดับสูงที่ถูกออกแบบมาให้เป็นภาษา Script ที่อ่านง่าย และตัดความซับซ้อนของโครงสร้างและไวยกรณ์ทางภาษา อาทิเช่น การประกาศตัวแปร ไม่จำเป็นต้องประกาศชนิดของตัวแปร เป็นต้น และในการแปลชุดคำสั่งของ Python จะเป็นแบบ Interpreter หรือแปลทีละประโยคคำสั่ง  

### ดาวน์โหลดและการติดตั้ง Python
  * [ดาวน์โหลด Python](https://www.python.org/downloads/) 
  * ติดตั้งบน OS [Mac](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-macos) / [Window 10](https://phoenixnap.com/kb/how-to-install-python-3-windows) / [Ubuntu](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu)  

Note : เพื่อให้ง่ายในการติดตั้ง library ต่างๆ เราจะใช้ pip ดังนั้นต้อง [ติดตั้ง pip](https://stackpython.medium.com/%E0%B9%83%E0%B8%8A%E0%B9%89-pip-%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87-packages-%E0%B9%83%E0%B8%99-python-8a466590a682)

***
### การติดตั้ง library หรือ Package สำหรับการทำ automation จะใช้ library ดังต่อไปนี้    
* PyYaml เป็น library ที่เมื่อติดตั้งและทำการ import ไปใช้งานทำให้สามารถใช้ข้อมูลในรูปแบบ yaml ใน python ได้ ติดตั้งโดยใช้คำสั่ง  

    `pip install PyYAML ` 

* Jinja2 ที่เมื่อติดตั้งและทำการ import Template ไปใช้งานทำให้สามารถใช้งาน Template ได้ อาทิ {{ ตัวแปร }} เป็นการประกาศตัวแปรขึ้นมา ติดตั้ง library ตัวนี้โดยใช้คำสั่ง

    `pip install Jinja2`  

* PyEZ  เป็น library ที่ให้เราสามารถใช้คำสั่ง `Junos Command` ในการทำงานในรูปแบบ Automation ได้ง่ายๆ โดยใช้งานผ่าน Python ได้

    `pip install junos-eznc` 


***

### เริ่มต้นการเขียน Python  
  * [ตัวแปรในภาษา Python](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/%E0%B8%9B%E0%B8%A3%E0%B8%B0%E0%B9%80%E0%B8%A0%E0%B8%97%E0%B8%82%E0%B8%AD%E0%B8%87%E0%B8%95%E0%B8%B1%E0%B8%A7%E0%B9%81%E0%B8%9B%E0%B8%A3)  
  * [Operator ที่ควรรู้](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Operators-%E0%B8%97%E0%B8%B5%E0%B9%88%E0%B8%84%E0%B8%A7%E0%B8%A3%E0%B8%A3%E0%B8%B9%E0%B9%89)  
  * [การรับค่าจาก Keyboard (Input Function)](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%A3%E0%B8%B1%E0%B8%9A%E0%B8%84%E0%B9%88%E0%B8%B2%E0%B8%88%E0%B8%B2%E0%B8%81-Keyboard-(Input-Function))  
  * [Python และ JSON](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Python-%E0%B8%81%E0%B8%B1%E0%B8%9A-JSON)  
  * [If..Elif..Else](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/If...Elif..Else)  
  * [Loop](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Loop)  
  * [Break](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/break)  
  * [Function](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Function) 

***

### Note 
  * เรื่องสำคัณในการเขียน python นอกเหนือจากพวกไวยกรณ์และโครงสร้างทางภาษาแล้ว Indentation หรือ การ tab ก็เป็นสิ่งที่ขาดไม่ได้  
  * Indentation เป็นบล็อกที่แสดงให้เห็นว่าในบล็อกนั้นมีคำสั่งย่อยๆ อะไรบ้างที่ทำงานภายใต้บล็อกนั้น เทียบได้กับ { } ในภาษาอื่น  
  * โดยปกติแล้วตัว indentation จะใช้การเคาะ space bar 4 ครั้ง หรือใน IDE ที่มีการใช้ Indentation ของ python ที่ถูกต้องก็มีโปรแกรม sublime, Visual Studio Code เป็นต้น  

***

  * [ย้อนกลับไปหน้า Overview](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Overview)