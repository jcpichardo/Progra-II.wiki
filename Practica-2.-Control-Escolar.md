# 🚧 Sección en construcción 🚧  
Esta sección está siendo revisada y no está disponible temporalmente.

<!-- 

# Creando el proyecto. 

![image](https://github.com/user-attachments/assets/967690d5-66c8-4cf2-9809-ee3e09daa4d5)

# Estructurando el proyecto 

Creamos las capas MVC

![image](https://github.com/user-attachments/assets/f36a4158-d3e2-415d-a805-e55681d3457d)


Creamos dos capas mas, una para la logica de negocio y otra para el acceso a datos

![image](https://github.com/user-attachments/assets/8e206d9b-5173-4746-9618-fb25f91868df)

Creamos una capa mas llamada Utilidades para metodos auxiliares como validaciones o conversiones 

![image](https://github.com/user-attachments/assets/77b6db38-f24a-4f5e-becd-51e48f5fff4d)

# Login 

Agregamos una nueva forma a la vista.

![image](https://github.com/user-attachments/assets/584fb18f-60be-47ec-ab8f-a7661c852575)


Corremos y observamnos el error 

![image](https://github.com/user-attachments/assets/f48cb26d-2ad1-4e45-8f14-561a7bc7d654)

Para corregir el error:

1. Agregar en la raíz del proyecto una clase Program.cs

Dentro de la clase debemos colocar el main

```cs
static class Program
 {
     /// <summary>
     /// STA (Single-Threaded Apartment) es un modelo de subprocesos (threads) 
     /// usado en COM (Component Object Model)
     /// Clipboard.SetText() (portapapeles)
     ///OpenFileDialog / SaveFileDialog
     /// </summary>
     [STAThread]
     static void Main()
     {
         //Activa los estilos visuales modernos de Windows
         // Sin esta línea, los controles como botones,
         // cuadros de texto y pestañas se verán con el estilo antiguo de Windows 95/98.
         Application.EnableVisualStyles();
         //Se usa para evitar que los controles usen el motor de renderizado de texto
         //antiguo de .NET 1.0, que era menos eficiente.
         Application.SetCompatibleTextRenderingDefault(false);

         //Inicia la aplicación con la ventana de inicio
         Application.Run(new View.Login());
     }
 }

```

 -->




 





