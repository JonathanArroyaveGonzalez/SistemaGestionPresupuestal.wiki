# Documentación Técnica — SAPFIAI
[![Build, publish and deploy to MonsterASP.NET](https://github.com/JonathanArroyaveGonzalez/SistemaGestionPresupuestal/actions/workflows/cd.yml/badge.svg)](https://github.com/JonathanArroyaveGonzalez/SistemaGestionPresupuestal/actions/workflows/cd.yml)
## Stack

- .NET 10 / ASP.NET Core 10
- Entity Framework Core 10 + SQL Server
- ASP.NET Core Identity (solo usuarios, sin roles de Identity)
- JWT Bearer + Refresh Tokens
- CQRS con MediatR
- Validación con FluentValidation
- Permit.io RBAC (Cloud PDP)
- Scalar (documentación OpenAPI interactiva)
- NUnit + FluentAssertions + Moq + Testcontainers

---

## Arquitectura: Clean Architecture en 4 capas

```
Domain  ←  Application  ←  Infrastructure
                ↑
              Web
```

Las dependencias apuntan siempre hacia adentro. `Domain` no depende de nadie. `Application` solo conoce `Domain`. `Infrastructure` y `Web` implementan los contratos definidos en `Application`.

---

## Capa Domain (`src/Domain`)

Núcleo del sistema. Sin dependencias externas.

### Entidades base

- `BaseEntity` — Id entero, colección de domain events (`AddDomainEvent`, `ClearDomainEvents`). Los eventos se despachan vía `DispatchDomainEventsInterceptor` al hacer `SaveChanges`.
- `BaseAuditableEntity : BaseEntity` — agrega `Created`, `CreatedBy`, `LastModified`, `LastModifiedBy`. El interceptor `AuditableEntityInterceptor` los rellena automáticamente con el usuario del `IUser` actual.

### Entidades de dominio

- `AuditLog` — constructor privado, factory method `AuditLog.Create(...)`. Campos: `UserId`, `Action`, `IpAddress`, `UserAgent`, `Timestamp`, `Details`, `Status`, `ErrorMessage`, `ResourceId`, `ResourceType`.
- `RefreshToken` — token de renovación JWT persistido en base de datos.

### Constantes de dominio

`PermitConstants` centraliza todo el modelo RBAC:

```csharp
// Recursos
PermitConstants.Resources.ManageUsers       // "manage_users"
PermitConstants.Resources.PermitManagement  // "permit_management"

// Acciones
PermitConstants.Actions.Create / Read / Update / Delete / List
PermitConstants.Actions.AssignRole / RemoveRole / AssignPermission / RemovePermission

// Roles
PermitConstants.Roles.Admin / Manager / User

// Tenants
PermitConstants.Tenants.Default  // "default"

// Arrays de acciones por recurso
PermitConstants.ManageUsersActions[]       // todas las acciones de manage_users
PermitConstants.PermitManagementActions[]  // read, create, assign_permission, assign_role, remove_role
```

Regla: cualquier nuevo recurso o acción se define aquí primero.

---

## Capa Application (`src/Application`)

Casos de uso, contratos (interfaces) y pipeline de MediatR. Sin referencias a EF Core, Identity ni ningún framework de infraestructura.

### CQRS con MediatR

Cada operación es un `IRequest<TResponse>` (Command o Query) con su handler `IRequestHandler<TRequest, TResponse>` en el mismo directorio.

Estructura de un caso de uso:

```
Application/Users/Commands/Login/
    LoginCommand.cs          ← record IRequest<LoginResponse> + validator + response
    LoginCommandHandler.cs   ← IRequestHandler<LoginCommand, LoginResponse>
```

El Command y su Validator viven en el mismo archivo. El Handler en archivo separado.

### Pipeline de MediatR (orden de ejecución)

Registrado en `Application/DependencyInjection.cs`:

1. `UnhandledExceptionBehaviour` — captura cualquier excepción no controlada y la loguea con el nombre del request.
2. `AuthorizationBehaviour` — verifica que el usuario esté autenticado si el Command tiene `[Authorize]`. Roles y políticas de Identity están deshabilitados; la autorización granular la maneja Permit.io a nivel de endpoint.
3. `ValidationBehaviour` — ejecuta todos los `IValidator<TRequest>` registrados. Si hay fallos lanza `ValidationException` con el diccionario de errores por campo.
4. `PerformanceBehaviour` — mide tiempo de ejecución. Loguea `LogWarning` si supera 500ms.

Adicionalmente `LoggingBehaviour` implementa `IRequestPreProcessor<TRequest>` y se ejecuta antes del pipeline: loguea nombre del request, userId y userName.

### Interfaces (contratos)

Todas en `Application/Common/Interfaces/`. La capa Application nunca referencia implementaciones concretas.

| Interfaz | Propósito |
|---|---|
| `IUser` | `string? Id` — usuario autenticado actual |
| `IApplicationDbContext` | Acceso a `DbSet<AuditLog>`, `DbSet<RefreshToken>` |
| `IIdentityService` | CRUD de usuarios en ASP.NET Core Identity |
| `IPermitAuthorizationService` | `IsAllowedAsync(userId, action, resource)` |
| `IPermitProvisioningService` | Bootstrap y gestión del modelo RBAC en Permit.io |
| `IJwtTokenGenerator` | Generación de JWT |
| `IRefreshTokenService` | Generación y validación de refresh tokens |
| `IAccountLockService` | Bloqueo por intentos fallidos |
| `ITwoFactorService` | Generación y validación de códigos OTP |
| `IAuditLogService` | Persistencia de audit logs |
| `IEmailService` | Envío de emails (Brevo) |
| `IAuthenticationOperations` | Verificación de credenciales, obtención de usuario |

### Modelos compartidos

- `Result` / `Result<TValue>` — resultado tipado con `IsSuccess`, `Error`. Nunca lanza excepciones para errores de negocio esperados.
- `Error` — record con código y descripción.
- `PermitRoleDto(Key, Name, Permissions)` / `PermitResourceDto(Key, Name, Actions)` — DTOs de lectura de Permit.io.
- `PermitUserSyncRequest` — datos para sincronizar un usuario con Permit.io.

### Atributo `[Authorize]`

`AuthorizeAttribute` en `Application/Common/Security/` marca Commands que requieren usuario autenticado. `AuthorizationBehaviour` lo lee por reflexión. No soporta roles ni políticas — eso es responsabilidad de Permit.io.

---

## Capa Infrastructure (`src/Infrastructure`)

Implementa todos los contratos de Application. Referencia EF Core, Identity, JWT, Permit SDK, etc.

### Persistencia — `ApplicationDbContext`

Hereda de `IdentityUserContext<ApplicationUser>` (Identity sin roles). Expone:
- `DbSet<AuditLog>`
- `DbSet<RefreshToken>`

Las configuraciones de EF están en `Data/Configurations/` usando `IEntityTypeConfiguration<T>`.

Dos interceptores registrados como `ISaveChangesInterceptor`:
- `AuditableEntityInterceptor` — rellena `Created/LastModified` en entidades que heredan `BaseAuditableEntity`.
- `DispatchDomainEventsInterceptor` — despacha domain events acumulados en `BaseEntity` después de `SaveChanges`.

### Identity — `ApplicationUser`

Extiende `IdentityUser` con `LastLoginDate`, `LastLoginIp` y navegación a `AuditLogs`. No se usan roles de Identity; el RBAC lo gestiona Permit.io.

### Bootstrap de base de datos — `ApplicationDbContextInitialiser`

Se ejecuta al arrancar en `Program.cs`:

1. `InitialiseAsync()` — aplica migraciones pendientes.
2. `SeedAsync()` → `TrySeedAsync()`:
   - Crea el usuario admin si no existe.
   - Llama `EnsureAuthorizationModelAsync()` — crea recursos y roles en Permit.io si no existen.
   - Sincroniza el admin con Permit.io (`SyncUserAsync`).
   - Asigna rol `admin` al admin (`AssignRoleAsync`).

Si `SkipPermitBootstrap=true` en configuración, omite todo lo de Permit.io.

### Servicios de infraestructura

| Servicio | Lifetime | Descripción |
|---|---|---|
| `PermitAuthorizationService` | Singleton | Verifica permisos vía Cloud PDP. Dos `HttpClient`: `_http` → `api.permit.io`, `_pdp` → `cloudpdp.api.permit.io`. |
| `PermitProvisioningService` | Scoped | Bootstrap y gestión del modelo RBAC. SDK para escrituras, `GetSchemaAsync<T>` para lecturas. |
| `JwtTokenGenerator` | Scoped | Genera JWT con claims `sub`, `email`, `jti` y `2fa_pending`. |
| `RefreshTokenService` | Scoped | Genera, valida y revoca refresh tokens persistidos en SQL. |
| `AccountLockService` | Scoped | Bloqueo temporal por intentos fallidos de login. |
| `TwoFactorService` | Scoped | Genera código OTP de 6 dígitos, lo envía por email y lo valida. |
| `AuditLogService` | Scoped | Persiste `AuditLog` en SQL vía `IApplicationDbContext`. |
| `AuthenticationOperations` | Scoped | Verifica credenciales con `UserManager`, obtiene usuario, actualiza último login. |
| `IdentityService` | Transient | CRUD de `ApplicationUser` vía `UserManager`. |
| `BrevoEmailService` | HttpClient | Envío de emails transaccionales vía API de Brevo. |

### Registro de dependencias — `Infrastructure/DependencyInjection.cs`

```csharp
// Permit.io — singleton porque HttpClient y SDK son costosos de construir
services.AddSingleton<PermitAuthorizationService>();
services.AddSingleton<IPermitAuthorizationService>(sp =>
    sp.GetRequiredService<PermitAuthorizationService>());
services.AddScoped<IPermitProvisioningService, PermitProvisioningService>();
```

---

## Capa Web (`src/Web`)

Host de la API. Endpoints Minimal API, middleware, OpenAPI, CORS, configuración de arranque.

### `Program.cs` — secuencia de arranque

1. Carga `.env` desde rutas candidatas.
  - Si una variable ya existe en el host, se respeta.
  - **Excepción intencional**: `ASPNETCORE_ENVIRONMENT` sí puede ser sobreescrita por `.env` para que el archivo sea la fuente de verdad del entorno en local.
2. `builder.Configuration.AddEnvironmentVariables()` — hace disponibles las variables de entorno como configuración.
3. `AddApplicationServices()` / `AddInfrastructureServices()` / `AddWebServices()` — registra las tres capas.
4. Inicializa base de datos y seed (migraciones + Permit.io bootstrap).
5. Expone documentación: `MapOpenApi()` + `MapScalarApiReference(...)`.
6. Configura middleware en orden: `DeveloperExceptionPage/Hsts` → `HttpsRedirection` (solo Development) → `StaticFiles` → `Cors` → `RateLimiter` → `Authentication` → `Authorization` → `PermitAuthorizationMiddleware` → `ExceptionHandler`.
7. Mapea endpoints con `MapEndpoints()`.

### Sistema de endpoints — `EndpointGroupBase`

Cada grupo de endpoints hereda `EndpointGroupBase` e implementa `Map(WebApplication app)`.

`WebApplicationExtensions.MapEndpoints()` descubre por reflexión todas las subclases de `EndpointGroupBase` en el assembly y llama `Map` en cada una. No hay registro manual.

`WebApplicationExtensions.MapGroup()` genera automáticamente el prefijo `/api/{NombreClase}` y el tag de OpenAPI:

```
Authentication    → /api/Authentication
ManageUsers       → /api/ManageUsers
PermitManagement  → /api/PermitManagement
```

### Autorización en endpoints — `RequirePermit`

Extension method `PermitEndpointConventionBuilderExtensions.RequirePermit(resource, action)` agrega `PermitRequirementMetadata` al metadata del endpoint:

```csharp
group.MapGet("/roles", GetRoles)
    .RequirePermit(PermitConstants.Resources.PermitManagement, PermitConstants.Actions.Read);
```

`PermitRequirementMetadata` es un record simple:

```csharp
public sealed record PermitRequirementMetadata(string Resource, string Action);
```

### `PermitAuthorizationMiddleware`

Se ejecuta después de `UseAuthentication` y `UseAuthorization`. Para cada request:

1. Si el endpoint tiene `[AllowAnonymous]` → pasa sin verificar.
2. Si el endpoint no tiene `PermitRequirementMetadata` → pasa sin verificar.
3. Si el usuario no está autenticado → 401.
4. Extrae `userId` del claim `ClaimTypes.NameIdentifier` o `sub`.
5. Llama `IPermitAuthorizationService.IsAllowedAsync(userId, action, resource)`.
6. Si deniega → 403 con JSON `{ error, message }`.
7. Si permite → continúa al handler.

### Manejo de excepciones — `CustomExceptionHandler`

Implementa `IExceptionHandler`. Mapea excepciones de dominio a HTTP:

| Excepción | HTTP |
|---|---|
| `ValidationException` | 400 con `ValidationProblemDetails` (errores por campo) |
| `NotFoundException` | 404 |
| `UnauthorizedAccessException` | 401 |
| `ForbiddenAccessException` | 403 |

### OpenAPI / Scalar

- `AddOpenApi()` usa dos transformadores:
  - **Document transformer**: define metadata (`Title`, `Version`, `Description`) y registra el esquema de seguridad `Bearer` (tipo HTTP, formato JWT).
  - **Operation transformer**: inspecciona metadata de cada endpoint y agrega `security: [Bearer]` cuando existe `[Authorize]`.
- `MapOpenApi()` publica el documento OpenAPI para consumo de Scalar y de clientes externos.
- `MapScalarApiReference(...)` publica la UI interactiva de Scalar:
  - `Title = "SAPFIAI API"`
  - `Theme = ScalarTheme.Purple`
  - `DefaultHttpClient = CSharp/HttpClient` para snippets de ejemplo.
- La raíz `/` redirige a `/scalar/v1`.

#### Cómo funciona Scalar en este proyecto

1. Scalar no "descubre" endpoints por su cuenta; lee el JSON generado por OpenAPI.
2. Los metadatos de Minimal API (`WithSummary`, `WithDescription`, `Produces`, `RequireAuthorization`) terminan reflejados en el documento.
3. Si un endpoint tiene `[Authorize]`, Scalar lo muestra con candado y permite enviar `Bearer token` desde la propia UI.
4. El check de permisos de Permit.io **no** ocurre en Scalar; ocurre en runtime cuando el request pasa por `PermitAuthorizationMiddleware`.
5. Por eso un endpoint puede verse en Scalar pero responder `403` si el usuario autenticado no tiene permiso en Permit.

#### Recomendaciones prácticas de uso

- Usar Scalar para validar contrato HTTP (rutas, body, códigos), no para validar RBAC.
- Probar siempre con al menos dos usuarios:
  - uno con rol `admin` (debe pasar),
  - uno sin permiso (debe recibir `403`).
- Documentar en `WithDescription(...)` los constraints funcionales (por ejemplo límites de rate limiting o reglas de negocio) para que aparezcan en Scalar.

### Configuración por entorno

| Archivo | Uso |
|---|---|
| `appsettings.json` | Base — JWT, connection string, configuración Permit.io |
| `appsettings.Development.json` | Overrides para desarrollo local |
| `appsettings.Production.json` | Overrides para producción |
| `.env` | Secretos y selección de entorno — nunca en control de versiones. Cargado antes del builder. |

Variables de entorno relevantes (formato `SECCION__CLAVE` → `Seccion:Clave`):

```
PERMITIO__ENVIRONMENTKEY                  → Permit.io API key
PERMITIO__ENVIRONMENTID                   → "production" o "development"
PERMITIO__PROJECTID                       → slug del proyecto en Permit.io
JWT__KEY                                  → clave secreta JWT
ConnectionStrings__DefaultConnection      → cadena de conexión SQL Server
ASPNETCORE_ENVIRONMENT                    → entorno de ejecución
```

---

## Permit.io — Funcionamiento completo

### Modelo RBAC

```
Recurso: manage_users
  Acciones: create, read, update, delete, list,
            assign_role, remove_role, assign_permission, remove_permission

Recurso: permit_management
  Acciones: read, create, assign_permission, assign_role, remove_role

Roles:
  admin   → todos los permisos de manage_users + todos los de permit_management
  manager → manage_users:read, manage_users:list
  user    → sin permisos

Tenant: default
```

### Bootstrap automático al arrancar

`PermitProvisioningService.EnsureAuthorizationModelAsync()` ejecuta en orden:

1. `EnsureTenantAsync` — crea el tenant `default` si no existe.
2. `EnsureResourceAsync("manage_users", ...)` — crea el recurso si no existe (idempotente).
3. `EnsureResourceAsync("permit_management", ...)` — ídem.
4. Para cada rol (`admin`, `manager`, `user`): `EnsureRoleAsync` + `EnsureRolePermissionsAsync` — crea el rol si no existe y sincroniza sus permisos.

Después del bootstrap, el admin se sincroniza con `SyncUserAsync` y se le asigna el rol `admin` con `AssignRoleAsync`.

Para agregar un nuevo recurso al bootstrap:

1. Declarar la constante en `PermitConstants.Resources`.
2. Declarar el array de acciones en `PermitConstants` (ej: `NuevoRecursoActions[]`).
3. Agregar los permisos al rol correspondiente en `PermitProvisioningService.RolePermissions`.
4. Agregar `EnsureResourceAsync(...)` en `EnsureAuthorizationModelAsync`.

### Verificación de permisos — `IsAllowedAsync`

Llama directamente al Cloud PDP de Permit.io vía REST (no usa el SDK Enforcer para evitar problemas de caché DNS):

```
POST https://cloudpdp.api.permit.io/allowed
Authorization: Bearer {api_key}

{
  "user": { "key": "userId" },
  "action": "read",
  "resource": { "type": "permit_management", "tenant": "default" }
}

Respuesta: { "allow": true }
```

Tiene retry con backoff exponencial (3 reintentos, backoff inicial 250ms) para errores transitorios de red (`HttpRequestException`, `SocketException`).

El `HttpClient _pdp` usa `SocketsHttpHandler` con `PooledConnectionLifetime = 1 minuto` para forzar re-resolución DNS periódica y evitar que una falla DNS quede cacheada indefinidamente.

### Latencia de propagación

Hay ~1-2 segundos entre que la Management API registra un cambio (crear rol, asignar permiso) y que el Cloud PDP lo refleja. No verificar permisos inmediatamente después de operaciones de escritura en Permit.io.

### Dos clientes HTTP en `PermitAuthorizationService`

| Cliente | Base URL | Uso |
|---|---|---|
| `_http` | `https://api.permit.io` | Management API — `GET /v2/schema/{project}/{env}/{path}` |
| `_pdp` | `https://cloudpdp.api.permit.io` | PDP checks — `POST /allowed` |

`GetSchemaAsync<T>(path)` construye la URL como `/v2/schema/{ProjectId}/{EnvironmentId}/{path}` y deserializa la respuesta. Los endpoints de schema devuelven arrays JSON planos — no objetos paginados.

### Fail-safe y resiliencia en autorización

- `IsAllowedAsync` aplica patrón **deny-by-default**:
  - si Permit responde error HTTP no exitoso, devuelve `false`;
  - si hay excepción no transitoria, devuelve `false`;
  - si agota reintentos, devuelve `false`.
- Reintentos para errores transitorios: `HttpRequestException`, `SocketException` y errores de resolución DNS.
- Backoff exponencial configurable (`Permitio:CheckRetries`, `Permitio:CheckInitialBackoffMs`).
- Separación de clientes:
  - `_http` para Management API,
  - `_pdp` para decisiones en tiempo real.

---

## Seguridad del backend (detalle)

### Capas de seguridad activas

1. **Autenticación JWT (Identity + JwtBearer)**
  - valida firma, issuer, audience y expiración;
  - `ClockSkew = TimeSpan.Zero` para evitar ventanas extra de validez.
2. **Autorización base de ASP.NET Core**
  - `RequireAuthorization()` y `[Authorize]` garantizan usuario autenticado.
3. **Autorización fina con Permit.io**
  - `RequirePermit(resource, action)` agrega metadata;
  - `PermitAuthorizationMiddleware` evalúa permiso contra Cloud PDP.
4. **Rate limiting**
  - política `auth`: 10 requests/minuto;
  - política `forgot-password`: 5 requests/15 minutos.
5. **CORS por entorno**
  - Development: abierto;
  - Production: requiere `AllowedOrigins` explícito y habilita credenciales.

### Claims y tokens emitidos

`JwtTokenGenerator` emite claims:
- `sub`
- `email`
- `jti`
- `ClaimTypes.NameIdentifier`
- `ClaimTypes.Email`
- `2fa_pending` (`true/false`)

El claim `2fa_pending` permite distinguir tokens temporales de login pendiente de OTP frente a tokens definitivos.

### 2FA y protección de acceso

- `TwoFactorService` genera OTP numérico de 6 dígitos.
- El código se guarda en `IMemoryCache` con expiración configurable (`TWO_FACTOR_EXPIRATION_MINUTES`, default 10).
- La validación usa comparación en tiempo constante (`CryptographicOperations.FixedTimeEquals`).
- En Development se loguea el OTP para depuración controlada.

### Lockout y sesiones

- `AccountLockService` incrementa intentos fallidos con `AccessFailedAsync`.
- Al alcanzar el umbral (`Security:AccountLock:MaxFailedAttempts`) bloquea por `Security:AccountLock:LockoutMinutes`.
- `RefreshTokenService`:
  - limita tokens activos por usuario (`Security:RefreshToken:MaxActiveTokensPerUser`);
  - revoca el más antiguo cuando se supera el límite;
  - soporta revocación individual y masiva.

### Auditoría

- `AuditLogService` registra acciones relevantes (`LOGIN`, `FAILED_LOGIN`, etc.) con IP, user-agent y estado.
- Los logs quedan persistidos en SQL y expuestos por endpoints protegidos con Permit.

---

## Servicios de infraestructura (detalle operativo)

| Servicio | Responsabilidad operativa | Errores / fallback |
|---|---|---|
| `AuthenticationOperations` | Verifica credenciales y estado de usuario vía `UserManager`. | Maneja excepciones internas y retorna resultado seguro (`false/null`) sin exponer detalles sensibles. |
| `JwtTokenGenerator` | Emisión y validación de JWT + generación de refresh tokens aleatorios. | Si configuración JWT falta, falla explícitamente con `InvalidOperationException`. |
| `RefreshTokenService` | Ciclo de vida completo de refresh tokens (alta, validación, revocación, limpieza). | Tokens inválidos/revocados/expirados no filtran información adicional. |
| `TwoFactorService` | Emisión/validación/limpieza de OTP + envío por email. | Si envío falla en Development, puede permitir continuidad para testing; en otros entornos se respeta el resultado de email. |
| `BrevoEmailService` | Integración HTTP con API de Brevo para emails transaccionales. | Log detallado en fallos de API; devuelve `false` sin romper flujo de negocio. |
| `PermitAuthorizationService` | Autorización runtime contra Cloud PDP. | Deny-by-default en cualquier fallo de red/API. |
| `PermitProvisioningService` | Bootstrap y mantenimiento del modelo RBAC. | Operaciones idempotentes de creación/sincronización para recursos y roles. |
| `AuditLogService` | Persistencia de trazabilidad de seguridad. | Nunca bloquea el request principal por errores de logging; registra excepción en logs. |

---

## Validaciones y convención de errores

### Validación de entrada

- Se usa FluentValidation en comandos/queries (`IValidator<TRequest>`).
- `ValidationBehaviour` ejecuta todos los validadores antes del handler.
- Si hay errores:
  - se agrupan por propiedad,
  - se lanza `Application.Common.Exceptions.ValidationException`.
- `SuppressModelStateInvalidFilter = true` evita respuestas automáticas del binder y centraliza el flujo en pipeline + exception handler.

### Convención de respuesta de errores

El backend usa **tres formatos principales** según el tipo de fallo:

1. **Excepciones mapeadas por `CustomExceptionHandler`**
  - `ValidationException` → `400` con `ValidationProblemDetails`.
  - `NotFoundException` → `404` con `ProblemDetails`.
  - `UnauthorizedAccessException` → `401` con `ProblemDetails`.
  - `ForbiddenAccessException` → `403` con `ProblemDetails`.

2. **Errores de negocio tipo `Result` / `Result<T>`**
  - Convertidos por `ResultExtensions.ToHttpResult(...)` a `ProblemDetails`.
  - Incluyen extensión `errorCode` para consumo de frontend.
  - Mapeo de status por convención textual del código:
    - contiene `NotFound` → `404`
    - contiene `Unauthorized` → `401`
    - contiene `Forbidden` → `403`
    - resto → `400`

3. **Errores de middleware de autorización Permit**
  - `401/403` con JSON simple `{ error, message }`.
  - Se emiten antes de llegar al handler.

### Implicación para clientes frontend

- El frontend debe soportar tanto `ProblemDetails` como `{ error, message }`.
- Para errores de dominio, priorizar lectura de `extensions.errorCode` cuando exista.
- Para validaciones de formulario, consumir `ValidationProblemDetails.errors` (diccionario campo → mensajes).

---

## Flujo completo de una request autenticada con Permit

```
Cliente
  → POST /api/Authentication/login
  ← { token, refreshToken }

Cliente
  → GET /api/PermitManagement/roles
    Authorization: Bearer {token}

ASP.NET Core pipeline:
  1. UseAuthentication
       → valida JWT, puebla HttpContext.User con claims (sub, email, etc.)
  2. UseAuthorization
       → verifica [Authorize] (solo autenticación, no roles)
  3. PermitAuthorizationMiddleware
       → lee PermitRequirementMetadata { Resource="permit_management", Action="read" }
       → extrae userId del claim sub
       → POST cloudpdp.api.permit.io/allowed
           body: { user: { key: userId }, action: "read",
                   resource: { type: "permit_management", tenant: "default" } }
       → respuesta: { allow: true } → continúa
  4. Handler GetRoles()
       → IPermitProvisioningService.GetRolesAsync()
       → GET api.permit.io/v2/schema/{project}/{env}/roles
       → deserializa List<PermitRoleRead>
       → retorna IEnumerable<PermitRoleDto>
  5. 200 OK [ { key, name, permissions }, ... ]
```

---

## Ejemplo completo: nuevo endpoint con CQRS + Permit

Escenario: listar los refresh tokens activos de un usuario. Solo el `admin` puede hacerlo.

### 1. Verificar constantes en Domain

El recurso `manage_users` y la acción `read` ya existen en `PermitConstants`. No hay nada que agregar. Si fuera un recurso nuevo, se agregaría en `PermitConstants` y en `EnsureAuthorizationModelAsync`.

### 2. Query en Application

`src/Application/Users/Queries/GetActiveTokensQuery.cs`

```csharp
using SAPFIAI.Application.Common.Interfaces;
using SAPFIAI.Application.Common.Security;

namespace SAPFIAI.Application.Users.Queries;

public record ActiveTokenDto(string Token, DateTime ExpiryDate, string? IpAddress);

[Authorize]
public record GetActiveTokensQuery(string UserId) : IRequest<IEnumerable<ActiveTokenDto>>;

public class GetActiveTokensQueryHandler : IRequestHandler<GetActiveTokensQuery, IEnumerable<ActiveTokenDto>>
{
    private readonly IApplicationDbContext _context;

    public GetActiveTokensQueryHandler(IApplicationDbContext context)
    {
        _context = context;
    }

    public async Task<IEnumerable<ActiveTokenDto>> Handle(
        GetActiveTokensQuery request,
        CancellationToken cancellationToken)
    {
        return await _context.RefreshTokens
            .Where(t => t.UserId == request.UserId
                     && t.ExpiryDate > DateTime.UtcNow
                     && !t.IsRevoked)
            .Select(t => new ActiveTokenDto(t.Token, t.ExpiryDate, t.IpAddress))
            .ToListAsync(cancellationToken);
    }
}
```

### 3. Endpoint en Web

Se agrega dentro del `Map` de `ManageUsers.cs`:

```csharp
group.MapGet("/users/{userId}/tokens", GetActiveTokens)
    .WithName("GetActiveTokens")
    .WithSummary("Listar refresh tokens activos de un usuario")
    .Produces<IEnumerable<ActiveTokenDto>>(StatusCodes.Status200OK)
    .Produces(StatusCodes.Status401Unauthorized)
    .Produces(StatusCodes.Status403Forbidden)
    .RequireAuthorization()
    .RequirePermit(PermitConstants.Resources.ManageUsers, PermitConstants.Actions.Read);

private static async Task<IResult> GetActiveTokens(
    string userId,
    IMediator mediator,
    CancellationToken ct)
{
    var result = await mediator.Send(new GetActiveTokensQuery(userId), ct);
    return Results.Ok(result);
}
```

### Qué NO hacer

- No inyectar `DbContext` directamente en un endpoint — siempre a través de un Command/Query.
- No poner lógica de negocio en el endpoint — el handler es el único lugar.
- No usar roles de Identity (`[Authorize(Roles = "admin")]`) — usar `RequirePermit`.
- No agregar nuevos recursos/acciones de Permit.io sin declararlos en `PermitConstants`.
- No llamar `IsAllowedAsync` manualmente dentro de un handler — el middleware lo hace antes de llegar al handler.
- No crear un nuevo `EndpointGroupBase` sin que el grupo de endpoints tenga cohesión semántica clara.

---

## Despliegue en MonsterASP (IIS out-of-process)

- `web.config`: `processPath="dotnet"`, `arguments=".\SAPFIAI.Web.dll"`, `hostingModel="outofprocess"`.
- Publicar con `/p:UseAppHost=false` para evitar generación del `.exe` nativo (bloqueado por MonsterASP con error `0x800704ec`).
- `UseHttpsRedirection` solo en Development — IIS maneja la terminación HTTPS en producción.
- `UseCors` con política `ProductionCors` que lee `AllowedOrigins` de configuración.
- El `.env` se carga desde rutas candidatas; las variables del panel de hosting tienen prioridad, salvo `ASPNETCORE_ENVIRONMENT` que puede ser sobreescrita explícitamente durante el bootstrap.
- Script de despliegue: `deploy-monsterasp.ps1` — parámetros: `-SiteName`, `-HostName`, `-UserName`, `-Password`. Usa `msdeploy.exe` con `-allowUntrusted -enableRule:AppOffline -useCheckSum`.

---

## Pruebas

| Proyecto | Tipo | Herramientas |
|---|---|---|
| `Domain.UnitTests` | Unitarias de dominio | NUnit, FluentAssertions |
| `Application.UnitTests` | Unitarias de handlers y behaviours | NUnit, FluentAssertions, Moq |
| `Application.FunctionalTests` | Funcionales de casos de uso | NUnit, Testcontainers |
| `Infrastructure.IntegrationTests` | Integración con SQL real | NUnit, Respawn, Testcontainers |

Ejecutar todas:

```bash
dotnet test SAPFIAI.sln -c Release
```

---

## Decisiones de diseño relevantes

- **`PermitAuthorizationService` como Singleton**: el SDK de Permit y los `HttpClient` son costosos de construir. Se registra como singleton y se expone también como `IPermitAuthorizationService` singleton.
- **`PermitProvisioningService` como Scoped**: necesita acceso al SDK para operaciones de escritura; el scope limita el impacto de un fallo a la request actual.
- **Sin roles de Identity**: ASP.NET Core Identity solo gestiona autenticación. Toda la autorización granular vive en Permit.io. `AuthorizationBehaviour` lanza excepción si alguien intenta usar `[Authorize(Roles=...)]`.
- **Retry con backoff en PDP**: el Cloud PDP puede tener latencia de red variable. 3 reintentos con backoff exponencial (250ms, 500ms, 1000ms) cubren fallos transitorios sin bloquear el request demasiado tiempo.
- **`.env` puede sobrescribir `ASPNETCORE_ENVIRONMENT`**: durante el bootstrap, el código permite explícitamente que esta variable se reescriba desde `.env` para facilitar cambio de entorno local sin tocar perfiles de ejecución.
- **`TreatWarningsAsErrors=true`**: el build falla ante cualquier warning de compilación. `NU1903` está configurado como `WarningsNotAsErrors` temporalmente para no bloquear el build por vulnerabilidades en dependencias transitivas.
- **Descubrimiento de endpoints por reflexión**: `MapEndpoints()` escanea el assembly buscando subclases de `EndpointGroupBase`. Agregar un nuevo grupo de endpoints no requiere ningún registro manual — solo crear la clase.
- **Bootstrap de Permit tolerante a fallos**: si falla la provisión de modelo RBAC durante seed, la app puede iniciar y reintentar en próximos arranques (se registra warning con contexto).
