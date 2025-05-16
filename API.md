# Separación del proyecto 

Actualmente tenemos un proyecto de Windows Forms, el cual no es compatible con un proyecto Web y debemos considerar que dentro de nuestros controller tenemos las funciones que debemos exponer públicamente en la web.

Comenzaremos con separar el proyecto de la siguiente manera:

1. Aplicación Windows Forms
2. Biblioteca de clases (todo el backend, Controllers, Data, PostgresSQLDataAcces)


Nuestra aplicación windows forms, ahora consumirá todo a través de esta biblioteca de clases 

1. Agregamos un proyecto de biblioteca de clases

![image](https://github.com/user-attachments/assets/9591d2ab-d806-4d33-b8ed-fcafef47eb09)

2. Lo llamaremos ControlEscolarCore

![image](https://github.com/user-attachments/assets/3882cd1e-493f-4db7-a33a-dc70cb1b0b96)

3. Borramos la clase predeterminada que se creo.

![image](https://github.com/user-attachments/assets/e24c275d-37ed-49f6-a3cc-609d415bbc94)


4. Vamos a mover los siguientes capas a ControlEscolarCore

![image](https://github.com/user-attachments/assets/7d3f65a5-ebaa-455c-9f0d-5c94c4ccd13c)

Nuesto proyecto ahora debe quedar estructurado de la siguiente manera: 

![image](https://github.com/user-attachments/assets/b43474ef-a0b9-478d-8ba6-dbd538528911)

ControlEscolarCore es nuestra biblioteca de clases y aqui tenemos todo el backend, exportable a cualquier proyecto.


Recompilamos la solución y vemos que tenemos muchos errores ya que ahora tenemos que llamar todo el backend de la biblioteca de clases 

![image](https://github.com/user-attachments/assets/bb6fa7a2-f629-4286-8ac2-e32c3b2aeb07)

Muchos errores de la compilación son porque nuestro proyecto ControlEscolarCore no tiene instalados los paquetes Nuget.

![image](https://github.com/user-attachments/assets/802dbec7-0d9e-463b-9b36-f84d8b1f148b)

El siguiente paso sera cambiar el nombre del namespace a todas las clases de nuestra biblioteca de clases 
![image](https://github.com/user-attachments/assets/918897ac-f74c-4505-8ccc-4b1df4b59714)

Apuntamos a los nuevos nombres y compilamos nuestra biblioteca de clases.

**EL OBJETIVO ES COMPILAR SIN ERRORES NUESTRA BILBLIOTECA DE CLAES PARA LLAMARLA EN NUESTRO PROYECTO EN LA VISTA**

Un error importante se da tambien al no detectar el objeto ConfigurationManager

<img width="374" alt="image" src="https://github.com/user-attachments/assets/3b2bcfe3-414e-467e-bd7b-27d67c376695" />

Instalemos el nuget en el proyecto. 

<img width="481" alt="image" src="https://github.com/user-attachments/assets/665f914d-2f1c-4af5-a6c4-419f00e1451a" />

**CON ESTO QUEDA COMPILADO DE MANERA CORRECTA NUESTA BIBLIOTECA DE CLASES**

Intentamos compilar la aplicación Widows Forma y observamos que tiene ERRORES por que no existe ningun objeto del backend

Para resolver este problema, realizaremos lo siguiente 

1. Incluiremos como referencia nuestra biblioteca de clases. 

<img width="338" alt="image" src="https://github.com/user-attachments/assets/60897f8b-d2fd-4cb2-a63c-5b81013a3bc7" />
<br/>

<img width="598" alt="image" src="https://github.com/user-attachments/assets/57334f01-6460-40b3-85c3-11beea48c8fd" />
<br/>

<img width="235" alt="image" src="https://github.com/user-attachments/assets/7c79bb33-a8d8-48d4-acef-fa322c86c950" />
<br/>

2. Renombrar los Using 

<img width="263" alt="image" src="https://github.com/user-attachments/assets/807859f1-914c-46c4-aabf-34c071af5944" />

3. Las clases que son Internal tendran que cambiar a Public

<img width="414" alt="image" src="https://github.com/user-attachments/assets/e4ce2ba9-9564-4516-9006-45251efdc5cb" />

4. Corregir todos los errores que se presenten apuntando a la biblioteca de clases. 

LA APLICACIÓN DEBE CORRER Y FUNCIONAR DE MANERA CORRECTA ESTRUCTURADA DE LA SIGUIENTE MANERA. 

<img width="228" alt="image" src="https://github.com/user-attachments/assets/407b5955-19e0-47bd-8099-d7a3571c57f4" />

# Creando el WEB API de nuestro proyecto.

1. Creamos un nuevo proyecto dentro de nuestra solución 

<img width="668" alt="image" src="https://github.com/user-attachments/assets/4b398b7d-c788-4c74-941b-4012cf9762d4" />


2. Creamos un proyecto de Web API

<img width="642" alt="image" src="https://github.com/user-attachments/assets/f9b9846f-6848-4b56-b019-4110ae88c39f" />

3. Colocamos un nombre 

<img width="615" alt="image" src="https://github.com/user-attachments/assets/403d1240-6c48-4a7e-bd61-26cb7de58359" />

<br/>

<img width="530" alt="image" src="https://github.com/user-attachments/assets/93ced93a-0ea2-47fa-852c-d5e2ae68fb13" />

4. Agregamos la clase del controlador API que contendra las funciones que vamos a exponer en la WEB 

<img width="1198" alt="image" src="https://github.com/user-attachments/assets/1779c73e-0a1e-4db4-89e0-1a57fe6671ae" />

5. Nuestro nuevo controlador nos quedo de la siguiente manera. 

<img width="425" alt="image" src="https://github.com/user-attachments/assets/88c1da4a-6b92-46aa-8ce8-006d5916bdd9" />

6. Al igual que en nuestro proyecto de Windows Form, en este proyecto WEB tambien agregaremos una referencia al proyecto, y será nuestra biblioteca de clases. 

<img width="388" alt="image" src="https://github.com/user-attachments/assets/993afc7f-2ef1-481a-97cf-85c6af6b55da" />
<br />

7. Buscamos la biblioteca de clases

<img width="637" alt="image" src="https://github.com/user-attachments/assets/f6669881-4dec-4743-b2cd-76b45c46a276" />

8. El proyecto debe de quedar de la siguiente manera 
<img width="170" alt="image" src="https://github.com/user-attachments/assets/b7831fcd-ba0d-49b5-a790-6c028ca506c3" />

9. Agregamos los namespace que ocuparemos en el API WEB, asi como atributos que definiran el comportamiento de nuestra WEB API 

<img width="367" alt="image" src="https://github.com/user-attachments/assets/df8d80ec-b377-4680-9140-aed7ed5cc835" />

10. Declaramos dos objetos

<img width="790" alt="image" src="https://github.com/user-attachments/assets/e9045c1b-61da-4c8d-97f9-bc882bc793a0" />

11. Declaramos el constructor 

````c#
        public EstudiantesControllerAPI_test(EstudiantesController estudiantesController, ILogger<EstudiantesControllerAPI_test> logger)
        {
            _estudiantesController = estudiantesController;
            _logger = logger;
        }

````

12. En nuestra clase heredaremos de ControllerBase que ya nos brinda respuestas HTTP 
````c#
public class EstudiantesControllerAPI_test : ControllerBase
````
<img width="491" alt="image" src="https://github.com/user-attachments/assets/3156e6b9-e0cb-4467-a503-b5a6b88303af" />
<br/>
<img width="536" alt="image" src="https://github.com/user-attachments/assets/fd1af82e-1688-4359-a851-5ce22e609d0f" />

12. Finalmente creamos nuestra función que devolvera los estudiantes, trabajando con los controllers que hicimos en nuestro proyecto de la biblioteca de clases. 

<img width="1055" alt="image" src="https://github.com/user-attachments/assets/bbf3104d-db19-4777-9a80-bb57bdbbf557" />

# Publicar el API en Render

1. Agregar dos archivos necesarios para publicar en Render. 

2. **.dockerignore**

<img width="706" alt="image" src="https://github.com/user-attachments/assets/6e6fa701-e241-462c-8a85-3565985a8014" />


3. Agregamos un nuevo elemento al proyecto, seleccionamos archivo de texto y lo nombramos tal cual esta en el paso 2. 
````
# Archivos y carpetas generales a ignorar
**/.classpath
**/.dockerignore
**/.env
**/.git
**/.gitignore
**/.project
**/.settings
**/.toolstarget
**/.vs
**/.vscode
**/*.*proj.user
**/*.dbmdl
**/*.jfm
**/bin
**/obj
**/charts
**/docker-compose*
**/compose*
**/Dockerfile*
**/node_modules
**/npm-debug.log
**/secrets.dev.yaml
**/values.dev.yaml
README.md

# Ignorar específicamente el proyecto Windows Forms
ControlEscolar/
ControlEscolar.Tests/
# Cualquier otro proyecto específico de Windows que no sea necesario para la API

# Ignorar archivos de desarrollo
**/*.user
**/*.suo

````
4. **Dockerfile**

5. Abrimos la carpeta donde se encuentra la solución del proyecto. 

6. Creamos un archivo sin extensión llamado Dockerfile, abrimos un notepad y creamos un archivo con este nombre entre comillas 

Contenido del archivo
````
# Etapa de construcción
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /app

# Copiar toda la solución primero
COPY . ./

# Listar los directorios para depuración
RUN ls -la

# Intentar construir solo el proyecto API
RUN find . -name "API_Estudiantes_Test.csproj" -exec dotnet publish {} -c Release -o /app/out \;

# Si lo anterior falla, intentar buscar la API por nombre
RUN if [ ! -d /app/out ]; then \
    find . -name "*.csproj" | grep -i api | xargs -I {} dotnet publish {} -c Release -o /app/out; \
    fi

# Etapa final
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app/out .
EXPOSE 80
EXPOSE 443

# Buscar el nombre exacto del DLL de la API
RUN find . -name "*.dll" | grep -i api

# Entrypoint dinámico que busca el archivo API.dll
ENTRYPOINT ["sh", "-c", "dotnet $(find . -name \"*API.dll\" | head -1)"]
````

7. Subir el proyecto del Web Api a Git con la misma cuenta que tenemos el registro en render

8. Abrimos nuestra cuenta en Render y creamos un nuevo proyecto de tipo WS

<img width="179" alt="image" src="https://github.com/user-attachments/assets/e67b95ac-3585-43d6-9319-bb47129b7333" />

9. Seleccionamos nuestro proyecto WEB API Net Core que subimos en Git

<img width="1009" alt="image" src="https://github.com/user-attachments/assets/b004a29b-cd67-4f87-a57e-122254e8ff6a" />

10. Configuramos de la siguiente manera 

<img width="1033" alt="image" src="https://github.com/user-attachments/assets/5a028d07-2b9a-47e4-a29b-de438364d088" />

11. Seleccionamos el plan gratuito 

<img width="992" alt="image" src="https://github.com/user-attachments/assets/2c0beb4f-7c37-49e1-80d9-68a73d333667" />

12. Creamos una variable de entorno para la cadena de conexión

````
ConnectionStrings__DefaultConnection
````
````
ConnectionStrings__DefaultConnection=Host=XXXX;Port=5432;Database=XXXX;Username=XXXX;Password=XXXX;SSL Mode=Require;Trust Server Certificate=true;
````

<img width="1021" alt="image" src="https://github.com/user-attachments/assets/a13f97f4-617f-4b76-a0b9-937091e90aeb" />

13. Hacemos el Deploy de nuestro WS 

<img width="187" alt="image" src="https://github.com/user-attachments/assets/0afc5ae8-f2b3-46a0-b6d8-56f565525bd5" />

# Probando en POSTMAN 

1. Generamos una colección en blanco 

<img width="302" alt="image" src="https://github.com/user-attachments/assets/b6868761-b094-4a2d-b36c-5d7ea08750ea" />

2. Colocan un nombre 

<img width="368" alt="image" src="https://github.com/user-attachments/assets/1ccac961-f2d5-4b1e-9a03-5b7b99ea60aa" />

3. Añadimos un request 

<img width="221" alt="image" src="https://github.com/user-attachments/assets/b4ff9c56-c955-426e-b4c3-ca91a1d01120" />

4. Colocamos un nombre

<img width="544" alt="image" src="https://github.com/user-attachments/assets/780c80d5-fc07-4789-af40-adec45441784" />

5. Generamos el URL de la petición, verifiquen que sea GET la petición HTTP

<img width="536" alt="image" src="https://github.com/user-attachments/assets/be902c38-f340-4c01-bb36-8eb3a776cc89" />

``
https://controlescolar-api-test.onrender.com/api/estudiantescontrollerapi_test/list_estudiantes?soloActivos=true&tipoFecha=2&fechaInicio=2025-01-01&fechaFin=2025-05-09
``
Hacemos la petición, obtendremos un error 500

Para observar los errores vayamos a los LOGS de render para identificar el error

# Creando la inyección de dependencias y modificando el constructor de la clase PostgreSQLDataAcces

1. En el Program del API indicaremos nuestra dependencias del proyecto. 

````c#
using ControlEscolarCore.Controller;
using ControlEscolarCore.Data;

````
````c#
// Configurar la cadena de conexión para PostgreSQLDataAccess
PostgreSQLDataAccess.ConnectionString = builder.Configuration.GetConnectionString("DefaultConnection");
````

````c#
//Agregamos el controller de Estudiantes
builder.Services.AddScoped<EstudiantesController>();
````

El Program del API queda de la siguiente manera:
````c#
using ControlEscolarCore.Controller;
using ControlEscolarCore.Data;


var builder = WebApplication.CreateBuilder(args);

// Configurar la cadena de conexión para PostgreSQLDataAccess
PostgreSQLDataAccess.ConnectionString = builder.Configuration.GetConnectionString("DefaultConnection");

// Add services to the container.

builder.Services.AddControllers();
// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
//Agregamos el controller de Estudiantes
builder.Services.AddScoped<EstudiantesController>();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseAuthorization();

app.MapControllers();

app.Run();

````

2. Tenemos que hacer algunas modificaciones en el PostgreSQLDataAccess para que no solo inicie con nuestra cadena de conexión del proyecto Windows Forms, si no que tambien pueda iniciar con la que tenemos en el API 

Comentamos la inicialización 
````c#
 // Cadena de conexión desde App.Config
 //private static readonly string _ConnectionString = ConfigurationManager.ConnectionStrings["ConexionBD"].ConnectionString;
````

````c#
 // Campo estático para almacenar la cadena de conexión
 private static string _connectionString;
````

````c#
  // Propiedad para establecer la cadena de conexión desde el API
  public static string ConnectionString
  {
      get
      {
          if (string.IsNullOrEmpty(_connectionString))
          {
              try
              {
                  // Intenta obtener desde ConfigurationManager (Windows Forms)
                  _connectionString = ConfigurationManager.ConnectionStrings["ConexionBD"]?.ConnectionString;
              }
              catch (Exception ex)
              {
                  _logger.Warn(ex, "No se pudo obtener la cadena de conexión desde ConfigurationManager");
              }
          }
          return _connectionString;
      }
      set { _connectionString = value; }
  }
````
Comentamos el constructor ya que no nos funciona del todo
````c#
        ///// <summary>
        ///// Constructor privado para implementar el patrón Singleton.
        ///// </summary>
        //private PostgreSQLDataAccess()
        //{
        //    try
        //    {
        //        _connection = new NpgsqlConnection(_ConnectionString);
        //        _logger.Info("Instancia de acceso a datos creada correctamente");
        //    }
        //    catch (Exception ex)
        //    {
        //        _logger.Fatal(ex, "Error al inicializar el acceso a la base de datos");
        //        throw;
        //    }
        //}
````

Nuevo constructor 

````c#
        private PostgreSQLDataAccess()
        {
            try
            {
                if (string.IsNullOrEmpty(ConnectionString))
                {
                    throw new InvalidOperationException("La cadena de conexión no está configurada. Asegúrate de establecer PostgreSQLDataAccess.ConnectionString antes de usar la clase.");
                }

                _connection = new NpgsqlConnection(ConnectionString);
                _logger.Info("Instancia de acceso a datos creada correctamente");
            }
            catch (Exception ex)
            {
                _logger.Fatal(ex, "Error al inicializar el acceso a la base de datos");
                throw;
            }
        }
````

3. Generamos versión
4. Subimos versión a GIT
5. Publicamos en Render

6. Probamos de nuevo en POSTMAN

