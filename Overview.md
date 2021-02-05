### Overview
  1. Network Automation คืออะไร และทำงานอย่างไร
  2. เทคโนโลยีสำหรับการทำ Automation 
  3. [การเขียน Python ขั้นพื้นฐาน](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/Python-%E0%B8%89%E0%B8%9A%E0%B8%B1%E0%B8%9A%E0%B8%9C%E0%B8%B9%E0%B9%89%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99)  
  4. [JunosPyEz](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/JunosPyEz)  
  5. [แหล่งเรียนรู้เพิ่มเติม](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/%E0%B9%81%E0%B8%AB%E0%B8%A5%E0%B9%88%E0%B8%87%E0%B9%80%E0%B8%A3%E0%B8%B5%E0%B8%A2%E0%B8%99%E0%B8%A3%E0%B8%B9%E0%B9%89%E0%B9%80%E0%B8%9E%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B9%80%E0%B8%95%E0%B8%B4%E0%B8%A1)  
  6. [คู่มือการทำ Automation ด้วย JunosPyEz แบบ step by step](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/%E0%B8%84%E0%B8%B9%E0%B9%88%E0%B8%A1%E0%B8%B7%E0%B8%AD%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%97%E0%B8%B3-Automation-with-JunosPyEz-%E0%B9%81%E0%B8%9A%E0%B8%9A-step-by-step)



***  

##  Network Automation คืออะไร
> * กระบวนการในการทำงานด้านระบบเครือข่ายที่มีการทำงานในรูปแบบซ้ำๆ อาทิ การทำ `configuring`, `managing`, `testing`, `deploying`, `securing` และ การ `monitoring` ในอุปกรณ์เนตเวิร์ดและ Virtual device ที่อยู่ภายในเครือข่ายได้อย่างอัตโนมัติ โดยที่ผู้ดูแลระบบไม่ต้องทำ manual   
> * เมื่อเกิดเหตุขัดข้องกับอุปกรณ์เน็ตเวิร์ด อาทิ เกิด shutdown  หรือ disable ขึ้นเองในการทำงานของอุปกรณ์เครือข่าย, การทำงานภายในของตัวอุปกรณ์อย่าง memory เต็ม, fan เกิดความร้อนขึ้นสูง ก็สามารถแจ้งเตือนให้ผู้ดูแลระบบได้ทราบหรือแก้ไขได้ทันทีโดยผ่าน Network Management System (์NMS) ระบบดังกล่าว ได้แก่ Healthbot ของ Juniper เป็นต้น


***  
### Network Automation ทำงานอย่างไร 
> * เมื่อต้องการทำ automation หรือ เกิดเหตุขัดข้องกับระบบเครือข่าย ผู้ดูแลระบบหรือวิศวกรเครือข่ายสามารถควบคุมการทำงานของระบบ network ได้โดยระยะไกลผ่านระบบ NMS ที่มีหน้าต่าง GUI ได้ หรือ จะรันผ่าน Script ที่ถูกเขียนขึ้นมาให้ควบคุมการทำงานของอุปกรณ์ (พวก command-line ต่างๆ ) 

<img src="https://www.juniper.net/assets/img/products/product-overview/contrail-healthbot.png" height="400">

ภาพตัวอย่างด้านบนคือ Healthbot ซึ่งเป็นระบบ NMS ระบบหนึ่งที่ช่วยในการทำงานด้าน Automation  

***  
### เทคโนโลยีสำหรับการทำ Automation    
  * ในปัจจุบันมีเทคโนโลยีที่ช่วยในการทำ network automation อีกทั้งยังมี API มาทำหน้าที่สั่งคำสั่งการ configuration กับอุปกรณ์แทนที่ด้วยสั่งการแบบ command-line  
  * ซึ่งตัว API นี้จะทำงานร่วมกับการเขียน scripts ในภาษาคอมพิวเตอร์ อาทิ Python, Java หรือ Golan เป็นต้น  

<img src="https://github.com/Budsadee-C/Junos-Automation-withPython/blob/master/images/networkAutomationTech.png?raw=true" height="300">





