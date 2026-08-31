# Proyecto Inventario

## 1. Qué hace

API REST sencilla para administrar el inventario de productos de una empresa (cantidad, precio y ubicación en bodega). Permite consultar, crear, actualizar y eliminar productos. Los datos se guardan en memoria (no usa base de datos), así que se reinician cada vez que se reinicia la aplicación.

Este proyecto se entrega **sin colecciones de Postman y sin pruebas**. Esa parte es el ejercicio.

## 2. Requisitos

- Java 17 o superior
- Maven 3.8 o superior

## 3. Cómo ejecutarlo

Desde la carpeta del proyecto:

```bash
mvn spring-boot:run
```

También se puede ejecutar desde el IDE (IntelliJ, Eclipse, VS Code) usando el botón Run sobre la clase `InventarioApplication`.

## 4. Puerto utilizado

`8083` → la API queda disponible en `http://localhost:8083`

## 5. Endpoints disponibles

| Método | Endpoint | Descripción |
|---|---|---|
| GET | /api/inventario | Lista todos los productos del inventario |
| GET | /api/inventario/{id} | Obtiene un producto por id |
| POST | /api/inventario | Crea un producto nuevo |
| PUT | /api/inventario/{id} | Actualiza un producto existente |
| DELETE | /api/inventario/{id} | Elimina un producto |

El proyecto arranca con 4 productos ya cargados (ids 1 a 4), incluyendo uno con cantidad en 0 (Monitor LG), para tener casos interesantes que probar desde el inicio.

## 6. Ejemplos de requests

```
GET http://localhost:8083/api/inventario
GET http://localhost:8083/api/inventario/1
DELETE http://localhost:8083/api/inventario/2
```

## 7. Ejemplo de JSON para POST

```json
{
  "nombre": "Impresora HP LaserJet",
  "categoria": "Electrónica",
  "cantidad": 5,
  "precio": 780000,
  "ubicacion": "Bodega A"
}
```

## 8. Ejemplo de JSON para PUT

```json
{
  "nombre": "Impresora HP LaserJet",
  "categoria": "Electrónica",
  "cantidad": 2,
  "precio": 780000,
  "ubicacion": "Bodega B"
}
```

(El PUT reemplaza los datos del producto con el id indicado en la URL.)

## 9. Qué debería devolver cada endpoint

- `GET /api/inventario` → 200 OK con la lista de productos.
- `GET /api/inventario/{id}` → 200 OK con el producto si el id existe, o 404 si no existe.
- `POST /api/inventario` → 201 Created con el producto creado, incluyendo el id que se le asignó.
- `PUT /api/inventario/{id}` → 200 OK con el producto actualizado, o 404 si el id no existe.
- `DELETE /api/inventario/{id}` → 204 No Content si se eliminó, o 404 si el id no existe.

---

## EJERCICIO POSTMAN + NEWMAN

Este proyecto se entrega sin colecciones ni pruebas de Postman. Ustedes deben construirlas.

### Paso 1
Ejecutar el proyecto Spring Boot y confirmar que quede corriendo en el puerto 8083.

### Paso 2
Identificar los endpoints disponibles probándolos manualmente en Postman. La tabla del punto 5 es el punto de partida, pero confirmen ustedes mismos las respuestas reales.

### Paso 3
Crear una colección nueva en Postman para este proyecto.

### Paso 4
Crear las peticiones GET, POST, PUT y DELETE correspondientes a `/api/inventario`.

### Paso 5
Crear pruebas en Postman para esas peticiones. Algunas ideas de lo que podrían comprobar (esto es solo la idea, no el código):

```text
- La respuesta debe tener status 200
- Existe un producto llamado "Laptop Dell Inspiron"
- La cantidad debe ser mayor o igual a 0
- El precio debe ser mayor que 0
- Existe un producto de categoría "Electrónica"
```

### Paso 6
Ejecutar manualmente las pruebas en Postman y revisar que pasen.

### Paso 7
Exportar la colección como archivo `.json`.

### Paso 8
Instalar Newman:

```bash
npm install -g newman
```

### Paso 9
Ejecutar la colección exportada:

```bash
newman run nombre-coleccion.json
```

### Paso 10
Analizar en la terminal cuáles pruebas pasaron y cuáles fallaron, y por qué.
