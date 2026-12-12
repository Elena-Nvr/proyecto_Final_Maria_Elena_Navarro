# Suite de pruebas de API – Toolshop
 
Pruebas automatizadas en Postman para la API de [Toolshop](https://api.practicesoftwaretesting.com), una tienda hecha para practicar testing.
 
- **Versión de la API (contrato):** 5.0.0
- **Peticiones:** 176

## Estructura del repositorio
 
```text
api/
├── postman/
│   ├── Suite-API-Toolshop.postman_collection.json
│   └── Toolshop.postman_environment.json
└── reportes/
    ├── runner.png
    └── reporte.md

# Reporte de ejecución – Suite de API 

Fecha: 9-dic-2026
API: Toolshop · versión del contrato: 5.0.0
Resultado: [5] pruebas, [5] pasaron, [0] fallaron

## Detalle

PASÓ/FALLÓ: GET brands reporte | Código esperado 200
PASÓ/FALLÓ: GET categories reporte | Código esperado 200
PASÓ/FALLÓ: GET products reporte | Código esperado 200
PASÓ/FALLÓ: POST carts reporte | Código esperado 201
PASÓ/FALLÓ: GET reports total sales reporte | Código esperado 200   

 ## Qué prueba la suite
 
| Carpeta | Peticiones | Qué comprueba |
|---|:---:|---|
| Flujos por API | 99 | Casos válidos e inválidos de 8 recursos: Brands, Carts, Categories, Favorites, Images, Invoices, Products y Users. |
| Roles | 26 | Qué puede hacer cada tipo de usuario: sin token, usuario y administrador. |
| Esquemas | 22 | Que las respuestas tengan los campos y tipos correctos. Incluye un mock local con errores a propósito. |
| Ciclo de vida | 22 | Vencimiento y renovación del token, flujo del carrito y cierre de sesión. |
| Reporte | 7 | Genera un reporte de la ejecución en texto. |
 

Códigos que se verifican:
 
| Código | Situación |
|:---:|---|
| 200, 201, 204 | La operación funciona |
| 401 | Falta el token |
| 403 | El rol no tiene permiso |
| 404 | El recurso no existe |
| 409 | Dato repetido (correo o slug) |
| 422 | Datos inválidos o cuerpo vacío | 


**Matriz de permisos** (código esperado):
 
| N.º | Endpoint / Recurso | Método | Sin token | Usuario | Administrador |
|:---:|---|:---:|:---:|:---:|:---:|
| 1 | `/users/me` | GET | 401 | 200 | 200 |
| 2 | `/invoices` | GET | 401 | 200 | 200 |
| 3 | `/reports/total-sales-per-country` | GET | 401 | 403 | 200 |
| 4 | `/favorites` | GET | 401 | 200 | 200 |
| 5 | `/brands/id-inexistente-000` | DELETE | 401 | 403 | 404 |
| 6 | `/users/{idAdmin}` | GET | 401 | 404 | 200 |
 


## Seguridad
 
El repositorio es público: cualquiera puede leer lo que se suba. Por eso se sube la colección y una plantilla vacía del entorno, nunca los valores reales.
 
| Archivo | ¿Se sube? | Motivo |
|---|:---:|---|
| Colección | Sí | Usa `{{variables}}` en lugar de claves y tokens |
| `Toolshop.postman_environment.json` (plantilla, valores vacíos) | Sí | Muestra qué variables hay que crear |
| Entorno exportado con tus claves o tokens | **No** | Contiene los secretos reales |
| Capturas y reportes | Sí | Revisa que no muestren tokens ni claves |
 
**Variables que deben quedar vacías en el repositorio:** `testUser`, `testPass`, `adminUser`, `adminPass`, `tokenUser`, `tokenAdmin`, `tokenNuevo` y `tokenCierre`. Las claves y los tokens van como tipo *secret*.
 