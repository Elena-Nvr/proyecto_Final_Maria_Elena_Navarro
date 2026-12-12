## 📌 Suite de pruebas de API – Toolshop
 
Pruebas automatizadas en Postman para la API de [Toolshop](https://api.practicesoftwaretesting.com), una tienda hecha para practicar testing.

## 👩‍💻 Autora
**María Elena Navarro Amaya**
 
### 📊 Información general

| Indicador | Valor |
|---|---|
| 🛠️ Herramienta | Postman |
| 🌐 API | Toolshop |
| 📋 Versión del contrato | 5.0.0 |
| 🧪 Peticiones de la colección | **176** |
| 📦 Recursos evaluados | **8** |
| 🔐 Perfiles de acceso | Sin token, usuario y administrador |

## Estructura del repositorio
 
```text
API/
├── Postman/
│   ├── Suite-API-Toolshop.postman_collection.json
│   └── Toolshop.postman_environment.json
│
└── reportes/
    ├── reporte-S29.md
    ├── reporte-S29.png
    └── runner-S29.png
```

# Reporte de ejecución – Suite de API 

Fecha: 9-dic-2026
API: Toolshop · versión del contrato: 5.0.0
Resultado: [5] pruebas, [5] pasaron, [0] fallaron
## 📊 Resultado de ejecución

| Indicador | Resultado |
|---|---:|
| 🧪 Pruebas ejecutadas | 5 |
| ✅ Pruebas aprobadas | 5 |
| ❌ Pruebas fallidas | 0 |
| 🎯 Porcentaje de éxito | 100 % |

**Estado general: ✅ APROBADO**

---
## 📋 Detalle de las pruebas

| N.º | Prueba | Código esperado | Resultado |
|:---:|---|:---:|:---:|
| 1 | GET brands reporte | 200 | ✅ PASÓ |
| 2 | GET categories reporte | 200 | ✅ PASÓ |
| 3 | GET products reporte | 200 | ✅ PASÓ |
| 4 | POST carts reporte | 201 | ✅ PASÓ |
| 5 | GET reports total sales reporte | 200 | ✅ PASÓ |

---
## 🧪 Cobertura de pruebas

La colección está organizada en cinco módulos principales.

| Módulo | Peticiones | Qué comprueba |
|---|:---:|---|
| 🔄 Flujos por API | 99 | Escenarios válidos e inválidos de los ocho recursos |
| 🔐 Roles | 26 | Acceso sin token, usuario y administrador |
| 📋 Esquemas | 22 | Campos y tipos de datos de las respuestas |
| ♻️ Ciclo de vida | 22 | Tokens, carrito y cierre de sesión |
| 📊 Reporte | 7 | Generación de reportes de ejecución |
| **TOTAL** | **176** | **Peticiones de la colección** |
 
### 📦 Recursos evaluados

La suite contempla ocho recursos principales:

1. **Brands:** gestión de marcas.
2. **Carts:** operaciones del carrito de compras.
3. **Categories:** categorías de productos.
4. **Favorites:** productos favoritos.
5. **Images:** recursos de imágenes.
6. **Invoices:** consultas de facturas.
7. **Products:** catálogo de productos.
8. **Users:** operaciones de usuarios.

---

Códigos que se verifican:
## 🌐 Validación de códigos HTTP

Las pruebas verifican diferentes respuestas del servidor.

| Código | Resultado esperado |
|:---:|---|
| 🟢 200 | Operación exitosa |
| 🟢 201 | Recurso creado correctamente |
| 🟢 204 | Operación exitosa sin contenido |
| 🟠 401 | Falta autenticación |
| 🟠 403 | Permisos insuficientes |
| 🔴 404 | Recurso no encontrado |
| 🔴 409 | Conflicto por datos duplicados |
| 🔴 422 | Datos inválidos o cuerpo vacío |

---

### 📋 Matriz de permisos esperados

| N.º | Endpoint | Método | Sin token | Usuario | Administrador |
|:---:|---|:---:|:---:|:---:|:---:|
| 1 | `/users/me` | GET | 401 | 200 | 200 |
| 2 | `/invoices` | GET | 401 | 200 | 200 |
| 3 | `/reports/total-sales-per-country` | GET | 401 | 403 | 200 |
| 4 | `/favorites` | GET | 401 | 200 | 200 |
| 5 | `/brands/id-inexistente-000` | DELETE | 401 | 403 | 404 |
| 6 | `/users/{idAdmin}` | GET | 401 | 404 | 200 |

Estas pruebas permiten comprobar que los endpoints respeten las restricciones de acceso definidas en el contrato.
---

## Seguridad
 
El repositorio es público: cualquiera puede leer lo que se suba. Por eso se sube la colección y una plantilla vacía del entorno, nunca los valores reales.
 
| Archivo | ¿Se sube? | Motivo |
|---|:---:|---|
| Colección | Sí | Usa `{{variables}}` en lugar de claves y tokens |
| `Toolshop.postman_environment.json` (plantilla, valores vacíos) | Sí | Muestra qué variables hay que crear |
| Entorno exportado con tus claves o tokens | **No** | Contiene los secretos reales |
| Capturas y reportes | Sí | Revisa que no muestren tokens ni claves |
 
**Variables que deben quedar vacías en el repositorio:** `testUser`, `testPass`, `adminUser`, `adminPass`, `tokenUser`, `tokenAdmin`, `tokenNuevo` y `tokenCierre`. Las claves y los tokens van como tipo *secret*.
 
