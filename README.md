# VOLT

VOLT es una plataforma web para alquilar patinetas eléctricas entre particulares. El proyecto incluye una interfaz web, un API Gateway y cinco microservicios desarrollados con Spring Boot y MongoDB.

## Funciones principales

- Registrar, iniciar sesión y administrar usuarios.
- Publicar patinetas con marca, modelo, autonomía, tarifas y punto de entrega.
- Publicar patinetas para que aparezcan inmediatamente en el catálogo.
- Buscar patinetas por categoría y ciudad.
- Consultar los puntos de entrega en un mapa interactivo.
- Crear reservas y pagos.
- Gestionar actas, incidencias y disputas.

## Arquitectura

```text
Navegador
   |
   v
API Gateway: http://localhost:8081
   |
   +-- Usuarios y autenticacion:     http://localhost:8082
   +-- Catalogo de patinetas:        http://localhost:8083
   +-- Reservas y pagos:             http://localhost:8084
   +-- Operaciones e incidencias:    http://localhost:8085
   +-- Comunicacion:                 http://localhost:8086
```

Todas las rutas de la interfaz pasan por el Gateway. MongoDB se comparte mediante las bases de datos `volt_usuarios`, `volt_catalogo`, `volt_reservas`, `volt_operaciones` y `volt_comunicacion`, segun el microservicio.

## Requisitos

- Windows 10 u 11.
- Java 25.
- Maven Wrapper incluido en el proyecto (`mvnw.cmd`).
- Una instancia de MongoDB. El proyecto puede usar MongoDB local o Atlas.
- PowerShell.

Comprueba Java:

```powershell
java -version
```

## Configuracion

Abre PowerShell en la carpeta raiz del proyecto y configura la conexion a MongoDB:

```powershell
$env:MONGODB_URI = "mongodb://localhost:27017/"
```

Para MongoDB Atlas, reemplaza la URI por la cadena de conexion proporcionada por tu cuenta:

```powershell
$env:MONGODB_URI = "mongodb+srv://USUARIO:PASSWORD@CLUSTER.mongodb.net/"
```

No guardes el usuario, la contraseña ni la URI real dentro del codigo o del repositorio.

Variables opcionales:

| Variable | Descripcion | Valor local |
|---|---|---|
| `MONGODB_URI` | Conexion a MongoDB | Obligatoria |
| `JWT_SECRET` | Clave utilizada para firmar tokens | Valor de desarrollo incluido |
| `VOLT_INTERNAL_KEY` | Clave para comunicaciones internas | Valor de desarrollo incluido |
| `VOLT_ADMIN_EMAIL` | Correo del administrador inicial | `admin@volt.local` |
| `VOLT_ADMIN_PASSWORD` | Contraseña del administrador inicial | `Volt-Admin-Local-2026-8d4e2f` |
| `PAGOS_PROVEEDOR` | Modo de pago | `SIMULADA` |

Si defines `VOLT_ADMIN_PASSWORD`, debes usarla al iniciar sesión con el administrador.

## Iniciar el proyecto

Desde la carpeta raiz:

```powershell
.\start-all.ps1
```

Este script inicia el Gateway y los cinco microservicios.

Alternativamente, inicia cada servicio en su propia terminal:

```powershell
.\mvnw.cmd -pl shared -DskipTests install
.\mvnw.cmd -pl gateway spring-boot:run
.\mvnw.cmd -pl services/ms-usuarios-auth spring-boot:run
.\mvnw.cmd -pl services/ms-catalogo-flota spring-boot:run
.\mvnw.cmd -pl services/ms-reservas-pagos spring-boot:run
.\mvnw.cmd -pl services/ms-operaciones-incidencias spring-boot:run
.\mvnw.cmd -pl services/ms-comunicacion spring-boot:run
```

Espera a que aparezcan los procesos antes de abrir el navegador. El servicio principal es el Gateway en el puerto 8081.

## Detener el proyecto

```powershell
.\stop-all.ps1
```

## Abrir la aplicacion

Aplicacion desplegada en Railway:

