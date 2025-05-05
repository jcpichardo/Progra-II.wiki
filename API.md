# SEPARACIÓN DEL PROYECTO

Actualmente tenemos un proyecto de Windows Forms, el cual no es compatible con un proyecto Web y debemos considerar que dentro de nuestros controller tenemos las funciones que debemos exponer públicamente en la web.

Comenzaremos con separar el proyecto de la siguiente manera:

**1. Aplicación Windows Forms**
**2. Biblioteca de clases (todo el backend, Controllers, Data, PostgresSQLDataAcces) **

Nuestra aplicación windows forms, ahora consumirá todo a través de esta biblioteca de clases 

1. Agregamos un proyecto de biblioteca de clases

![image](https://github.com/user-attachments/assets/9591d2ab-d806-4d33-b8ed-fcafef47eb09)

2. Lo llamaremos ControlEscolarCore

![image](https://github.com/user-attachments/assets/3882cd1e-493f-4db7-a33a-dc70cb1b0b96)

3. Borramos la clase predeterminada que se creo.

![image](https://github.com/user-attachments/assets/e24c275d-37ed-49f6-a3cc-609d415bbc94)


4. Vamos a mover 

![image](https://github.com/user-attachments/assets/32612145-bc98-48fa-b365-03eefdda4a8f)

