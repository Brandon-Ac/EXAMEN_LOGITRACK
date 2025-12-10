# LogiTrack - Sistema de Gestión de Inventario

## 📋 Descripción del Proyecto

LogiTrack es un sistema completo de gestión de inventario y logística desarrollado con Spring Boot 3.5.8 y Java 17. El sistema permite administrar bodegas, productos, movimientos de inventario (entradas, salidas y transferencias) con un sistema robusto de auditoría y autenticación JWT.

### Características Principales

- ✅ **Autenticación y Autorización JWT** con roles (ADMIN, EMPLEADO)
- ✅ **Gestión de Bodegas**: CRUD completo con asignación de encargados
- ✅ **Gestión de Productos**: Control de stock, categorías y precios
- ✅ **Movimientos de Inventario**:
    - Entradas de productos
    - Salidas de productos
    - Transferencias entre bodegas
- ✅ **Sistema de Auditoría**: Registro automático de todas las operaciones mediante triggers PostgreSQL
- ✅ **Control de Inventario por Bodega**: Seguimiento detallado del stock por ubicación
- ✅ **Validaciones Robustas**: Validación de stock, capacidades y permisos
- ✅ **Documentación Swagger/OpenAPI**: Interfaz interactiva para probar endpoints

---

## 🛠️ Tecnologías Utilizadas

### Backend
- **Spring Boot 3.5.8**
- **Java 17**
- **Spring Security** (JWT)
- **Spring Data JPA**
- **PostgreSQL 18**
- **Lombok**
- **JSON Web Tokens (JJWT 0.11.5)**
- **SpringDoc OpenAPI 2.8.14** (Swagger)

### Base de Datos
- **PostgreSQL** con triggers y funciones PL/pgSQL
- **Auditoría automática** mediante triggers de base de datos

---

## 📦 Instalación y Configuración

### Prerequisitos

```bash
# Java 17
java -version

# Maven 3.9+
mvn -version

# PostgreSQL 18
psql --version
```

### 1. Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/LogiTrack.git
cd LogiTrack
```

### 2. Configurar Base de Datos

Crear la base de datos en PostgreSQL:

```sql
CREATE DATABASE LogiTrack_DB;
```

Ejecutar los scripts en orden:

```bash
# Ejecutar schema.sql
psql -U postgres -d LogiTrack_DB -f database/schema.sql

# Ejecutar data.sql (triggers y funciones)
psql -U postgres -d LogiTrack_DB -f database/data.sql
```

### 3. Configurar application.properties

Editar `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/LogiTrack_DB
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8080
```

### 4. Compilar y Ejecutar

#### Opción 1: Con Maven Wrapper (recomendado)

```bash
# Windows
.\mvnw.cmd clean install
.\mvnw.cmd spring-boot:run

# Linux/Mac
./mvnw clean install
./mvnw spring-boot:run
```

#### Opción 2: Con Maven instalado

```bash
mvn clean install
mvn spring-boot:run
```

La aplicación estará disponible en: `http://localhost:8080`

---

## 📚 Documentación API (Swagger)

Una vez iniciada la aplicación, acceder a:

- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **API Docs (JSON)**: http://localhost:8080/v3/api-docs

---

## 🔐 Autenticación

### Registrar Usuario

```bash
POST http://localhost:8080/api/auth/register
Content-Type: application/json

{
  "username": "admin",
  "password": "Admin123",
  "role": "ADMIN",
  "correo": "admin@logitrack.com"
}
```

### Iniciar Sesión

```bash
POST http://localhost:8080/api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "Admin123"
}
```

**Respuesta:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "username": "admin",
  "role": "ADMIN"
}
```

### Usar el Token

Incluir en todas las peticiones protegidas:

```bash
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

---

## 📍 Endpoints Principales

### 🔑 Autenticación (`/api/auth`)

| Método | Endpoint | Descripción | Acceso |
|--------|----------|-------------|--------|
| POST | `/api/auth/register` | Registrar usuario | Público |
| POST | `/api/auth/login` | Iniciar sesión | Público |
| GET | `/api/auth/me` | Obtener usuario actual | Autenticado |

### 🏢 Bodegas (`/api/bodegas`)

