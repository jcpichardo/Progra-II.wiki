# SEPARACIÓN DEL PROYECTO

Actualmente tenemos un proyecto de Windows Forms, el cual no es compatible con un proyecto Web y debemos considerar que dentro de nuestros controller tenemos las funciones que debemos exponer públicamente en la web.

Comenzaremos con separar el proyecto de la siguiente manera:

**1. Aplicación Windows Forms**
**2. Biblioteca de clases (todo el backend, Controllers, Data, PostgresSQLDataAcces) **

Nuestra aplicación windows forms, ahora consumirá todo a través de esta biblioteca de clases 

