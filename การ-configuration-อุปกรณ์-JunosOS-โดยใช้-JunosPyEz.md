### การ configuration อุปกรณ์ JunosOS โดยใช้ JUnosPyEz  

  *  เราจะดำเนินการโดยใช้ `jnpr.junos.utils.config.Config` เป็นตัวเขียนการ Configuration แบบไม่มีโครงสร้าง ซึ่งข้อมูลการ config นี้จะอยู่ในรูปแบบของ text,Junos XML หรือ JSON
  *  ในการสร้าง Configuration แบบไม่มีโครงสร้าง จะต้องทำการเลือก format ในการ config นี้ได้เพียง 1 format เท่านั้นและต้องเขียนให้ถูกหลักไวยกรณ์ของ format นั้นด้วย  
  *  สามารถใช้ร่วมกับ Template ของ jinja2 ได้
  *  ในการใช้งานนอกจากจะต้อง import เข้ามาแล้ว ยังต้องมีการสร้าง Instant ของคลาส Config ขึ้นมา โดยตัว Instant นี้จะต้องใช้ Device instant ด้วย  

### ขั้นตอนในการทำ Configuration  

  1. import คลาสที่ต้องใช้งาน  

    from jnpr.junos import Device  
    from jnpr.junos.utils.config import Config  

  2. ทำการ connect อุปกรณ์และสร้าง Config Instant  

    dev = Device(host='dc1a.example.com').open()  
    cu = Config(dev)  

  3. เมทธอดของคลาส Config  
     *  [lock()](https://junos-pyez.readthedocs.io/en/latest/jnpr.junos.utils.html#jnpr.junos.utils.config.Config.lock)
     * ในการทำการแก้ไขหรือเปลี่ยนแปลงการ configuration นั้น มีเมธทอตที่เกี่ยวข้องดังนี้  
           * [load()](https://junos-pyez.readthedocs.io/en/latest/jnpr.junos.utils.html#jnpr.junos.utils.config.Config.load)  
           * [rollback()](https://junos-pyez.readthedocs.io/en/latest/jnpr.junos.utils.html#jnpr.junos.utils.config.Config.rollback)  
           * [rescue()](https://junos-pyez.readthedocs.io/en/latest/jnpr.junos.utils.html#jnpr.junos.utils.config.Config.rescue)   
     * [commit()](https://junos-pyez.readthedocs.io/en/latest/jnpr.junos.utils.html#jnpr.junos.utils.config.Config.commit)  
     * [unlock()](https://junos-pyez.readthedocs.io/en/latest/jnpr.junos.utils.html#jnpr.junos.utils.config.Config.unlock)  

  4. ตัวอย่างการเขียนการ Config  

    from jnpr.junos import Device  
    from jnpr.junos.utils.config import Config  
    dev = Device(host='dc1a.example.com').open()  
    with Config(dev, mode='private') as cu:  
      cu.load('set system services netconf traceoptions file test.log', format='set')  
      cu.pdiff()  
      cu.commit()  
    dev.close()  

***

   * [ศึกษาการ configuration เพิ่มเติม](https://www.juniper.net/documentation/en_US/junos-pyez/topics/task/program/junos-pyez-program-configuration-retrieving.html)
   * [ย้อนกลับไปหน้า JunosPyEz](https://github.com/Budsadee-C/Junos-Automation-withPython/wiki/JunosPyEz)