| Método | Endpoint | Descripción | Rol Requerido |
|--------|----------|-------------|---------------|
| GET | `/api/bodegas` | Listar todas las bodegas | ADMIN/EMPLEADO |
| GET | `/api/bodegas/{id}` | Obtener bodega por ID | ADMIN/EMPLEADO |
| GET | `/api/bodegas/{id}/inventario` | Inventario de una bodega | ADMIN/EMPLEADO |
| GET | `/api/bodegas/buscar/nombre?nombre=` | Buscar por nombre | ADMIN/EMPLEADO |
| GET | `/api/bodegas/buscar/encargado/{usuarioId}` | Bodegas por encargado | ADMIN/EMPLEADO |
| GET | `/api/bodegas/buscar/ubicacion?ubicacion=` | Buscar por ubicación | ADMIN/EMPLEADO |
| GET | `/api/bodegas/estadistica/total` | Total de bodegas | ADMIN/EMPLEADO |
| POST | `/api/bodegas` | Crear bodega | ADMIN |
| PUT | `/api/bodegas/{id}` | Actualizar bodega | ADMIN |
| DELETE | `/api/bodegas/{id}` | Eliminar bodega | ADMIN |

### 📦 Productos (`/api/productos`)

| Método | Endpoint | Descripción | Rol Requerido |
|--------|----------|-------------|---------------|
| GET | `/api/productos` | Listar todos los productos | ADMIN/EMPLEADO |
| GET | `/api/productos/{id}` | Obtener producto por ID | ADMIN/EMPLEADO |
| GET | `/api/productos/{id}/inventario` | Inventario de un producto | ADMIN/EMPLEADO |
| GET | `/api/productos/categoria/{categoria}` | Productos por categoría | ADMIN/EMPLEADO |
| GET | `/api/productos/stock/bajo?stockMinimo=10` | Productos con bajo stock | ADMIN/EMPLEADO |
| GET | `/api/productos/stock/cero` | Productos sin stock | ADMIN/EMPLEADO |
| GET | `/api/productos/estadistica/total` | Total de productos | ADMIN/EMPLEADO |
| POST | `/api/productos` | Crear producto | ADMIN |
| PUT | `/api/productos/{id}` | Actualizar producto | ADMIN |
| DELETE | `/api/productos/{id}` | Eliminar producto | ADMIN |

### 🔄 Movimientos (`/api/movimientos`)

| Método | Endpoint | Descripción | Rol Requerido |
|--------|----------|-------------|---------------|
| GET | `/api/movimientos` | Listar todos los movimientos | ADMIN/EMPLEADO |
| GET | `/api/movimientos/{id}` | Obtener movimiento por ID | ADMIN/EMPLEADO |
| GET | `/api/movimientos/producto/{productoId}` | Movimientos de un producto | ADMIN/EMPLEADO |
| GET | `/api/movimientos/tipo/{tipo}` | Movimientos por tipo | ADMIN/EMPLEADO |
| GET | `/api/movimientos/fecha?inicio=&fin=` | Movimientos en rango | ADMIN/EMPLEADO |
| GET | `/api/movimientos/estadistica/total` | Total de movimientos | ADMIN/EMPLEADO |
| POST | `/api/movimientos/entrada` | Registrar entrada | EMPLEADO |
| POST | `/api/movimientos/salida` | Registrar salida | EMPLEADO |
| POST | `/api/movimientos/transferencia` | Registrar transferencia | EMPLEADO |
| DELETE | `/api/movimientos/{id}` | Eliminar movimiento | ADMIN |

### 📋 Auditoría (`/api/auditorias`)

| Método | Endpoint | Descripción | Rol Requerido |
|--------|----------|-------------|---------------|
| GET | `/api/auditorias` | Listar todos los registros | ADMIN |
| GET | `/api/auditorias/{id}` | Obtener registro por ID | ADMIN |
| GET | `/api/auditorias/usuario/{usuarioId}` | Registros por usuario | ADMIN |
| GET | `/api/auditorias/tipo/{tipo}` | Registros por tipo operación | ADMIN |
| GET | `/api/auditorias/entidad/{tabla}` | Registros por tabla | ADMIN |
| GET | `/api/auditorias/fecha?inicio=&fin=` | Registros en rango | ADMIN |
| GET | `/api/auditorias/estadistica/total` | Total de registros | ADMIN |

---

## 📝 Ejemplos de Uso

### Ejemplo 1: Flujo Completo de Entrada de Productos

#### Paso 1: Registrar y Autenticar

