### ตัวอย่างการทำ automation  
  * [่Juniper vLabs](https://jlabs.juniper.net/vlabs/) โดยเลือกหัวข้อ `Automation` และ `PyEZ for Junos-Automation and Programmability`  
  * [NRE Labs](https://labs.networkreliability.engineering)
  * จำลอง Virtual device ผ่านโปรแกรม GNS3 client ซึ่งใน git นี้จะใช้วิธีนี้  

### ลักษณะของการทำ automation ในตัวอย่างนี้คือ  

  * เมื่อ interfaces ของอุปกรณ์เกิดการ disable  
  * ให้ทำการ enable ตัว interfaces ขึ้นอย่างอัตโนมัติ หลังจากนั้นให้ส่งข้อความไปบอกผู้ใช้ว่า interfaces ได้รับการแก้ไขแล้ว

Note: ในการทำตัวอย่าง automation ในครั้งนี้ได้ใช้ Healthbot เป็น NMS 


***


### software ที่ต้องใช้  
  1. [GNS3](https://www.gns3.com/software/download)
  2. Image ของ Virtual device ที่เราต้องใช้ สามารถหาโหลดได้จาก [ที่นี่](https://support.juniper.net/support/downloads/) 
     * ในตัวอย่างได้ใช้ vMX19.1R1.6  
  3. [vmware](https://my.vmware.com/web/vmware/downloads/#all_products)  
  4. [Ubuntu 18.04](https://ubuntu.com/download/alternative-downloads)
  5. [Healthbot](https://www.juniper.net/documentation/en_US/healthbot/topics/concept/healthbot-overview.html)
  6. Python
      * Junos-eznc  
      * jinja2  


***

### ภาพประกอบ  

<img src="https://github.com/Budsadee-C/Junos-Automation-withPython/blob/master/images/145902818_424777738730387_7423399523481236347_n.jpg" height="500">