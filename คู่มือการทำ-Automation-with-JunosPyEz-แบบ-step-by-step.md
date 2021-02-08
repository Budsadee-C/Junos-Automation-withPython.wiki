### มาเริ่มต้นการทำทีละ step กันเถอะ 

  * เมื่อได้รับการแจ้งเตือนว่ามี interface เกิด disable ขึ้น เรามาทำให้มัน enable ด้วย junosPyEz กันเถอะ  

  1. ติดตั้ง Python ลงในเครื่อง client หรือ Server และเซต environment ที่เกี่ยวข้องให้เรียบร้อย 
 
       [Window10](https://phoenixnap.com/kb/how-to-install-python-3-windows), 
       [MacOs](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-macos), 
       [Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-programming-environment-on-an-ubuntu-20-04-server)

  2. ทำการติดตั้ง `pip` เพือเป็นตัวจัดการกับ library ทั้งหลายของ Python  

  3. ติดตั้ง library ทั้งหมดที่ต้องใช้ ไม่ว่าจะเป็น `junos-eznc`, `pyyaml`, `jinja2`  

     โดยใช้คำสั่ง `pip install + ชื่อของ library` ที่ต้องการลง  

  4. ต่ออุปกรณ์ Junos กับเครื่อง client ผ่านทางสาย serial console หรือใช้อุปกรณ์ junos ในรูปแบบ Virtual Device ผ่านทาง [GNS3](https://gns3.com/)  

     ในที่นี้จะใช้ image virtual device ของทาง Juniper รุ่น vMX19.1R1.6 และลง GNS3 บน Server  
  
   <img src="https://github.com/Budsadee-C/Junos-Automation-withPython/blob/master/images/example.png?raw=true" height="400">  

  5. ทำการ set NETCONF ในตัวอุปกรณ์ Junos รวมถึง virtual device ด้วยคำสั่ง `set netconf ssh` จากนั้นก็ `commit` 

  6. ทำการ set IP address ให้กับ interface ที่ต่อกับสาย console หรือ interface ที่ต่อกับ clound ใน GNS3 โดยต้องอยู่ในวง lan เดียวกับ client/server  
 
  7. เขียนไฟล์ Python ลงใน client หรือ Sever โดยในไฟล์ให้มีการรับค่า ip address, username, password จากทางหน้าจอ  

>>>> ใส่โค้ด python  

  8. ทำการเซฟและรันไฟล์ python ที่เครื่อง client หรือ server

     


     