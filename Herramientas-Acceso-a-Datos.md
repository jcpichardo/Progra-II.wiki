# Agregando el archivo de configuración al proyecto

<img width="1186" alt="image" src="https://github.com/user-attachments/assets/48293027-ae57-486c-bebc-9d1b6287baad" />


```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
	<startup>
		<supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.7.2" />
	</startup>
	<connectionStrings>
		<!-- Cadena de conexión para PostgreSQL en Render - Control Estudiantes -->
		<add name="ConexionBD"
			 connectionString="Host=SU_HOST;Port=5432;Database=SU_BD;Username=SU_USERNAME;Password=SU_PASS;SSL Mode=Require;Trust Server Certificate=true;"
			 providerName="Npgsql" />
	</connectionStrings>
</configuration>
```

# Instalar Npgsql 

Es la biblioteca estándar para conectar .NET con PostgreSQL.

Para utilizar esta clase necesitarás:

Instalar el paquete Npgsql desde NuGet:

En Visual Studio: Herramientas > Administrador de paquetes NuGet > Consola del Administrador de paquetes
Escribir: Install-Package Npgsql

<img width="591" alt="image" src="https://github.com/user-attachments/assets/263e0df3-71f5-4aee-8fc8-b4113026a31d" />

# Instalar NLog desde NuGet

Herramienta que utilizaremos para el registro de errores y eventos.

Niveles de logging:

Error: Para errores críticos que afectan la operación
Info: Para información general sobre operaciones exitosas
Debug: Para información detallada útil durante el desarrollo
Trace: Para información muy detallada como valores de parámetros

<img width="574" alt="image" src="https://github.com/user-attachments/assets/228febcc-c3f2-4d94-98d9-217c31c17ea6" />

<img width="566" alt="image" src="https://github.com/user-attachments/assets/da1b97e3-9bec-4915-ab23-d2582fa5ed6d" />


 
