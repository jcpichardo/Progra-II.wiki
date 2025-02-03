# Creando el proyecto
Abrimos Visual Studio y creamos una aplicación en consola.

![image](https://github.com/user-attachments/assets/c545709e-709d-44c5-8a19-9ae253050d91)

# Programando la aplicación

Borramos cualquier codigo creado y creamos nuestra clase con su namespace.

````
namespace PracticaIntegradora
{
    class Program
    {
    }
}
````
Comenzamos con la declaración de constantes y vamos insertando comentarios en el codigo.

````
 // 1. COMENTARIOS
 // 2. CONSTANTES
 private const int MAX_ESTUDIANTES = 5;
 private const int MAX_MATERIAS = 4;
 private const double APROBADO = 7.0;
````

Necesitamos donde guardar a los estuduiantes, para ello nos funciona una colección de registros llamada estructura..

````
// 10. ESTRUCTURA (Registro para datos estudiantiles)
struct Estudiante
{
    public string Nombre;
    public double[] Calificaciones;
}
````
