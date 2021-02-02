  * JSON คือ ข้อมูลประเภทหนึ่งที่ใช้ในรูปแบบ text จะเก็บข้อมูลโดย key และ value หลักการเขียนข้อมูลชนิด JSON มีรูปแบบ คือ  ` {"key": "value"}`  

    เช่น `'{"name": "Kate", "pet": {"dog": "Corgi", "cat": "Persian"}}' ` 


โดยประเภทข้อมูลที่ `json` เก็บได้มีดังนี้  
> * String  
> * Number  
> * Object(Json object)  
> * Array  
> * Boolean

    x =  '{ "name":"John", "age":30, "city":"New York"}'  

ตัวอย่างการนำไปใช้ โดยใช้การ parse ค่า x ซึ่งถูกกำหนดในรูปแบบ json

    import json  
    x =  '{ "name":"John", "age":30, "city":"New York"}'  
    y = json.loads(x)  
    print(y["age"])  

ผลลัพธ์  

    30  

ตัวอย่างการนำไปใช้ จาก python object ไปอยุ่ในรูปแบบ json โดยใช้ฟังก์ชั่น dump  

    import json  
    # a Python object (dict):  
    x = {  
      "name": "John",  
      "age": 30,  
      "city": "New York"  
    }  
    # convert into JSON:  
    y = json.dumps(x)  
    # the result is a JSON string:  
    print(y)  

ผลลัพธ์  

    {"name": "John", "age": 30, "city": "New York"}  

สามารถศึกษา json เพิ่มเติมได้ [ที่นี่](https://www.borntodev.com/2020/02/28/what-is-json/) และ [ที่นี่](https://www.w3schools.com/python/python_json.asp)
