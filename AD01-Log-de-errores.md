# Configuración programática de NLog

Vamos a crear una clase llamada **LoggingManager **dentro de nuestra capa **Utilities**
Esta clase nos servirá para configurar el log de errores de nuestro proyecto. 

```cs
using System;
using System.IO;
using NLog;
using NLog.Config;
using NLog.Targets;

namespace ProyectoEscolar.Utilities
{
    /// <summary>
    /// Clase utilitaria para configurar y manejar el logging en todo el proyecto.
    /// </summary>
    public static class LoggingManager
    {
        private static bool _isConfigured = false;
        
        /// <summary>
        /// Configura NLog para todo el proyecto. Este método debe llamarse al inicio de la aplicación.
        /// </summary>
        public static void ConfigureLogging()
        {
            // Evitar configurar múltiples veces
            if (_isConfigured)
                return;
            
            try
            {
                // Crear una nueva configuración
                LoggingConfiguration config = new LoggingConfiguration();
                
                // Crear directorio de logs si no existe
                string logDirectory = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "logs");
                if (!Directory.Exists(logDirectory))
                {
                    Directory.CreateDirectory(logDirectory);
                }
                
                // Target para errores - archivo separado
                FileTarget errorFileTarget = new FileTarget
                {
                    Name = "errorfile",
                    FileName = Path.Combine(logDirectory, "error-${shortdate}.log"),
                    Layout = "${longdate} | ${level:uppercase=true} | ${logger} | ${message} ${exception:format=ToString}"
                };
                
                // Target para logs generales
                FileTarget logFileTarget = new FileTarget
                {
                    Name = "logfile",
                    FileName = Path.Combine(logDirectory, "all-${shortdate}.log"),
                    Layout = "${longdate} | ${level:uppercase=true} | ${logger} | ${message}"
                };
                
                // Target para debug - contiene información detallada
                FileTarget debugFileTarget = new FileTarget
                {
                    Name = "debugfile",
                    FileName = Path.Combine(logDirectory, "debug-${shortdate}.log"),
                    Layout = "${longdate} | ${level:uppercase=true} | ${logger} | ${callsite} | ${message}"
                };
                
                // Target para logs de base de datos
                FileTarget dbFileTarget = new FileTarget
                {
                    Name = "dbfile",
                    FileName = Path.Combine(logDirectory, "database-${shortdate}.log"),
                    Layout = "${longdate} | ${level:uppercase=true} | ${message}"
                };
                
                // Reglas para enrutamiento de logs
                
                // Errores y fatales van al archivo de errores (cualquier origen)
                config.AddRule(LogLevel.Error, LogLevel.Fatal, errorFileTarget);
                
                // Todos los mensajes van al archivo general
                config.AddRule(LogLevel.Info, LogLevel.Fatal, logFileTarget);
                
                // Logs de debug solo van al archivo de debug (incluye Trace)
                config.AddRule(LogLevel.Trace, LogLevel.Debug, debugFileTarget);
                
                // Logs específicos de base de datos
                config.AddRuleForLogger("ProyectoEscolar.Data.*", LogLevel.Debug, LogLevel.Fatal, dbFileTarget);
                
                // Aplicar la configuración
                LogManager.Configuration = config;
                
                _isConfigured = true;
                
                // Registrar que se ha configurado correctamente
                Logger logger = LogManager.GetLogger("LoggingManager");
                logger.Info("Sistema de logging configurado correctamente");
            }
            catch (Exception ex)
            {
                // En caso de error, intentar escribir a la consola o a un archivo simple
                try
                {
                    string errorMsg = $"Error al configurar el sistema de logging: {ex.Message}";
                    Console.WriteLine(errorMsg);
                    
                    // Intenta escribir a un archivo de emergencia
                    string emergencyLog = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "log_error.txt");
                    File.AppendAllText(emergencyLog, $"{DateTime.Now}: {errorMsg}\n{ex}\n\n");
                }
                catch
                {
                    // No podemos hacer mucho más si esto falla
                }
            }
        }
        
        /// <summary>
        /// Obtiene un logger con el nombre especificado
        /// </summary>
        /// <param name="loggerName">Nombre del logger, normalmente el nombre completo de la clase</param>
        /// <returns>Una instancia de Logger</returns>
        public static Logger GetLogger(string loggerName)
        {
            if (!_isConfigured)
                ConfigureLogging();
                
            return LogManager.GetLogger(loggerName);
        }
        
        /// <summary>
        /// Obtiene un logger para la clase llamadora
        /// </summary>
        /// <returns>Una instancia de Logger</returns>
        public static Logger GetCurrentClassLogger()
        {
            if (!_isConfigured)
                ConfigureLogging();
                
            return LogManager.GetCurrentClassLogger();
        }
    }
}
```

# Inicialización del log de Errores

Colocar las siguientes lineas en la clase Program.cs

Namespaces
```cs
using NLog;
using ProyectoEscolar.Utilities;
```

Variable global
``` cs
// Logger para el programa principal
private static Logger _logger;
```

Inicialización dentro del Main()
```cs
// Inicializar el sistema de logging
LoggingManager.ConfigureLogging();
_logger = LoggingManager.GetLogger("ControlEscolar.Program");
_logger.Info("Aplicación iniciada");
```

 