[https://volt-marketplace-de-patinetas-production.up.railway.app/index.html](https://volt-marketplace-de-patinetas-production.up.railway.app/index.html)

Para abrir el proyecto ejecutandolo localmente:

```text
http://localhost:8081/index.html
```

## Capturas de pantalla

### Explorar patinetas

![Explorador de patinetas con mapa y resultados](docs/images/explorar-patinetas.png)

### Publicar una patineta

![Formulario para publicar una patineta](docs/images/publicar-patineta.png)

Pagina principales:

| Pagina | URL |
|---|---|
| Explorar patinetas y mapa | `http://localhost:8081/index.html` |
| Iniciar sesión | `http://localhost:8081/login.html` |
| Crear cuenta | `http://localhost:8081/registro.html` |
| Publicar patineta | `http://localhost:8081/publicar.html` |
| Mis patinetas | `http://localhost:8081/propietario.html` |
| Administracion | `http://localhost:8081/admin.html` |

## Usuario administrador local

Con la configuracion predeterminada:

```text
Correo: admin@volt.local
Contraseña: Volt-Admin-Local-2026-8d4e2f
```

El usuario se crea automaticamente la primera vez que inicia el microservicio de usuarios.

Para cambiarlo antes del primer inicio:

```powershell
$env:VOLT_ADMIN_EMAIL = "tu-correo@volt.local"
$env:VOLT_ADMIN_PASSWORD = "UnaContraseñaSegura123"
```

## Publicar una patineta

1. Crea una cuenta con el rol **PROPIETARIO**.
2. Inicia sesión.
3. Abre **Publicar patineta**.
4. Completa ficha técnica, fotos, documentos, tarifas y punto de entrega.
5. Introduce latitud y longitud validas.
   - Barranquilla: aproximadamente latitud `10.9` y longitud `-74.78`.
6. Guarda la patineta.

Las patinetas publicadas quedan activas y aparecen inmediatamente en el catálogo y en el mapa de **Explorar**.

## Usar el mapa

El mapa aparece al inicio de la pagina de exploracion:

```text
http://localhost:8081/index.html
```

Cada marcador corresponde a una patineta activa con un punto de entrega valido. Puedes hacer clic sobre un marcador para ver la patineta.

Si el navegador conserva una copia antigua, recarga con:

```text
Ctrl + F5
```

## Rutas principales del API

| Ruta | Servicio |
|---|---|
| `/api/auth/**` | Usuarios y autenticacion |
| `/api/catalogo/**` | Patinetas y categorías |
| `/api/reservas/**` | Reservas y disponibilidad |
| `/api/pagos/**` | Pagos |
| `/api/operaciones/**` | Operaciones e incidencias |
| `/api/ops/**` | Operaciones internas |
| `/api/comunicacion/**` | Mensajes y comunicaciones |

El catalogo publico devuelve las patinetas activas desde:

```text
GET http://localhost:8081/api/catalogo/patinetas/busqueda
```

## Esquemas de MongoDB

Los validadores se encuentran en `scripts/mongodb/`. Para aplicarlos a una base de datos:

```powershell
mongosh "$env:MONGODB_URI" --file .\scripts\mongodb\apply-schemas.js
```

Comprueba que `mongosh` esté instalado y que la variable `MONGODB_URI` apunte a la base que deseas actualizar.

## Ejecutar pruebas

Compilar sin ejecutar pruebas:

```powershell
.\mvnw.cmd -q -pl gateway,services/ms-catalogo-flota -am -DskipTests package
```

Ejecutar las pruebas del proyecto:

```powershell
.\mvnw.cmd -B verify
```

## Solucion de problemas

### No aparecen patinetas en el mapa

- Confirma que el microservicio de catálogo esté iniciado en el puerto 8083.
- Confirma que `MONGODB_URI` sea la misma usada por el navegador y los servicios.
- Abre `http://localhost:8081/api/catalogo/patinetas/busqueda`.
- Si devuelve `"total": 0`, la cuenta de patinetas activas esta vacia o no existe.
- Recarga la pagina con `Ctrl + F5`.

### El servicio no inicia

- Comprueba que Java 25 este instalado.
- Comprueba que el puerto 8081 a 8086 este disponible.
- Deten procesos Java antiguos con `.\stop-all.ps1`.
- Define nuevamente `MONGODB_URI`.

### Error de conexion a MongoDB

- Comprueba usuario y contraseña de Atlas.
- Comprueba que tu direccion IP esté permitida en Atlas.
- Comprueba la URI sin copiar caracteres adicionales.

### La sesión no abre

- Vuelve a iniciar sesión.
- Comprueba que el microservicio de usuarios este iniciado en el puerto 8082.
- Comprueba que `JWT_SECRET` sea igual en todos los procesos si reiniciaste los servicios.
