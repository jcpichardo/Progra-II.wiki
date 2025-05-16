# Creación de la App en Windows Forms. 

En esta aplicación creen dos carpetas Model y Service. 

En model va la clase estudiantes y la clase persona estas son iguales a las que ya creamos en las clases pasadas. Aqui no agregamos la biblioteca de clases por que esta proyecto es la SIMULACIÓN DE OTRO PROYECTO TOTALMENTE INDEPENDIENTE AL NUESTRO. 

En la carpeta de Service crean la clase Api Service. 
````c#
using ControlEscolarCore.Model;
using Newtonsoft.Json;
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Net.Http;
using System.Threading.Tasks;

public class ApiService
{
    private readonly HttpClient _httpClient;
    // Obtener la URL desde el archivo  configuración
    private readonly string _baseUrl = ConfigurationManager.AppSettings["ApiBaseUrl"] ?? throw new InvalidOperationException("La clave 'ApiBaseUrl' no está configurada en AppSettings.");

    public ApiService()
    {
        _httpClient = new HttpClient();
        _httpClient.Timeout = TimeSpan.FromSeconds(30);   
    }

    public async Task<List<Estudiante>> GetEstudiantesAsync(bool soloActivos = true,
                                                          int tipoFecha = 2,
                                                          DateTime? fechaInicio = null,
                                                          DateTime? fechaFin = null)
    {
        try
        {
            string endpoint = "estudiantescontrollerapi_test/list_estudiantes";
            string queryString = $"?soloActivos={soloActivos}&tipoFecha={tipoFecha}";

            if (fechaInicio.HasValue)
                queryString += $"&fechaInicio={fechaInicio.Value:yyyy-MM-dd}";

            if (fechaFin.HasValue)
                queryString += $"&fechaFin={fechaFin.Value:yyyy-MM-dd}";

            HttpResponseMessage response = await _httpClient.GetAsync(_baseUrl + endpoint + queryString);

            if (response.IsSuccessStatusCode)
            {
                string json = await response.Content.ReadAsStringAsync();
                return JsonConvert.DeserializeObject<List<Estudiante>>(json);
            }
            else
            {
                // Manejar errores
                string errorContent = await response.Content.ReadAsStringAsync();
                throw new Exception($"Error al obtener estudiantes: {response.StatusCode} - {errorContent}");
            }
        }
        catch (Exception ex)
        {
            // Loguear y relanzar la excepción
            Console.WriteLine($"Error en API: {ex.Message}");
            throw;
        }
    }
}
````
Este clase consumira el API que publicamos 

En el archivo de confuración creen una variable para consumir nuestra URL base que por lo general no cambiara y es la base de nuestra API
````c#
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
	<appSettings>
		<add key="ApiBaseUrl" value="https://controlescolar-api-test.onrender.com/api/" />
	</appSettings>
</configuration>
````

En una ventana de windows forms creen un data grid view y un boton 
````c#
using System;
using System.Configuration;

namespace ConsumiendoAPI_Test
{
    public partial class Form1 : Form
    {
        private readonly ApiService _apiService;
        public Form1()
        {
            InitializeComponent();
            _apiService = new ApiService();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            Consulta();
        }


        private async void Consulta()
        {
            try
            {
                Cursor = Cursors.WaitCursor;
                var estudiantes = await _apiService.GetEstudiantesAsync(true, 2, DateTime.Parse("01/01/2025"), DateTime.Parse("10/05/2025"));

                // Mostrar resultados
                dataGridView1.DataSource = estudiantes;
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error al consultar estudiantes: {ex.Message}");
            }
            finally
            {
                Cursor = Cursors.Default;
            }
        }

        private void button1_Click(object sender, EventArgs e)
        {
            Consulta();
        }
    }
}

````

En esta ventana consumimos nuestra clase APIService para poblar la lista de estudiantes


