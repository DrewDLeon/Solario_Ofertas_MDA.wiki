# Functions.py
### **Get Query**
![image](https://github.com/user-attachments/assets/bebdeed4-1c21-4a2a-a386-f55a86492424)
Get Query al pasar la fecha que se va a ofertar en formato date y en formato string:
Devuelve un Query de SQL con el rango de fechas que se tomaran de Consumos de Energia.

### **Get Date Info**
![image](https://github.com/user-attachments/assets/c1c7daa6-d552-465d-ae32-849644eb05a7)
Get Date Info al obtener una variable en tipo fecha, devuelve la información del dia, mes y año.


### Send_Mail
![image](https://github.com/user-attachments/assets/a62b9918-aea5-4e1b-bcf6-25bbf68a41e8)
Importante sobre esta funcion, se le dan un file_path, que es el path al Excel que cuenta con toda la info de oferta generada de ese dia.
Asi mismo, se pasa la fecha que usara en el asunto del correo y un mensaje en HTML, que se usara para darle estilos al correo.

Al editar esta funcion, podemos agregar nuevos destinatarios o modificar el asunto
![image](https://github.com/user-attachments/assets/6c0b74f4-5fa7-4451-a752-c41335552e8c)