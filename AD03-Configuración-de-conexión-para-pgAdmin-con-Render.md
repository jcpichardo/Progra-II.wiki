## Paso 1: Abrir pgAdmin

1. Inicia pgAdmin en tu computadora
2. Haz clic derecho en "Servers" en el panel izquierdo
3. Selecciona "Create" y luego "Server..."

## Paso 2: Configurar la conexión

En la ventana que aparece, completa la siguiente información:

### Pestaña "General":
- **Name**: Un nombre descriptivo para tu conexión (por ejemplo, "Render-ControlEstudiantes")

### Pestaña "Connection":
- **Host name/address**: Usa el valor de "Host" que encontrarás en la página de detalles de tu base de datos en Render (algo como `dpg-xxxxx-a.oregon-postgres.render.com`)
- **Port**: 5432 (el puerto predeterminado, confirma en los detalles de Render)
- **Maintenance database**: El nombre de tu base de datos (por ejemplo, `db_control_estudiantes`)
- **Username**: El nombre de usuario proporcionado por Render
- **Password**: La contraseña proporcionada por Render
- **Save password?**: Marca esta casilla si quieres guardar la contraseña

### Pestaña "SSL":
- **SSL mode**: Selecciona "Require" (Render requiere conexiones SSL)
- Puedes dejar las demás opciones con sus valores predeterminados

## Paso 3: Probar la conexión

1. Haz clic en "Save" para guardar la configuración
2. pgAdmin intentará conectarse a tu base de datos
3. Si la conexión es exitosa, verás tu servidor en el panel izquierdo

