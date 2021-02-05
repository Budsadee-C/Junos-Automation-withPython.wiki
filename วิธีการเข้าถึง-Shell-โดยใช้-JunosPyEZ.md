### การเข้าถึง Shell  

  * `jnpr.junos.utils.start_shell` เป็น `module` ใน JunosPyEZ ที่ไว้สำหรับกำหนด `Class` ที่ใช้การเข้าถึง Shell ซึ่งคลาสนี้เรียกว่า `StartShell`  
  * คลาส StarShell จะสร้าง instant ขึ้นมาเหมือนกับคลาส Device เพื่อเรียกใช้ open(), close() และ run()  
  * Instant ของคลาส `StartShell` นี้ ทำให้ไฟล์ python ที่เราเขียนสามารถดำเนินการคำสั่งผ่านการเชื่อม และการส่งการดำเนินการตอบกลับไป   


สามารถศึกษาเพิ่มเติมได้จาก [ที่นี่](https://www.juniper.net/documentation/en_US/junos-pyez/topics/task/program/junos-pyez-program-shell-accessing.html)

***

### ตัวอย่างการเข้าถึง shell เพื่อเรียกคำสั่ง show version และ show configuration 

    from pprint import pprint  
    from jnpr.junos import Device  
    from jnpr.junos.utils.start_shell import StartShell  
    hostname= Device(host='xxx.xxx.xxx.xxx', user='xxx', password='xxxxx')  
    ss = StartShell(hostname)  
    ss.open()  
    hostname.open()  
    pprint(ss.run('cli -c "show version | no-more"'))   
    pprint(ss.run('cli -c "show configuration | no-more"'))  
    #pprint(ss.run('cprod -A fpc0 -c "show route summary"')) 
    hostname.close()  
    ss.close()  

### ตัวอย่างการเรียกใช้ Shell ในการเรียกใช้ `request support information` และเซฟผลลัพธ์ลงในไฟล์ `information.txt`

    from jnpr.junos import Device  
    from jnpr.junos.utils.start_shell import StartShell  
    dev = Device(host='router1.example.net')  
    ss = StartShell(dev)  
    ss.open()  
    ss.run('cli -c "request support information | save /var/tmp/information.txt"')  
    ss.close()  

### ตัวอย่างการเรียกใช้ Shell ในการติดตาม traffic ของ interface fxp0 เป็นเวลา 15 วินาที  

    from jnpr.junos import Device
    from jnpr.junos.utils.start_shell import StartShell  
    dev = Device(host='router1.example.net')  
    with StartShell(dev) as ss:  
      ss.run('cli -c "monitor traffic interface fxp0"', this=None, timeout=15)  

ในการแสดงผลลัพธ์ของการ monitor ครั้งนี้จะแสดงข้อมูล traffic ของ interface fxp0 แบบ real-time จนกว่าผู้ใช้จะกด Ctrl+c หรือ ครบเวลา 15 วินาที ถ้าไม่กำหนดเวลา ค่า default จะเป็น 30 วินาที  


***
  * [ย้อนกลับไปหน้า JunosPyEz](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/JunosPyEz)