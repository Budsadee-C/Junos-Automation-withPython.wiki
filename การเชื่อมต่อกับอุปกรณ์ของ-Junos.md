### การเชื่อมต่อกับอุปกรณ์ของ Junos  

  * ก่อนการใช้งาน JunosPyEZ ต้องมีการ `import` class ต่างๆ ที่ต้องใช้ก่อน และ class ที่จะขาดไม่ได้ก็คือ `Device class` ที่จะเป็นตัวสร้าง instant ขึ้นมา
  * เราสามารถจัดการกับตัวอุปกรณ์ junos โดยผ่าน Instant ที่ถูกสร้างขึ้นมาจากคลาส  `jnpr.junos.device.Device` โดยเราเรียก instant นี้ว่า `Device`
  * Device นี้จะสามารถเชื่อมต่ออุปกรณ์โดยการใช้ serial console, telnet, สร้างการเชื่อมต่อ NETCONF ผ่าน SSH 
  * โดยปกติแล้ว JunosPyEz ใช้ SSH ในการเชื่อมต่อกับอุปกรณ์ แต่เราสามารถระบุประเภทในการเชื่อมต่อได้โดยผ่านทาง `mode` ซึ่งเป็นพารามิเตอร์ตัวหนึ่งของ `Device`  

### การ import คลาส Device  

    from jnpr.junos import Device 


***
 
### ขั้นตอนในการเขียนการเชื่อมต่อ  
  1. ทำการ import คลาสต่างๆที่ต้องการใช้ อาทิ `Device`, `sys`, `ConnectError`, `getpass` เป็นต้น  

    import sys  
    from pprint import pprint
    from getpass import getpass  
    from jnpr.junos import Device  
    from jnpr.junos.exception import ConnectError  

  2. สร้าง Device instant ขึ้นมาและใส่พารามิเตอร์ที่ต้องการส่งค่าไป อาทิ hostname,username,password ของอุปกรณ์ เป็นต้น  
    ซึ่งพารามิเตอร์เหล่านี้เราสามารถรับค่ามาจากทางผู้ใช้เองหรือจะกำหนดลงไปเลยก็ได้  ถ้าเราจะให้ผู้ใช้ใส่เข้ามาเราจะใช้ฟังก์ชั่น `input`แต่ถ้าต้องการตั้งค่าที่รับเข้ามาเป็น password ให้ใช้ `getpass`  

    hostname = input("Device hostname: ")  
    junos_username = input("Junos OS username: ")  
    junos_password = getpass("Junos OS password: ")  
    dev = Device(host=hostname, user=junos_username, passwd=junos_password)  

  3. เชื่อมต่อมกับอุปกรณ์ผ่านการเรียกเมทธอด `open()` ในขั้นตอนนี้เราสามารถใช้ `try...except` มาดักจับ error ที่เกิดขึ้น เมื่อ Device ไม่สามารถเชื่อมต่อกับอุปกรณ์ junosOS ได้  

    try:
      dev.open()  
    except ConnectError as err:  
      print ("Cannot connect to device: {0}".format(err))  
      sys.exit(1)  
    except Exception as err:  
      print (err)  
      sys.exit(1)  

  4. เมื่อทำการเชื่อมต่อกับอุปกรณ์ได้แล้วที่นี้ เราสามารถเรียกดู facts ของอุปกรณ์ได้เลย โดยผ่าน `facts` ที่เป็นหนึ่งใน attribute ของ `Device` ได้  

    pprint(dev.facts['hostname']) # จะแสดงชื่อของอุปกรณ์ออกมา 'router1'  
    pprint(dev.facts) # จะแสดงรายละเอียดที่ถูกเก็บภายใน facts ของอุปกรณ์ออกมา  
    pprint(dev.facts_refresh()) # จะทำการรีเฟรซก่อนแล้วค่อนแสดง facts ที่ถูก refresh แล้วออกมา  

  5. ปิดการเชื่อมต่อกับอุปกรณ์ JunosOS  

    dev.close()  

  6. เซฟไฟล์เป็นนามสกุล .py แล้วทำการ execute จากเครื่อง server หรือ client ของเรา เช่น 

    user1@server:~$ python junos-pyez-device-facts.py  

  7. ผลลัพธ์  

    'router1'  
    {'2RE': True,  
     'HOME': '/var/home/user1',  
     'RE0': {'last_reboot_reason': '0x200:normal shutdown',  
     'mastership_state': 'master',  
     'model': 'RE-MX-104',  
     'status': 'OK',  
     'up_time': '25 days, 8 hours, 22 minutes, 40 seconds'},  
    'RE1': {'last_reboot_reason': '0x200:normal shutdown',  
            'mastership_state': 'backup',  
            'model': 'RE-MX-104',  
            'status': 'OK',  
            'up_time': '25 days, 8 hours, 23 minutes, 55 seconds'},  
    ...  


***  


ตัวอย่างการเชื่อมต่อโดยผ่าน SSH  

    import sys  
    from getpass import getpass  
    from jnpr.junos import Device  
    from jnpr.junos.exception import ConnectError  

    hostname = input("Device hostname: ")  
    junos_username = input("Junos OS username: ")  
    junos_password = getpass("Junos OS or SSH key password: ")  
    dev = Device(host=hostname, user=junos_username, passwd=junos_password)  
    try:  
      dev.open()  
    except ConnectError as err:  
      print ("Cannot connect to device: {0}".format(err))  
      sys.exit(1)  
    except Exception as err:  
      print (err)  
      sys.exit(1)  
    print (dev.facts)  
    dev.close()

ตัวอย่างการเชื่อมต่อโดยผ่าน Telnet จะมีลักษณะการเขียนคล้ายกับ SSH เพียงแค่เราระบุ `mode="telnet"` และ `port="23"` ลงไปใน `Device`

    import sys  
    from getpass import getpass  
    from jnpr.junos import Device  
    
    hostname = input("Device hostname: ")  
    junos_username = input("Junos OS username: ")  
    junos_password = getpass("Junos OS password: ")  
    dev = Device(host=hostname, user=junos_username, passwd=junos_password, mode='telnet', port='23')  
    try:  
      dev.open()  
    except Exception as err:  
      print (err)  
      sys.exit(1)  
    print (dev.facts)  
    dev.close()  


***  

  * [ศึกษาการเชื่อมต่ออุปกรณ์โดยผ่าน `mode` อื่นๆ](https://www.juniper.net/documentation/en_US/junos-pyez/topics/topic-map/junos-pyez-authentication.html)  
  * [ย้อนกลับไปหน้า JunosPyEz](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/JunosPyEz)