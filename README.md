# Abastecimiento Médico | API REST

Proyecto académico de desarrollo backend orientado a la gestión de insumos médicos entre instituciones de salud y una bodega farmacéutica.

**Estado:** prototipo académico con código backend disponible. Las instrucciones y funcionalidades documentadas requieren verificación en un entorno local; no se declara apto para producción.

## Objetivo

Centralizar el catálogo, las solicitudes y los movimientos de stock, diferenciando las responsabilidades de cada usuario.

## Tecnologías

| Tecnología | Propósito |
| --- | --- |
| Python y Django 5.2 | Lógica de negocio y persistencia ORM |
| Django REST Framework | API REST |
| PostgreSQL | Base de datos relacional |
| Simple JWT | Autenticación mediante tokens |
| drf-spectacular | Documentación OpenAPI y Swagger |
| HTML | Vistas de presentación |

## Arquitectura y roles

Roles principales:

- INSTITUCION: consulta catálogo, administra su carro persistente, confirma solicitudes y revisa su historial.
- GESTOR: administra categorías e insumos y actualiza solicitudes a ENTREGADO o CANCELADO.

## Funcionalidades

- PostgreSQL.
- Usuario personalizado con roles mediante CHOICES.
- JWT con access y refresh, incluyendo claim de rol.
- CRUD de categorías e insumos.
- Filtros, búsqueda y ordenamiento.
- Carro persistente 1:1 con el usuario.
- Confirmación de solicitudes con transaction.atomic.
- Validación y descuento de stock al confirmar el pago.
- Reposición de stock al cancelar.
- Orden de despacho con UUID.
- Swagger / OpenAPI.
- Vistas HTML para presentación del sistema.

## Estructura del repositorio

```text
abastecimiento_medico/
├── abastecimiento_medico/  # Configuración y rutas principales
├── catalogo/                # Categorías e insumos
├── pedidos/                 # Carro y solicitudes
├── usuarios/                # Autenticación y roles
├── templates/               # Vistas HTML
├── .env.example             # Plantilla de configuración
├── requirements.txt         # Dependencias
└── manage.py
```

## Ejecución local (Windows)

Requisitos: Python, PostgreSQL y Git. Crear previamente una base de datos local y un usuario con permisos sobre ella. Clonar el repositorio y ejecutar desde su raíz.

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Editar .env y comprobar la conexión a PostgreSQL antes de continuar.
python manage.py makemigrations usuarios catalogo pedidos
python manage.py migrate
python manage.py runserver
```

## PostgreSQL

Configurar en `.env` antes de ejecutar las migraciones. Revisar también `DJANGO_SECRET_KEY` y `DJANGO_DEBUG` en la plantilla de entorno:

```text
DB_NAME=abastecimiento_medico_db
DB_USER=abastecimiento_user
DB_PASSWORD=REEMPLAZAR_CON_CLAVE_LOCAL
DB_HOST=localhost
DB_PORT=5432
```

## Usuario gestor de demostración

Sustituir el marcador de contraseña por una contraseña local única. No reutilizar ejemplos como credenciales reales.

```powershell
python manage.py crear_gestor gestor gestor@example.invalid "<CONTRASEÑA_LOCAL_UNICA>"
```

## Rutas principales

- Inicio: `/`
- Catálogo visual: `/catalogo/insumos/`
- Categorías visuales: `/catalogo/categorias/`
- Panel de solicitudes: `/gestion/solicitudes/`
- Swagger: `/api/docs/`

## API principal

| Método | Endpoint | Acceso |
|---|---|---|
| POST | `/api/auth/registro/` | Público |
| POST | `/api/auth/token/` | Público |
| POST | `/api/auth/token/refresh/` | Público |
| GET | `/api/categorias/` | Público |
| POST | `/api/categorias/` | GESTOR |
| PUT/PATCH/DELETE | `/api/categorias/{id}/` | GESTOR |
| GET | `/api/insumos/` | Público |
| POST | `/api/insumos/` | GESTOR |
| PUT/PATCH/DELETE | `/api/insumos/{id}/` | GESTOR |
| GET/POST/PUT/PATCH/DELETE | `/api/carro-insumos/` | INSTITUCION |
| POST | `/api/solicitudes/confirmar/` | INSTITUCION |
| GET | `/api/mis-solicitudes/` | INSTITUCION |
| GET | `/api/solicitudes/` | GESTOR |
| PATCH | `/api/solicitudes/{id}/estado/` | GESTOR |

## Filtros de insumos

```text
/api/insumos/?categoria=1
/api/insumos/?precio_min=5000&precio_max=30000
/api/insumos/?stock_min=10
/api/insumos/?search=paracetamol
/api/insumos/?ordering=precio_caja
```

## Flujo de solicitud

```text
INSTITUCION
   ↓
CARRO PERSISTENTE
   ↓
CONFIRMAR SOLICITUD
   ↓
VALIDAR STOCK
   ↓
PAGADO → DESCUENTA STOCK + GENERA ORDEN DE DESPACHO
   ↓
ENTREGADO

o

CANCELADO → REPONE STOCK
```

El archivo `.env` no se incluye en el repositorio.

## Seguridad y próximos pasos

- Mantener secretos fuera del repositorio y utilizar datos ficticios en las demostraciones.
- Verificar permisos por rol y por objeto, expiración de tokens y operaciones de stock concurrentes.
- Ejecutar `python manage.py test` y documentar los resultados antes de afirmar cobertura o estabilidad.
- Para producción, configurar HTTPS, claves seguras, copias de respaldo y controles de acceso; desactivar el modo de depuración.

Este proyecto es de carácter educativo y no debe utilizarse con datos clínicos reales sin una evaluación de seguridad y privacidad.
