# Arquitectura del Sistema LogiTrack

## 📐 Visión General

LogiTrack implementa una **arquitectura en capas** basada en el patrón MVC (Model-View-Controller) con Spring Boot, siguiendo los principios de **separación de responsabilidades** y **bajo acoplamiento**.

```
┌─────────────────────────────────────────────────────────────┐
│                     CAPA DE PRESENTACIÓN                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   Swagger    │  │   Frontend   │  │  REST Client │       │
│  │     UI       │  │  HTML/CSS/JS │  │   (Mobile)   │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                            ↓ HTTP/REST
┌─────────────────────────────────────────────────────────────┐
│                    CAPA DE CONTROLADORES                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │     Auth     │  │    Bodega    │  │   Producto   │       │
│  │  Controller  │  │  Controller  │  │  Controller  │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│  ┌──────────────┐  ┌──────────────┐                         │
│  │  Movimiento  │  │  Auditoria   │                         │
│  │  Controller  │  │  Controller  │                         │
│  └──────────────┘  └──────────────┘                         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  CAPA DE SEGURIDAD (JWT)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  JwtFilter   │  │   JwtUtil    │  │   Security   │       │
│  │              │  │              │  │    Config    │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   CAPA DE SERVICIOS (LÓGICA)                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │     User     │  │    Bodega    │  │   Producto   │       │
│  │   Service    │  │   Service    │  │   Service    │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│  ┌──────────────┐  ┌──────────────┐                         │
│  │  Movimiento  │  │  Auditoria   │                         │
│  │   Service    │  │   Service    │                         │
│  └──────────────┘  └──────────────┘                         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│              CAPA DE ACCESO A DATOS (REPOSITORIOS)          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │     User     │  │    Bodega    │  │   Producto   │       │
│  │  Repository  │  │  Repository  │  │  Repository  │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  Movimiento  │  │  Inventario  │  │  Auditoria   │       │
│  │  Repository  │  │  Repository  │  │  Repository  │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                            ↓ JPA/Hibernate
┌─────────────────────────────────────────────────────────────┐
│                    CAPA DE PERSISTENCIA                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                    PostgreSQL                        │   │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐         │   │
│  │  │usuarios│ │bodegas │ │producto│ │inventa-│         │   │
│  │  │        │ │        │ │   s    │ │  rio   │         │   │
│  │  └────────┘ └────────┘ └────────┘ └────────┘         │   │
│  │  ┌────────┐ ┌────────┐ ┌────────┐                    │   │
│  │  │movimie-│ │movimie-│ │audito- │                    │   │
│  │  │  ntos  │ │nto_det │ │  ria   │                    │   │
│  │  └────────┘ └────────┘ └────────┘                    │   │
│  │                                                      │   │
│  │  ┌─────────────────────────────────────────────┐     │   │
│  │  │  TRIGGERS & FUNCIONES                       │     │   │
│  │  │  • auditoria_general()                      │     │   │
│  │  │  • procesar_movimiento()                    │     │   │
│  │  └─────────────────────────────────────────────┘     │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🏗️ Patrones de Diseño Implementados

### 1. **MVC (Model-View-Controller)**
- **Model**: Entidades JPA (`Usuario`, `Bodega`, `Producto`, etc.)
- **View**: Frontend HTML/CSS/JS + Swagger UI
- **Controller**: Controladores REST (`AuthController`, `BodegaController`, etc.)

### 2. **DTO (Data Transfer Object)**
- Separación entre entidades de dominio y objetos de transferencia
- Evita exponer estructura interna de la base de datos
- Ejemplos: `BodegaDTO`, `ProductoDTO`, `MovimientoDTO`

### 3. **Repository Pattern**
- Abstracción de acceso a datos mediante interfaces Spring Data JPA
- Desacoplamiento de lógica de negocio y persistencia

### 4. **Service Layer Pattern**
- Encapsula lógica de negocio compleja
- Transacciones manejadas con `@Transactional`
- Validaciones y transformaciones de datos

### 5. **Dependency Injection**
- Inyección de dependencias mediante Spring Framework
- Anotaciones `@Autowired` para gestión de beans

### 6. **Filter Chain Pattern**
- `JwtFilter` intercepta todas las peticiones
- Valida tokens JWT antes de llegar a los controladores

---

## 🔐 Flujo de Autenticación y Autorización

### Componentes de Seguridad

```
┌──────────────────────────────────────────────────────────┐
│                    Cliente HTTP                          │
└──────────────────────────────────────────────────────────┘
                         │
                         ↓ HTTP Request + Authorization Header
┌──────────────────────────────────────────────────────────┐
│                     JwtFilter                            │
│  1. Extrae token del header                              │
│  2. Valida firma con JwtUtil                             │
│  3. Extrae username y role                               │
│  4. Crea Authentication object                           │
│  5. Guarda en SecurityContextHolder                      │
└──────────────────────────────────────────────────────────┘
                         │
                         ↓
