EVALUACIÓN DE LA FORMACIÓN (SEGUIMIENTO)
Una aplicación web moderna, ágil y funcional diseñada para realizar el seguimiento y la evaluación en tiempo real durante el desarrollo de sesiones formativas.
📌 Descripción General
EVALUACIÓN DE LA FORMACIÓN (SEGUIMIENTO) permite recolectar, visualizar y analizar de manera instantánea el impacto de una formación. Se conecta directamente con una Hoja de Cálculo de Google (Google Sheets) vinculada a un Formulario de Google (Google Forms), permitiendo a los organizadores y ponentes tomar el pulso de la sesión, resolver dudas al instante y adaptar futuros encuentros.
✨ Características Principales
1. Panel de Usuarios (Pestaña Pública)
Cuadro de Mando Integrado: Resumen de métricas clave que incluye total de respuestas, valoración media sobre 5, dudas enviadas y propuestas planteadas.
Gráfica de Valoración del Aprendizaje: Gráfico interactivo alimentado por Chart.js que muestra la distribución del nivel de aprendizaje alcanzado por los participantes (de 1 a 5).
Gestión de Dudas de la Sesión: Listado en vivo con las inquietudes y preguntas formuladas por los asistentes para su resolución inmediata.
Propuestas para Próximas Sesiones: Recopilación organizada de sugerencias e ideas aportadas por el grupo para dar continuidad a la formación.
Instrucciones Integradas: Botón de ayuda interactivo con explicaciones sencillas sobre el funcionamiento del panel.
2. Panel de Administración (Pestaña Restringida)
Acceso Protegido por Contraseña: Zona segura para gestores y coordinadores de la formación.
Enlaces Directos de Gestión:
Acceso directo al Formulario de Google que completan los usuarios.
Acceso directo a la Base de Datos en Google Sheets para edición o eliminación de registros.
Herramientas de Exportación:
Exportar a Excel (.xlsx): Descarga inmediata de todos los datos recopilados en un libro de trabajo nativo.
Exportar Informe PDF: Generación automática de un informe formal en PDF que incluye portada ejecutiva, resumen de indicadores, gráfico de valoración, listado numerado de dudas y propuestas, así como paginación oficial.
Limpieza de Datos: Función para restablecer las métricas y vaciar la vista actual ante una nueva sesión.
Gestor de Conexión Apps Script: Espacio para configurar e interactuar con la URL de la API de Google Apps Script.
🛠️ Tecnologías Utilizadas
HTML5 & CSS3 Puro: Diseño personalizado sin librerías ni dependencias tipo Tailwind CSS para garantizar máxima estabilidad y compatibilidad.
Paleta de Color: Inspirada en la bandera de Motril (blancos y azules pasteles).
JavaScript Vanilla (ES6+): Lógica orientada a eventos, manipulación del DOM y peticiones asíncronas.
Chart.js: Renderizado de gráficos estadísticos en canvas.
SheetJS (xlsx): Conversión y exportación de datos a hojas de cálculo Excel.
jsPDF: Generación sintética y estructurada de documentos PDF en el navegador.
FontAwesome 6: Iconografía vectorial profesional.
📊 Estructura de Datos (Google Sheet)
La Hoja de Cálculo receptora debe mantener la siguiente estructura de columnas:
Marca temporal (Columna A - procesada internamente)
VALORACIÓN DE TU APRENDIZAJE (Columna B - valores numéricos de 1 a 5)
DUDAS (Columna C - texto libre)
PROPUESTAS PARA LAS PRÓXIMAS SESIONES (Columna D - texto libre)
🔗 Vinculación con Google Sheets (Google Apps Script)
Para sincronizar la aplicación con tu Hoja de Cálculo en tiempo real:
Abre tu hoja en Google Sheets y dirígete a Extensiones > Apps Script.
Copia el siguiente código en el editor:
function doGet() {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = sheet.getDataRange().getValues();
  var headers = data[0];
  var result = [];
  
  for (var i = 1; i < data.length; i++) {
    var obj = {};
    for (var j = 0; j < headers.length; j++) {
      obj[headers[j]] = data[i][j];
    }
    result.push(obj);
  }
  
  return ContentService.createTextOutput(JSON.stringify(result))
    .setMimeType(ContentService.MimeType.JSON);
}


Haz clic en Desplegar > Nuevo despliegue.
Selecciona el tipo Aplicación web.
En Quién tiene acceso, selecciona Cualquier persona (imprescindible para permitir lectura pública via API).
Copia la URL de la aplicación web obtenida y pégala en la constante GOOGLE_APPS_SCRIPT_URL dentro del archivo evaluacion_formacion.html o a través del Panel de Administración.
✒️ Créditos y Autoría
Elaborada por: El loco de la mochila: https://blogsaverroes.juntadeandalucia.es/ellocodelamochila/
Año de creación: 2026
