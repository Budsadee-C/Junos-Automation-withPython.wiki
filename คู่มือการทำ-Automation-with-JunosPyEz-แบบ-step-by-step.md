### มาเริ่มต้นการทำทีละ step กันเถอะ
  1. ติดตั้ง Python ลงในเครื่อง client หรือ Server และเซต environment ที่เกี่ยวข้องให้เรียบร้อย 
 
       [Window10](https://phoenixnap.com/kb/how-to-install-python-3-windows), 
       [MacOs](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-macos), 
       [Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-programming-environment-on-an-ubuntu-20-04-server)

  2. ทำการติดตั้ง `pip` เพือเป็นตัวจัดการกับ library ทั้งหลายของ Python  

  3. ติดตั้ง library ทั้งหมดที่ต้องใช้ ไม่ว่าจะเป็น `junos-eznc`, `pyyaml`, `jinja2`  

     โดยใช้คำสั่ง `pip install + ชื่อของ library` ที่ต้องการลง  

  4. ต่ออุปกรณ์ Junos กับเครื่อง client ผ่านทางสาย serial console หรือใช้อุปกรณ์ junos ในรูปแบบ Virtual Device ผ่านทาง [GNS3](https://gns3.com/)  

     