┌──────────────────────────────────────────────────────────┐
│               Spring Security FilterChain                │
│  • Verifica roles con @PreAuthorize                      │
│  • Permite acceso según configuración                    │
└──────────────────────────────────────────────────────────┘
                         │
                         ↓
┌──────────────────────────────────────────────────────────┐
│                    Controller                            │
│  • Procesa request                                       │
│  • Invoca service layer                                  │
└──────────────────────────────────────────────────────────┘
```

### Estructura del Token JWT

```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "admin",
    "role": "ADMIN",
    "exp": 1733162400
  },
  "signature": "..."
}
```

**Ejemplo de Token Completo:**
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiJhZG1pbiIsInJvbGUiOiJBRE1JTiIsImV4cCI6MTczMzE2MjQwMH0.
XYZ123...
```

### Matriz de Permisos

| Endpoint | ADMIN | EMPLEADO | Público |
|----------|-------|----------|---------|
| POST /api/auth/register | ✅ | ✅ | ✅ |
| POST /api/auth/login | ✅ | ✅ | ✅ |
| GET /api/bodegas | ✅ | ✅ | ❌ |
| POST /api/bodegas | ✅ | ❌ | ❌ |
| PUT /api/bodegas/{id} | ✅ | ❌ | ❌ |
| DELETE /api/bodegas/{id} | ✅ | ❌ | ❌ |
| GET /api/productos | ✅ | ✅ | ❌ |
| POST /api/productos | ✅ | ❌ | ❌ |
| POST /api/movimientos/entrada | ✅ | ✅ | ❌ |
| POST /api/movimientos/salida | ✅ | ✅ | ❌ |
| POST /api/movimientos/transferencia | ✅ | ✅ | ❌ |
| DELETE /api/movimientos/{id} | ✅ | ❌ | ❌ |
| GET /api/auditorias | ✅ | ❌ | ❌ |

---

## 📊 Flujo de Procesamiento de Movimientos

### Diagrama de Flujo: Entrada de Productos

```
┌─────────────────────────────────────────────────────────────┐
│  1. EMPLEADO envía POST /api/movimientos/entrada            │
│     {bodegaDestinoId: 1, productoId: 5, cantidad: 100}      │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  2. MovimientoController valida JWT y roles                 │
│     @PreAuthorize("hasRole('EMPLEADO')")                    │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  3. MovimientoService.registrarEntrada()                    │
│     • Valida cantidad > 0                                   │
│     • Busca Producto (findById)                             │
│     • Busca Bodega destino (findById)                       │
│     • Obtiene Usuario actual del SecurityContext            │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  4. Guarda Movimiento en BD                                 │
│     INSERT INTO movimientos (tipo='ENTRADA', usuario_id,    │
│                               bodega_destino_id, ...)       │
│     → Trigger auditoria_general() se ejecuta                │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  5. Guarda MovimientoDetalle en BD                          │
│     INSERT INTO movimientos_detalle (movimiento_id,         │
│                                      producto_id, cantidad) │
│     → Trigger procesar_movimiento() se ejecuta              │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  6. Trigger procesar_movimiento():                          │
│     • Detecta tipo = ENTRADA                                │
│     • INSERT/UPDATE inventario_bodega (stock += cantidad)   │
│     • UPDATE productos (stock_total += cantidad)            │
│     • INSERT auditoria_productos (histórico)                │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  7. Service actualiza inventario y producto manualmente     │
│     (complemento/validación adicional)                      │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  8. Retorna MovimientoDTO con status 201 Created            │
│     {id: 123, tipo: "ENTRADA", cantidad: 100, ...}          │
└─────────────────────────────────────────────────────────────┘
```

### Tipos de Movimiento

| Tipo | Bodega Origen | Bodega Destino | Efecto Stock Total |
|------|---------------|----------------|--------------------|
| **ENTRADA** | - | ✅ Requerido | ⬆️ Incrementa |
| **SALIDA** | ✅ Requerido | - | ⬇️ Decrementa |
| **TRANSFERENCIA** | ✅ Requerido | ✅ Requerido | ➡️ Se mantiene |

---

## 🗄️ Arquitectura de Base de Datos

### Estrategia de Auditoría Automática

LogiTrack implementa **auditoría a nivel de base de datos** mediante triggers PostgreSQL:

```sql
CREATE OR REPLACE FUNCTION auditoria_general() RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO auditoria(tipo_operacion, usuario_id, tabla, 
                        registro_id, valor_anterior, valor_nuevo)
  VALUES (TG_OP::text::tipo_operacion_enum,
          v_usuario_id,
          TG_TABLE_NAME,
          v_registro_id,
          row_to_json(OLD)::text,
          row_to_json(NEW)::text);
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

**Ventajas de este enfoque:**
1. ✅ **Auditoría completa**: Captura todos los cambios, incluso fuera de la aplicación
2. ✅ **Desacoplamiento**: No depende del código Java
3. ✅ **Rendimiento**: Ejecuta en el motor de BD
4. ✅ **Integridad**: No puede omitirse

### Gestión de Inventario

```
┌─────────────────────────────────────────────────────────────┐
│                     TABLA: productos                        │
│  • stock_total: Stock total en todas las bodegas            │
│  • Actualizado automáticamente por triggers                 │
└─────────────────────────────────────────────────────────────┘
                         │
                         │ 1:N
                         ↓
