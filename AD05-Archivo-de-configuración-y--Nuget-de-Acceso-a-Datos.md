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