```bash
# Registrar usuario ADMIN
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "Admin123",
    "role": "ADMIN",
    "correo": "admin@logitrack.com"
  }'

# Obtener token
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "Admin123"
  }'

# Respuesta:
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsInJvbGUiOiJBRE1JTiIsImV4cCI6MTczMzE2MjQwMH0...",
  "username": "admin",
  "role": "ADMIN"
}
```

#### Paso 2: Crear Bodega

```bash
curl -X POST http://localhost:8080/api/bodegas \
  -H "Authorization: Bearer TU_TOKEN_AQUI" \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Bodega Principal",
    "ubicacion": "Bucaramanga Centro",
    "capacidad": 1000
  }'

# Respuesta:
{
  "id": 1,
  "nombre": "Bodega Principal",
  "ubicacion": "Bucaramanga Centro",
  "capacidad": 1000,
  "encargadoId": null
}
```

#### Paso 3: Crear Producto

```bash
curl -X POST http://localhost:8080/api/productos \
  -H "Authorization: Bearer TU_TOKEN_AQUI" \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Tornillo M4",
    "categoria": "Ferretería",
    "stock": 0,
    "precio": 0.50,
    "descripcion": "Tornillo de acero inoxidable M4"
  }'

# Respuesta:
{
  "id": 1,
  "nombre": "Tornillo M4",
  "categoria": "Ferretería",
  "stock": 0,
  "precio": 0.50,
  "descripcion": "Tornillo de acero inoxidable M4"
}
```

#### Paso 4: Registrar Usuario Empleado

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "empleado1",
    "password": "Emp123",
    "role": "EMPLEADO",
    "correo": "empleado1@logitrack.com"
  }'

# Login como empleado
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "empleado1",
    "password": "Emp123"
  }'
```

#### Paso 5: Registrar Entrada de Productos

```bash
curl -X POST http://localhost:8080/api/movimientos/entrada \
  -H "Authorization: Bearer TOKEN_EMPLEADO" \
  -H "Content-Type: application/json" \
  -d '{
    "bodegaDestinoId": 1,
    "productoId": 1,
    "cantidad": 500,
    "observaciones": "Compra inicial de inventario"
  }'

# Respuesta:
{
  "id": 1,
  "tipo": "ENTRADA",
  "bodegaOrigenId": null,
  "bodegaDestinoId": 1,
  "productoId": 1,
  "cantidad": 500,
  "observaciones": "Compra inicial de inventario"
}
```

#### Paso 6: Verificar Inventario

```bash
# Ver inventario de la bodega
curl -X GET http://localhost:8080/api/bodegas/1/inventario \
  -H "Authorization: Bearer TOKEN_EMPLEADO"

# Respuesta:
[
  {
    "id": 1,
    "bodegaId": 1,
    "bodegaNombre": "Bodega Principal",
    "productoId": 1,
    "productoNombre": "Tornillo M4",
    "stock": 500,
    "actualizadoEn": "2025-12-02T10:30:00"
  }
]
```

#### Paso 7: Revisar Auditoría (solo ADMIN)

```bash
curl -X GET http://localhost:8080/api/auditorias \
  -H "Authorization: Bearer TOKEN_ADMIN"

# Respuesta incluye todos los cambios:
[
  {
    "id": 1,
    "tipoOperacion": "INSERT",
    "usuarioId": 1,
    "usuarioNombre": "admin",
    "tabla": "bodegas",
    "registroId": 1,
    "valorAnterior": null,
    "valorNuevo": "{\"id\":1,\"nombre\":\"Bodega Principal\",...}",
    "fecha": "2025-12-02T10:25:00"
  },
  {
    "id": 2,
    "tipoOperacion": "INSERT",
    "usuarioId": 1,
    "usuarioNombre": "admin",
    "tabla": "productos",
    "registroId": 1,
    "valorAnterior": null,
    "valorNuevo": "{\"id\":1,\"nombre\":\"Tornillo M4\",...}",
    "fecha": "2025-12-02T10:26:00"
  }
]
```

### Ejemplo 2: Transferencia entre Bodegas

```bash
# 1. Crear segunda bodega
curl -X POST http://localhost:8080/api/bodegas \
  -H "Authorization: Bearer TOKEN_ADMIN" \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Bodega Norte",
    "ubicacion": "Bucaramanga Norte",
    "capacidad": 500
  }'

