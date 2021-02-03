### การเข้าถึง Shell  

  * `jnpr.junos.utils.start_shell` เป็น `module` ใน JunosPyEZ ที่ไว้สำหรับกำหนด `Class` ที่ใช้การเข้าถึง Shell ซึ่งคลาสนี้เรียกว่า `StartShell`  
  * เมทธอด `StartShell` นี้ ทำให้ไฟล์ python ที่เราเขียนสามารถดำเนินการคำสั่งผ่านการเชื่อม และการส่งการดำเนินการตอบกลับไป  
  สามารถศึกษาเพิ่มเติมได้จาก [ที่นี่](https://www.juniper.net/documentation/en_US/junos-pyez/topics/task/program/junos-pyez-program-shell-accessing.html)

ตัวอย่างการเข้าถึง shell เพื่อเรียกคำสั่ง show version  

    from pprint import pprint  
    from jnpr.junos import Device  
    from jnpr.junos.utils.start_shell import StartShell  
    hostname= Device(host='192.168.3.2', user='root', password='juniper123')  
    ss = StartShell(hostname)  
    ss.open()  
    hostname.open()  
    pprint(ss.run('cli -c "show version | no-more"'))   
    pprint(ss.run('cli -c "show configuration | no-more"'))  
    #pprint(ss.run('cprod -A fpc0 -c "show route summary"')) 
    hostname.close()  
    ss.close()  

 