┌─────────────────────────────────────────────────────────────┐
│                  TABLA: inventario_bodega                   │
│  • stock: Cantidad en una bodega específica                 │
│  • UNIQUE(bodega_id, producto_id)                           │
│  • Suma de todos los stocks = productos.stock_total         │
└─────────────────────────────────────────────────────────────┘
```

**Integridad Referencial:**
- `CHECK(stock >= 0)`: No permite stock negativo
- `CHECK(capacidad > 0)`: Bodegas con capacidad positiva
- `CHECK(precio > 0)`: Productos con precio válido
- Constraints UNIQUE previenen duplicados

---

## 🔄 Ciclo de Vida de una Petición

### Ejemplo: Consultar Inventario de Bodega

```
[Cliente] → [JwtFilter] → [SecurityFilterChain] → [BodegaController]
              ↓
         Valida Token
              ↓
         Extrae Usuario
              ↓
         Verifica Rol                  ↓
                                 @PreAuthorize
                                       ↓
                                  BodegaService
                                       ↓
                          InventarioBodegaRepository
                                       ↓
                                   JPA/Hibernate
                                       ↓
                                   PostgreSQL
                                       ↓
                           SELECT con JOINs
                                       ↓
                          List<InventarioBodega>
                                       ↓
                          Conversión a DTOs
                                       ↓
                           ResponseEntity<List<InventarioDTO>>
                                       ↓
                           JSON Response 200 OK
```

---

## 🧩 Componentes Clave

### 1. **SecurityConfig**
- Configura Spring Security
- Define rutas públicas y protegidas
- Configura CORS
- Registra JwtFilter en la cadena de filtros

### 2. **JwtFilter**
- Intercepta todas las peticiones
- Extrae y valida token JWT
- Establece contexto de seguridad

### 3. **JwtUtil**
- Genera tokens JWT
- Valida firma y expiración
- Extrae claims (username, role)

### 4. **GlobalExceptionHandler**
- Manejo centralizado de excepciones
- Retorna respuestas JSON estructuradas
- Excepciones: `ResourceNotFoundException`, `ValidationException`

### 5. **Services**
- Lógica de negocio transaccional
- Validaciones previas a persistencia
- Transformación Entity ↔ DTO

### 6. **Repositories**
- Queries derivadas de nombres de métodos
- Queries personalizadas con `@Query`
- Soporte para JPQL

---

## 📈 Escalabilidad y Rendimiento

### Índices de Base de Datos

```sql
-- Optimización de búsquedas frecuentes
CREATE INDEX idx_productos_categoria ON productos(categoria);
CREATE INDEX idx_movimientos_fecha ON movimientos(fecha);
CREATE INDEX idx_auditoria_usuario_id ON auditoria(usuario_id);
CREATE INDEX idx_inv_bodega_producto ON inventario_bodega(bodega_id, producto_id);
```

### Transaccionalidad

```java
@Transactional(readOnly = true)  // Optimiza queries de solo lectura
public List<ProductoDTO> obtenerTodosLosProductos() { ... }

@Transactional  // Maneja rollback automático en caso de error
public ProductoDTO crearProducto(ProductoDTO dto) { ... }
```

### Lazy Loading

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "usuario_id")
private Usuario usuario;
```

- Reduce carga inicial de datos
- Previene N+1 queries con `JOIN FETCH` cuando sea necesario

---

## 🔒 Seguridad Adicional

### 1. **Hashing de Contraseñas**
```java
BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
String hashedPassword = encoder.encode("Admin123");
// $2a$10$XYZ... (hash irreversible)
```

### 2. **Validación de Entrada**
```java
@NotBlank(message = "El nombre es obligatorio")
@Size(min = 3, max = 50)
private String username;

@Positive(message = "La cantidad debe ser mayor a 0")
private Integer cantidad;
```

### 3. **CORS Configurado**
```java
c.setAllowedOrigins(List.of(
    "http://localhost:5501",
    "http://127.0.0.1:5500"
));
c.setAllowedMethods(List.of("GET","POST","PUT","DELETE"));
```

---

## 🚀 Mejoras Futuras Propuestas

1. **Cache**: Implementar Redis para consultas frecuentes
2. **Rate Limiting**: Limitar peticiones por IP/usuario
3. **Paginación**: Implementar `Pageable` en listados grandes
4. **WebSockets**: Notificaciones en tiempo real
5. **Testing**: Ampliar cobertura de tests unitarios e integración
6. **Docker**: Containerización de la aplicación
7. **CI/CD**: Pipeline automatizado con GitHub Actions
8. **Monitoring**: Integración con Spring Actuator + Prometheus

---

## 📚 Referencias

- [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Spring Security](https://spring.io/projects/spring-security)
- [JWT.io](https://jwt.io/)
- [PostgreSQL Triggers](https://www.postgresql.org/docs/current/triggers.html)