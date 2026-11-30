# Comercial Nova — REST API (`Integrador---Sistema-API`)

API REST independiente en **Spring Boot 4 / Java 21** para la plataforma **Comercial Nova / La Bodega**.  
Este repositorio contiene únicamente el servidor HTTP (sin interfaz de escritorio JavaFX) y atiende tanto al **E-Commerce público** (`Integrador---Sistema-Frontend-ECommerce`) como al **Panel Administrativo Web** (`Integrador---Sistema-Frontend-AdminWeb`).

---

## Requisitos
- **Java 21+** (para ejecución local) o **Docker** (para despliegue en servidor)
- **PostgreSQL** (local o Supabase) con el esquema de `database/` aplicado

---

## Variables de entorno
Copia `.env.example` a `.env` (o pásalas como variables en Docker):

| Variable | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `DB_URL` | URL JDBC de PostgreSQL | `jdbc:postgresql://<HOST>:5432/<BASE_DE_DATOS>` |
| `DB_USERNAME` | Usuario de PostgreSQL | `<USUARIO_DB>` |
| `DB_PASSWORD` | Contraseña de PostgreSQL | `<PASSWORD_DB>` |
| `JWT_SECRET` | Clave Base64 de 32+ bytes (`openssl rand -base64 48`) | `<CLAVE_BASE64>` |
| `ALLOWED_ORIGINS` | Orígenes CORS permitidos (separados por coma) | `http://127.0.0.1:4200,http://127.0.0.1:5174` |
| `TIENDA_DEMO` | Modo demostración para pedidos web (`true`/`false`) | `true` |

---

## Ejecución local (desarrollo)

Configura tu archivo `.env` local (ignorado por Git) a partir de `.env.example` y ejecuta:

```powershell
.\mvnw.cmd spring-boot:run
```

O pasando las variables por entorno antes de arrancar:

```powershell
$env:DB_URL="jdbc:postgresql://127.0.0.1:5432/<BASE_DE_DATOS>"
$env:DB_USERNAME="<USUARIO_DB>"
$env:DB_PASSWORD="<PASSWORD_DB>"
$env:JWT_SECRET="<CLAVE_BASE64>"
$env:ALLOWED_ORIGINS="http://localhost:4200,http://127.0.0.1:4200,http://localhost:5174,http://127.0.0.1:5174"
.\mvnw.cmd spring-boot:run
```

Puerto por defecto: `http://127.0.0.1:8080`  
Documentación Swagger/OpenAPI (requiere rol `ADMINISTRADOR` autenticado): `/swagger-ui.html`

---

## Despliegue con Docker (en red compartida con los frontends)

Tanto `Grupo06-Ecommerce` como `Grupo06-AdminWeb` apuntan internamente a **`http://backend:8080`**, por lo que en Docker Compose / red Docker se recomienda nombrar el servicio/contenedor como **`backend`**:

```bash
docker network create nova-net

docker build -t comercial-nova-api .
docker run -d --name backend --network nova-net -p 8080:8080 \
  -e DB_URL="jdbc:postgresql://..." \
  -e DB_USERNAME="..." \
  -e DB_PASSWORD="..." \
  -e JWT_SECRET="..." \
  -e ALLOWED_ORIGINS="http://localhost:4200,http://localhost:8081" \
  comercial-nova-api
```

---

## Módulos y endpoints principales

| Módulo | Rutas | Acceso |
| :--- | :--- | :--- |
| **Auth Personal** | `POST /api/personal/auth/login`, `GET/PUT /api/personal/auth/me` | Público / Personal |
| **Auth Cliente & Catálogo** | `/api/auth/**`, `/api/catalogo/**`, `/api/tienda` | Público / Cliente |
| **Pedidos Web** | `/api/personal/pedidos/**` | `ADMINISTRADOR`, `VENDEDOR` |
| **Productos, Categorías y Presentaciones** | `/api/productos/**`, `/api/categorias/**`, `/api/productos/{id}/presentaciones/**` | Lectura ambos · Escritura `ADMINISTRADOR` |
| **Ventas (POS)** | `/api/ventas/**` | `ADMINISTRADOR`, `VENDEDOR` |
| **Inventario, Mermas y Alertas** | `/api/mermas/**`, `/api/movimientos/**`, `/api/alertas/**` | `ADMINISTRADOR`, `VENDEDOR` |
| **Compras y Proveedores** | `/api/compras/**`, `/api/proveedores/**` | `ADMINISTRADOR` |
| **Reportes** | `/api/reportes/**`, `/api/ventas/reporte/**` | `ADMINISTRADOR` |
| **Empleados** | `/api/empleados/**` | `ADMINISTRADOR` |
