### JunosPyEz  
  * เป็น Microframework หรือ library ตัวหนึ่งของ Python  
  * ที่ถูกสร้างขึ้นมาเพือให้ Python สามารถใช้งานคำสั่ง junos (่junos-command) ในการทำ automation กับอุปกรณ์ของ Juniper (อุปกรณ์ Junos) ได้  
  * JunosPyEz มีความสามารถในการเชื่อมต่อโดยตรงกับอุปกรณ์ทีติดตั้ง JunosOS โดยผ่านทาง serial console, telnet, NETCONF โดยผ่าน SSH  
    ดังนั้นต้องมีการ Configuration สามารถศึกษาการ Setting ได้จาก [ที่นี่](https://www.juniper.net/documentation/en_US/junos-pyez/topics/task/installation/junos-pyez-client-configuring.html)


***

### ในการติดตั้ง JunosPyEz   

  * จำเป็นต้องติดตั้ง Python ก่อน โดยเวอร์ชั่นของ Python ที่ขอแนะนำคือ Python 3.5 ขึ้นไป  
  * ติดตั้ง pip ซึ่งเป็น package ในการจัดการกับ module/library ทั้งหลายของ Python  
    อีกทั้งเวลสที่เราต้องการติดตั้ง library เพิ่มเติม เราก็ใช้คำสั่ง `pip ตามด้วยชื่อ library/module` ที่เราต้องการติดตั้ง
  * สามารถศึกษาได้จาก [Installing JunosPyEz](https://www.juniper.net/documentation/en_US/junos-pyez/topics/task/installation/junos-pyez-server-installing.html)  

ตัวอย่างการติดตั้ง  

    pip install junos-eznc  


***  

### เริ่มต้นการใช้งาน JunosPyEz  

>  * การเชื่อมต่อกับอุปกรณ์ของ Junos
>  * การเข้าใช้ Shell ของอุปกรณ์