# 2. Registrar transferencia (como empleado)
curl -X POST http://localhost:8080/api/movimientos/transferencia \
  -H "Authorization: Bearer TOKEN_EMPLEADO" \
  -H "Content-Type: application/json" \
  -d '{
    "tipo": "TRANSFERENCIA",
    "bodegaOrigenId": 1,
    "bodegaDestinoId": 2,
    "productoId": 1,
    "cantidad": 100,
    "observaciones": "Redistribución de inventario"
  }'

# 3. Verificar inventario en ambas bodegas
curl -X GET http://localhost:8080/api/bodegas/1/inventario \
  -H "Authorization: Bearer TOKEN_EMPLEADO"

curl -X GET http://localhost:8080/api/bodegas/2/inventario \
  -H "Authorization: Bearer TOKEN_EMPLEADO"
```

### Ejemplo 3: PowerShell Script Completo

```powershell
# Script de prueba completo en PowerShell

# 1. Registrar ADMIN
$regResp = curl.exe -s -X POST http://localhost:8080/api/auth/register `
  -H "Content-Type: application/json" `
  -d '{"username":"admin","password":"Admin123","role":"ADMIN","correo":"admin@logitrack.com"}'

# 2. Login y extraer token
$loginResp = curl.exe -s -X POST http://localhost:8080/api/auth/login `
  -H "Content-Type: application/json" `
  -d '{"username":"admin","password":"Admin123"}'

$tokenObj = ConvertFrom-Json $loginResp
$token = $tokenObj.token
Write-Host "Token obtenido: $token"

# 3. Crear bodega
$bodegaResp = curl.exe -s -X POST http://localhost:8080/api/bodegas `
  -H "Authorization: Bearer $token" `
  -H "Content-Type: application/json" `
  -d '{"nombre":"Bodega Test","ubicacion":"Bucaramanga","capacidad":1000}'

$bodega = ConvertFrom-Json $bodegaResp
Write-Host "Bodega creada con ID: $($bodega.id)"

# 4. Crear producto
$productoResp = curl.exe -s -X POST http://localhost:8080/api/productos `
  -H "Authorization: Bearer $token" `
  -H "Content-Type: application/json" `
  -d '{"nombre":"Producto Test","categoria":"Test","stock":0,"precio":10.50}'

$producto = ConvertFrom-Json $productoResp
Write-Host "Producto creado con ID: $($producto.id)"

# 5. Registrar empleado
curl.exe -X POST http://localhost:8080/api/auth/register `
  -H "Content-Type: application/json" `
  -d '{"username":"emp1","password":"Emp123","role":"EMPLEADO","correo":"emp1@test.com"}'

# 6. Login empleado
$empLoginResp = curl.exe -s -X POST http://localhost:8080/api/auth/login `
  -H "Content-Type: application/json" `
  -d '{"username":"emp1","password":"Emp123"}'

$empToken = (ConvertFrom-Json $empLoginResp).token

# 7. Registrar entrada
$entradaResp = curl.exe -s -X POST http://localhost:8080/api/movimientos/entrada `
  -H "Authorization: Bearer $empToken" `
  -H "Content-Type: application/json" `
  -d "{`"bodegaDestinoId`":$($bodega.id),`"productoId`":$($producto.id),`"cantidad`":200}"

Write-Host "Entrada registrada: $entradaResp"

# 8. Verificar inventario
$inventarioResp = curl.exe -s -X GET "http://localhost:8080/api/bodegas/$($bodega.id)/inventario" `
  -H "Authorization: Bearer $empToken"

Write-Host "Inventario: $inventarioResp"

# 9. Ver auditoría (como admin)
$auditoriaResp = curl.exe -s -X GET http://localhost:8080/api/auditorias `
  -H "Authorization: Bearer $token"

