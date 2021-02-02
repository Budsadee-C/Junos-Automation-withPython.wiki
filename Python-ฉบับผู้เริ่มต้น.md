### Python 
> * คือภาษาคอมพิวเตอร์ระดับสูงที่ถูกออกแบบมาให้เป็นภาษา Script ที่อ่านง่าย และตัดความซับซ้อนของโครงสร้างและไวยกรณ์ทางภาษา อาทิเช่น การประกาศตัวแปร ไม่จำเป็นต้องประกาศชนิดของตัวแปร เป็นต้น และในการแปลชุดคำสั่งของ Python จะเป็นแบบ Interpreter หรือแปลทีละประโยคคำสั่ง 
> * [ดาวน์โหลด Python](https://www.python.org/downloads/) 
> * ติดตั้งบน OS [Mac](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-macos) / [Window 10](https://phoenixnap.com/kb/how-to-install-python-3-windows) / [Ubuntu](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu)  

Note : เพื่อให้ง่ายในการติดตั้ง library ต่างๆ เราจะใช้ pip ดังนั้นต้อง [ติดตั้ง pip](https://stackpython.medium.com/%E0%B9%83%E0%B8%8A%E0%B9%89-pip-%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87-packages-%E0%B9%83%E0%B8%99-python-8a466590a682)

***
### การติดตั้ง Library / Package สำหรับการทำ automation ภายใน git นี้    
* PyYaml เป็น library ที่เมื่อติดตั้งและทำการ import ไปใช้งานทำให้สามารถใช้ข้อมูลในรูปแบบ yaml ใน python ได้ ติดตั้งโดยใช้คำสั่ง  

    `pip install PyYAML ` 

* Jinja2 ที่เมื่อติดตั้งและทำการ import Template ไปใช้งานทำให้สามารถใช้งาน Template ได้ อาทิ {{ ตัวแปร }} เป็นการประกาศตัวแปรขึ้นมา ติดตั้ง library ตัวนี้โดยใช้คำสั่ง

    `pip install Jinja2`  

* PyEZ  เป็น library ที่ให้เราสามารถใช้คำสั่ง `Junos Command` ในการทำงานในรูปแบบ Automation ได้ง่ายๆ โดยใช้งานผ่าน Python ได้

    `pip install junos-eznc` 


***

### ไวยกรณ์ภาษา Python  
> ตัวแปร : ภาษา Python นั้นในการกำหนดตัวแปรเราสามารถประกาศตัวแปรได้เลย โดยที่ไม่ต้องประกาศชนิดของตัวแปร แต่ชนิดของตัวแปรใน python ยังคงมีอยู่  
โดยแบ่งประเภทของตัวแปรได้ดังนี้  

1). Number แบ่งแยกย่อยได้ 4 ประเภท คือ  

* int : Integer เป็นค่าตัวเลขจำนวนเต็ม บวก ลบ และศูนย์  

    x = 10  
    b = -5

* float : Float เป็นค่าตัวเลขที่มีทศนิยมเป็นได้ทั้งค่าบวกและค่าลบ    

    A = 3.41453  
  
* long : Long เป็นค่าตัวเลขจำนวนเต็มที่เป็นค่าที่ใหญ่มากจะมีตัว L มาต่อท้ายค่าตัวเลขเสมอ  

    Y = 51924361L

2). String เป็นชนิดตัวแปรที่เก็บชุดของตัวอักษร ซึ่งเป็นได้ทั้งตัวเลขก็ได้ และในภาษา Python นั้นตัวแปรประเภท String จะถูกเข้ารหัสในรูปแบบ UTF-8  

    name = "Johnathan"  

3). List เป็นชนิดตัวแปรที่มีลักษณะคล้ายกับอเรย์ แต่ภายในลิสต์นั้นสามารถเก็บค่าข้อมูลต่างชนิดกันได้ เรียงเป็นลำดับ อีกทั้งค่าข้อมูลภายในสามารถเปลี่ยนแปลงค่าได้  การเข้าถึงข้อมูลยังคงเหมือนกับอเรย์ที่เรียกผ่าน index    

    ListA = ['Python', 324, 4.5,'Hello']  
    print(ListA[1])  
    print(ListA)  

ผลลัพธ์  

    324  
    ['Python', 324, 4.5,'Hello']  

  Method ที่สำคัณของ List คือ  

  * len  
  * append  
  * del  
  * remove  

4). Tuple เป็นชนิดการเก็บข้อมูลแบบเรียงกันเป็นลำดับ ไม่สามารถเปลี่ยนแปลงค่าข้อมูลใน tuple ได้ แต่สามารถเพิ่มข้อมูลเข้าไปได้เรื่อยๆ 

    Tp = (1,2,3,5,[1,2,3])  
    Tp[4].append(6)  
    print(Tp)  

ผลลัพธ์  

    1,2,3,5,[1,2,3,6]  


สามารถศึกษา List และ Tuple [ศึกษาเพิ่มเติม](https://www.babelcoder.com/blog/articles/python-collections)

* Note : เรื่องสำคัณในการเขียน python นอกเหนือจากพวกไวยกรณ์และโครงสร้างทางภาษาแล้ว Indentation หรือ การ tab ก็เป็นสิ่งที่ขาดไม่ได้  
Indentation เป็นบล็อกที่แสดงให้เห็นว่าในบล็อกนั้นมีคำสั่งย่อยๆ อะไรบ้างที่ทำงานภายใต้บล็อกนั้น เทียบได้กับ { } ในภาษาอื่น  
โดยปกติแล้วตัว indentation จะใช้การเคาะ space bar 4 ครั้ง หรือใน IDE ที่มีการใช้ Indentation ของ python ที่ถูกต้องก็มีโปรแกรม sublime, Visual Studio Code เป็นต้น 