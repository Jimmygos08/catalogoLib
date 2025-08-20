# catalogoLib

📚 Catálogo de Libros con API

Un proyecto en Java que implementa un catálogo de libros, el cual se comunica con un API para obtener y enviar información en JSON.

✨ Características

✅ Consultar lista de libros desde una API
✅ Buscar libros por título, autor o categoría
✅ Agregar, actualizar y eliminar libros en el catálogo
✅ Manejo de datos en formato JSON
✅ Estructura lista para escalar hacia una aplicación web o móvil

🛠️ Tecnologías utilizadas

☕ Java 8+

🌐 API REST (para la comunicación cliente-servidor)

📦 Gson o org.json (parseo de JSON)

🔗 HttpURLConnection / cliente HTTP

⚙️ Instalación y ejecución

Clona este repositorio:

git clone https://github.com/tu-usuario/catalogo-libros-api.git
cd catalogo-libros-api


Compila el proyecto:

javac -cp ".:libs/*" src/Main.java -d out


Ejecuta la aplicación:

java -cp ".:libs/*:out" Main

🔑 Configuración de la API

Configura la URL del servicio en config.properties:

API_URL=https://api.mi-catalogo-libros.com


Si la API requiere autenticación, agrega tu API Key:

API_KEY=tu_api_key

🖥️ Ejemplo de uso
1. Listar libros disponibles
2. Buscar libro por título
3. Agregar un nuevo libro
4. Eliminar libro
5. Salir


Ejemplo de respuesta de la API en JSON:

{
  "id": 1,
  "titulo": "Cien años de soledad",
  "autor": "Gabriel García Márquez",
  "categoria": "Realismo mágico",
  "anio": 1967
}

📂 Estructura del proyecto
catalogo-libros-api/
│── src/
│   ├── Main.java
│   ├── ApiService.java
│   ├── Libro.java
│   ├── JsonParser.java
│── libs/              # Dependencias (ej. Gson o JSON)
│── config.properties
│── README.md

🤝 Contribuciones

Las contribuciones son bienvenidas 🙌.
Si deseas mejorar el proyecto, abre un issue o envía un pull request.

📜 Licencia

Este proyecto se distribuye bajo la licencia MIT.