Write-Host "Registros de auditoría:"
Write-Host $auditoriaResp
```

---

## 🎨 Frontend de Ejemplo

El proyecto incluye una carpeta `frontend/` con una interfaz web simple que consume los endpoints. Ver [frontend/README.md](frontend/README.md) para más detalles.

---

## 🗄️ Estructura del Proyecto

```
LogiTrack/
├── src/
│   ├── main/
│   │   ├── java/com/proyecto/LogiTrack/
│   │   │   ├── config/          # Configuración de seguridad y JWT
│   │   │   ├── controller/      # Controladores REST
│   │   │   ├── dto/             # Data Transfer Objects
│   │   │   ├── entity/          # Entidades JPA
│   │   │   ├── exception/       # Manejo de excepciones
│   │   │   ├── model/           # Modelos de dominio
│   │   │   ├── repository/      # Repositorios JPA
│   │   │   └── service/         # Lógica de negocio
│   │   └── resources/
│   │       └── application.properties
│   └── test/                    # Tests unitarios
├── database/
│   ├── schema.sql              # Esquema de base de datos
│   └── data.sql                # Triggers y funciones
├── frontend/                   # Interfaz web (HTML/CSS/JS)
├── docs/                       # Documentación adicional
├── pom.xml                     # Configuración Maven
└── README.md                   # Este archivo
```

---

## 🔒 Seguridad

### Roles y Permisos

| Rol | Permisos |
|-----|----------|
| **ADMIN** | Acceso completo: crear/editar/eliminar bodegas y productos, ver auditoría |
| **EMPLEADO** | Registrar movimientos (entradas, salidas, transferencias), consultar inventario |

### JWT Token

- **Algoritmo**: HS256
- **Tiempo de expiración**: 1 hora
- **Claims**: `subject` (username), `role` (rol del usuario)

---

## 📊 Base de Datos

### Tablas Principales

- `usuarios`: Usuarios del sistema
- `bodegas`: Almacenes físicos
- `productos`: Catálogo de productos
- `inventario_bodega`: Stock por bodega
- `movimientos`: Registro de movimientos
- `movimientos_detalle`: Detalle de productos en cada movimiento
- `auditoria`: Registro automático de cambios
- `auditoria_productos`: Histórico de movimientos de productos

### Triggers Automáticos

El sistema utiliza triggers PostgreSQL para:
- Auditar cambios en `usuarios`, `bodegas` y `productos`
- Procesar movimientos y actualizar inventarios automáticamente
- Mantener histórico completo de operaciones

---

## 🧪 Testing

### Ejecutar Tests

```bash
mvn test
```

### Tests Manuales con Swagger

1. Iniciar la aplicación
2. Ir a http://localhost:8080/swagger-ui.html
3. Probar endpoints directamente desde la interfaz
4. Usar el botón "Authorize" para incluir el token JWT

---

## 🐛 Solución de Problemas

### Error: "Bodega no encontrada"

Verificar que el ID de la bodega existe:
```bash
curl -X GET http://localhost:8080/api/bodegas \
  -H "Authorization: Bearer TOKEN"
```

### Error: "Stock insuficiente"

Al registrar salidas o transferencias, verificar el inventario disponible:
```bash
curl -X GET http://localhost:8080/api/bodegas/{id}/inventario \
  -H "Authorization: Bearer TOKEN"
```

### Error: "Token inválido o expirado"

Los tokens JWT expiran en 1 hora. Obtener un nuevo token:
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"tu_usuario","password":"tu_password"}'
```

### Error de Conexión a Base de Datos

Verificar:
1. PostgreSQL está corriendo: `sudo service postgresql status`
2. Base de datos existe: `psql -l | grep LogiTrack_DB`
3. Credenciales en `application.properties` son correctas

---

## 📖 Documentación Adicional

- [TESTING.md](TESTING.md): Guía detallada de pruebas
- [API.md](docs/API.md): Documentación completa de endpoints
- [ARCHITECTURE.md](docs/ARCHITECTURE.md): Arquitectura del sistema
- [DATABASE.md](docs/DATABASE.md): Esquema de base de datos

---

## 🤝 Contribución

1. Fork el proyecto
2. Crear una rama: `git checkout -b feature/nueva-funcionalidad`
3. Commit cambios: `git commit -m 'Agregar nueva funcionalidad'`
4. Push a la rama: `git push origin feature/nueva-funcionalidad`
5. Abrir un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver [LICENSE](LICENSE) para más detalles.

---

## 👥 Autores

- **Desarrollador Principal** 
- Jhonier Quintero
- Salma Medina
- Jorman Estepa
- Brando Acevedo
- Juan Camilo Guerrero
- Andres Soto

---

## 📞 Contacto

- GitHub: [Jhonier Quintero](https://github.com/JhonierQuintero)
- GitHub: [Brandon Acevedo](https://github.com/Brandon-Ac)
- GitHub: [Jorman Estepa](https://github.com/ColverDev07)
- GitHub: [Salma Medina](https://github.com/Salma-Medina)
- GitHub: [Juan Camilo](https://github.com/Juancamiloguerreroc)
- GitHub: [Felipe Soto](https://github.com/FELIPE-a11)

---