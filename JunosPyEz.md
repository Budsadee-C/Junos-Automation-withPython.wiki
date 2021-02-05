### Overview  
  1. JunosPyEz คืออะไร
  2. การติดตั้ง JunosPyEz ทำอย่างไร  
  3. เริ่มต้นการใช้งาน JunosPyEz  

***

### JunosPyEz คืออะไร    
  * เป็น Microframework หรือ library ตัวหนึ่งของ Python  
  * ที่ถูกสร้างขึ้นมาเพือให้ Python สามารถใช้งานคำสั่ง junos ในการทำ automation กับอุปกรณ์ของ Juniper (อุปกรณ์ Junos) ได้  
  * JunosPyEz มีความสามารถในการเชื่อมต่อโดยตรงกับอุปกรณ์ทีติดตั้ง JunosOS โดยผ่านทาง serial console, telnet, NETCONF โดยผ่าน SSH  
    ดังนั้นต้องมีการ Configuration ศึกษาการ Setting ได้จาก [ที่นี่](https://www.juniper.net/documentation/en_US/junos-pyez/topics/task/installation/junos-pyez-client-configuring.html)

***

### การติดตั้ง JunosPyEz ทำอย่างไร  

  * จำเป็นต้องติดตั้ง Python ก่อน โดยเวอร์ชั่นของ Python ที่ขอแนะนำคือ Python 3.5 ขึ้นไป  
  * ติดตั้ง pip ซึ่งเป็น package ในการจัดการกับ package/library ทั้งหลายของ Python  
    อีกทั้งเวลาที่เราต้องการติดตั้ง library เพิ่มเติม เราก็ใช้คำสั่ง `pip ตามด้วยชื่อ library/package` ที่เราต้องการติดตั้ง
  * [เรียนรู้การ Installing JunosPyEz](https://www.juniper.net/documentation/en_US/junos-pyez/topics/task/installation/junos-pyez-server-installing.html)  

ตัวอย่างการติดตั้ง  

    pip install junos-eznc  

***  

### เริ่มต้นการใช้งาน JunosPyEz  

  * [การเชื่อมต่อกับอุปกรณ์ของ Junos](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%8A%E0%B8%B7%E0%B9%88%E0%B8%AD%E0%B8%A1%E0%B8%95%E0%B9%88%E0%B8%AD%E0%B8%81%E0%B8%B1%E0%B8%9A%E0%B8%AD%E0%B8%B8%E0%B8%9B%E0%B8%81%E0%B8%A3%E0%B8%93%E0%B9%8C%E0%B8%82%E0%B8%AD%E0%B8%87-Junos)
  * [วิธีการเข้าใช้ Shell โดยใช้ JunosPyEz](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/%E0%B8%A7%E0%B8%B4%E0%B8%98%E0%B8%B5%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%96%E0%B8%B6%E0%B8%87-Shell-%E0%B9%82%E0%B8%94%E0%B8%A2%E0%B9%83%E0%B8%8A%E0%B9%89-JunosPyEZ)  
  *  [การ config กับอุปกรณ์โดยใช้ JunosPyEz](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3-configuration-%E0%B8%AD%E0%B8%B8%E0%B8%9B%E0%B8%81%E0%B8%A3%E0%B8%93%E0%B9%8C-JunosOS-%E0%B9%82%E0%B8%94%E0%B8%A2%E0%B9%83%E0%B8%8A%E0%B9%89-JunosPyEz)


***

  * [ศึกษา JunosPyEz เพิ่มเติมได้](https://www.juniper.net/documentation/en_US/junos-pyez/topics/task/program/junos-pyez-rpcs-executing.html)  
  * [ย้อนกลับไปหน้า Overview](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Overview)