# 💰 Sistema Experto de Gestión Financiera

Aplicación web para **registrar, visualizar y evaluar tus finanzas personales**. Además de llevar el control de ingresos, egresos, activos y pasivos, incluye un **motor de inferencia basado en reglas** que analiza tus datos y te dice, de forma clara, qué tan sana es tu situación financiera y qué aspectos podés mejorar.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.118-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)

---

## 📑 Tabla de contenidos

1. [Funcionalidades](#-funcionalidades)
2. [Stack tecnológico](#-stack-tecnológico)
3. [Arquitectura](#-arquitectura)
4. [Estructura del proyecto](#-estructura-del-proyecto)
5. [Cómo empezar](#-cómo-empezar)
6. [Cómo funciona](#-cómo-funciona)
7. [Referencia de la API](#-referencia-de-la-api)
8. [Mejoras futuras](#-mejoras-futuras)
9. [Contribuir](#-contribuir)

---

## ✨ Funcionalidades

- **Autenticación segura**: registro e inicio de sesión con contraseñas hasheadas (bcrypt) y sesiones mediante tokens JWT.
- **Gestión de ingresos y egresos**: alta, edición, listado y baja, con categorías predefinidas.
- **Gestión de activos**: propiedades, inversiones y otros bienes, con su valor y flujo mensual opcional.
- **Gestión de pasivos**: deudas y préstamos, con monto total, pago mensual y fecha de vencimiento.
- **Dashboard interactivo**: resumen financiero, distribución de gastos (gráfico circular) y evolución mensual de ingresos vs. gastos (gráfico de barras), con período de análisis configurable.
- **Motor de inferencia financiera**: evalúa 8 reglas de salud financiera y devuelve una puntuación general con recomendaciones.
- **Aislamiento de datos**: cada usuario solo puede ver y modificar su propia información.
- **Documentación interactiva** de la API generada automáticamente (Swagger UI).

---

## 🧰 Stack tecnológico

| Capa | Tecnologías |
|------|-------------|
| **Frontend** | React 19, Vite 7, React Router 7, Axios, Recharts, Lucide React |
| **Backend** | Python, FastAPI, Uvicorn, Pydantic v2 |
| **ORM / Base de datos** | Pony ORM, PostgreSQL (alojada en [Neon](https://neon.tech)), psycopg2 |
| **Seguridad** | JWT (PyJWT), bcrypt / passlib, CORS |
| **Calidad de código** | ESLint |

---

## 🏗 Arquitectura

El sistema sigue una arquitectura **cliente-servidor** con un backend en **capas**.

```mermaid
flowchart LR
    subgraph Frontend["Frontend (React + Vite)"]
        UI[Páginas y componentes] --> CTX[AuthContext]
        UI --> API[api.js - Axios]
    end

    subgraph Backend["Backend (FastAPI)"]
        R[Routes] --> C[Controllers]
        C --> S[Services]
        S --> M[Models - Pony ORM]
        S --> ME[Motor de inferencia]
    end

    API -- "HTTP + JWT" --> R
    M --> DB[(PostgreSQL - Neon)]
```

### Responsabilidad de cada capa del backend

| Capa | Carpeta | Responsabilidad |
|------|---------|-----------------|
| **Routes** | `routes/` | Define los endpoints y las dependencias (por ejemplo, la validación del token). |
| **Controllers** | `controllers/` | Valida permisos y reglas de entrada, y traduce los errores a excepciones HTTP. |
| **Services** | `services/` | Lógica de negocio y acceso a datos. **No lanza excepciones HTTP.** |
| **Models** | `models/` | Entidades del ORM que representan las tablas. |
| **Schemas** | `schemas/` | Modelos Pydantic de entrada y salida (`Create`, `Update`, `Out`). |
| **Database** | `database/` | Conexión e inicialización de Pony ORM. |

### Modelo de datos

```mermaid
erDiagram
    USUARIOS ||--o{ INGRESOS : registra
    USUARIOS ||--o{ EGRESOS : registra
    USUARIOS ||--o{ ACTIVOS : posee
    USUARIOS ||--o{ PASIVOS : adeuda

    USUARIOS {
        int id PK
        string nombre_completo
        string email
        string username
        string password
    }
    INGRESOS {
        int id PK
        float monto
        string categoria
        date fecha
        int fk_usuarios FK
    }
    EGRESOS {
        int id PK
        float monto
        string categoria
        date fecha
        int fk_usuarios FK
    }
    ACTIVOS {
        int id PK
        string nombre
        string tipo
        float valor
        float flujo_mensual
        int fk_usuarios FK
    }
    PASIVOS {
        int id PK
        string nombre
        string tipo
        float monto_total
        float pago_mensual
        date fecha_vencimiento
        int fk_usuarios FK
    }
```

---

## 📁 Estructura del proyecto

```
Sistema-de-gestion-financiera/
├── backend/
│   └── app/
│       ├── main.py              # Punto de entrada de FastAPI
│       ├── controllers/         # Validaciones y manejo de errores HTTP
│       ├── database/            # Conexión con la base de datos
│       ├── models/              # Entidades del ORM (Pony)
│       ├── routes/              # Endpoints
│       ├── schemas/             # Modelos Pydantic
│       └── services/            # Lógica de negocio y motor de inferencia
├── frontend/
│   └── src/
│       ├── api/                 # Cliente Axios y funciones de consumo de la API
│       ├── components/          # Sidebar, PrivateRoute
│       ├── context/             # AuthContext (sesión del usuario)
│       └── pages/               # Login, Register, Dashboard, Ingresos, Egresos, Activos, Pasivos
├── requirements.txt             # Dependencias de Python
├── CONTRIBUTING.md              # Guía de trabajo en equipo y comandos Git
└── README.md
```

---

## 🚀 Cómo empezar

### Requisitos previos

- [Python](https://www.python.org/) 3.10 o superior
- [Node.js](https://nodejs.org/) 20 o superior y npm
- Una base de datos **PostgreSQL** (el proyecto usa [Neon](https://neon.tech), que tiene plan gratuito)
- [Git](https://git-scm.com/)

### 1. Clonar el repositorio

```bash
git clone https://github.com/Duncan449/Sistema-de-gestion-financiera.git
cd Sistema-de-gestion-financiera
```

### 2. Crear las tablas en la base de datos

El backend **no crea las tablas automáticamente** (`create_tables=False`), así que hay que crearlas antes de iniciar. Ejecutá este script en tu base de datos (por ejemplo, desde el editor SQL de Neon):

```sql
CREATE TABLE usuarios (
    id               SERIAL PRIMARY KEY,
    nombre_completo  TEXT NOT NULL,
    password         TEXT NOT NULL,
    email            TEXT NOT NULL UNIQUE,
    username         TEXT NOT NULL UNIQUE
);

CREATE TABLE ingresos (
    id          SERIAL PRIMARY KEY,
    monto       DOUBLE PRECISION NOT NULL,
    categoria   TEXT NOT NULL,
    fecha       DATE NOT NULL,
    fk_usuarios INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE
);

CREATE TABLE egresos (
    id          SERIAL PRIMARY KEY,
    monto       DOUBLE PRECISION NOT NULL,
    categoria   TEXT NOT NULL,
    fecha       DATE NOT NULL,
    fk_usuarios INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE
);

CREATE TABLE activos (
    id            SERIAL PRIMARY KEY,
    nombre        TEXT NOT NULL,
    tipo          TEXT NOT NULL,
    valor         DOUBLE PRECISION NOT NULL,
    flujo_mensual DOUBLE PRECISION,
    fk_usuarios   INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE
);

CREATE TABLE pasivos (
    id                SERIAL PRIMARY KEY,
    nombre            TEXT NOT NULL,
    tipo              TEXT NOT NULL,
    monto_total       DOUBLE PRECISION NOT NULL,
    pago_mensual      DOUBLE PRECISION NOT NULL,
    fecha_vencimiento DATE NOT NULL,
    fk_usuarios       INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE
);
```

### 3. Configurar y ejecutar el backend

```bash
# Crear y activar un entorno virtual (desde la raíz del repo)
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt
```

> ⚠️ **Nota:** el archivo `requirements.txt` está guardado con codificación UTF-16. Si `pip` da un error de lectura, convertilo a UTF-8 (en VS Code: *Guardar con codificación → UTF-8*).

Creá un archivo **`.env`** dentro de la carpeta `backend/` (no se sube a GitHub):

```env
# Cadena de conexión a PostgreSQL (Neon te la da desde su panel)
DATABASE_URL=postgresql://usuario:contraseña@host/basededatos?sslmode=require

# Clave para firmar los tokens JWT. Generá una propia:
#   python -c "import secrets; print(secrets.token_hex(32))"
SECRET_KEY=reemplazar-por-una-clave-larga-y-aleatoria
```

Iniciá el servidor **desde la carpeta `backend/`** (los imports usan el paquete `app`):

```bash
cd backend
uvicorn app.main:app --reload
```

- API: <http://localhost:8000>
- Documentación interactiva (Swagger): <http://localhost:8000/docs>

### 4. Configurar y ejecutar el frontend

En otra terminal:

```bash
cd frontend
npm install
npm run dev
```

La aplicación queda disponible en <http://localhost:5173>. El frontend espera el backend en `http://localhost:8000` (definido en `frontend/src/api/api.js`).

### 5. Primeros pasos en la app

1. Entrá a `/register` y creá tu cuenta.
2. Iniciá sesión.
3. Cargá ingresos, egresos, activos y pasivos desde el menú lateral.
4. Volvé al **Dashboard** para ver tu análisis financiero.

> 💡 Para probar el motor de inferencia con resultados representativos, cargá al menos un ingreso y varios egresos en distintas categorías dentro del período analizado.

### Probar la API sin el frontend

Desde Swagger (`/docs`): hacé `POST /auth/login`, copiá el `token` de la respuesta, pulsá **Authorize** e ingresalo. Desde ahí podés probar el resto de los endpoints.

---

## ⚙️ Cómo funciona

### Flujo de autenticación

1. El usuario se registra (`POST /auth/register`); la contraseña se guarda **hasheada con bcrypt**, nunca en texto plano.
2. Al iniciar sesión (`POST /auth/login`), el backend devuelve un **JWT** firmado con `SECRET_KEY` que expira a los **30 minutos**.
3. El frontend guarda el token y un *interceptor* de Axios lo agrega automáticamente en el header `Authorization: Bearer <token>` de cada petición.
4. Las rutas del frontend están protegidas con `PrivateRoute`; las del backend, con la dependencia `obtener_usuario_autenticado`.
5. Los controllers verifican que el `usuario_id` del token coincida con el recurso solicitado, para que nadie acceda a datos ajenos.

### El motor de inferencia

Es un **sistema experto basado en reglas**: toma los datos del usuario en un período (por defecto 30 días, entre 1 y 365), calcula indicadores y aplica un conjunto de reglas financieras reconocidas. Cada regla devuelve si se **cumple**, un **mensaje** explicativo y una **severidad** (`success`, `warning` o `danger`).

| # | Regla | Criterio |
|---|-------|----------|
| 1 | **Distribución 50/30/20** | Necesidades ≈ 50 % (45–55), deseos ≈ 30 % (25–35), ahorro e inversión ≈ 20 % (15–25) de los ingresos. |
| 2 | **Límite de endeudamiento** | Las deudas no deben superar el **40 %** de los ingresos. Riesgo bajo (<30 %), medio (30–40 %) o alto (>40 %). |
| 3 | **Gasta más de lo que gana** | Detecta déficit: egresos mayores que ingresos. |
| 4 | **Fondo de emergencia** | Ahorro equivalente a entre 3 y 6 meses de ingresos. Niveles: insuficiente, bueno, excelente. |
| 5 | **Registro de activos** | Verifica que el usuario tenga activos o inversiones registrados. |
| 6 | **Inversión en educación** | Se recomienda destinar al menos el **5 %** de los ingresos a educación. |
| 7 | **Lujos vs. educación y activos** | Alerta si se gasta más en lujos que en educación y activos. |
| 8 | **Reserva para imprevistos** | Al menos **1 mes** de ingresos en ahorro líquido. |

La **puntuación general** es el porcentaje de reglas cumplidas (por ejemplo, 6 de 8 = 75 %). Junto con eso, el motor devuelve un resumen financiero (ingresos, egresos, balance, valor de activos, deuda total y patrimonio neto) y la evolución mensual para los gráficos.

#### Clasificación de categorías de egresos

El motor agrupa los egresos según su categoría:

| Grupo | Categorías |
|-------|-----------|
| **Necesidades** | Vivienda, Comida, Transporte, Salud, Servicios, Deudas |
| **Deseos** | Entretenimiento, Restaurantes, Viajes, Lujos |
| **Ahorro e inversión** | Ahorro, Inversión, Educación |

> La categoría **Otros** está disponible en la app pero no cuenta para ninguno de los tres grupos del 50/30/20.

---

## 📡 Referencia de la API

Todos los endpoints, excepto `/auth/login` y `/auth/register`, requieren el header `Authorization: Bearer <token>`.

| Recurso | Endpoints |
|---------|-----------|
| **Autenticación** | `POST /auth/register` · `POST /auth/login` · `POST /auth/cambiar-contraseña` |
| **Usuarios** | `GET /usuarios/` · `GET /usuarios/{id}` · `PUT /usuarios/{id}` · `DELETE /usuarios/{id}` |
| **Ingresos** | `GET /ingresos/` · `GET /ingresos/{id}` · `POST /ingresos/` · `PUT /ingresos/{id}` · `DELETE /ingresos/{id}` |
| **Egresos** | `GET /egresos/` · `GET /egresos/{id}` · `POST /egresos/` · `PUT /egresos/{id}` · `DELETE /egresos/{id}` |
| **Activos** | `GET /activos/` · `GET /activos/{id}` · `POST /activos/` · `PUT /activos/{id}` · `DELETE /activos/{id}` |
| **Pasivos** | `GET /pasivos/` · `GET /pasivos/{id}` · `POST /pasivos/` · `PUT /pasivos/{id}` · `DELETE /pasivos/{id}` |

### Motor de inferencia (`?dias=30`, valor entre 1 y 365)

| Endpoint | Descripción |
|----------|-------------|
| `GET /analisis/salud-financiera/{usuario_id}` | Evaluación completa: todas las reglas, resumen y evolución mensual |
| `GET /analisis/50-30-20/{usuario_id}` | Regla 50/30/20 |
| `GET /analisis/limite-endeudamiento/{usuario_id}` | Límite de endeudamiento |
| `GET /analisis/deficit-financiero/{usuario_id}` | Gasta más de lo que gana |
| `GET /analisis/fondo-emergencia/{usuario_id}` | Fondo de emergencia |
| `GET /analisis/sin-inversiones/{usuario_id}` | Registro de activos |
| `GET /analisis/inversion-educacion/{usuario_id}` | Inversión en educación |
| `GET /analisis/lujos-vs-educacion/{usuario_id}` | Lujos vs. educación y activos |
| `GET /analisis/reserva-imprevistos/{usuario_id}` | Reserva para imprevistos |
| `GET /analisis/distribucion-gastos/{usuario_id}` | Gastos agrupados por categoría |

**Ejemplo de respuesta** (`/analisis/salud-financiera/{usuario_id}`, abreviada):

```json
{
  "usuario_id": 1,
  "resumen_financiero": {
    "ingresos": 500000.0,
    "egresos": 420000.0,
    "balance": 80000.0,
    "valor_activos": 1200000.0,
    "deuda_total": 300000.0,
    "patrimonio_neto": 900000.0
  },
  "reglas": {
    "gasta_mas_que_gana": {
      "cumple": true,
      "diferencia": 80000.0,
      "mensaje": "Ahorro mensual $80000.00",
      "severidad": "success"
    }
  },
  "puntuacion_general": { "cumplidas": 6, "total": 8, "porcentaje": 75.0 },
  "evolucion_mensual": [{ "mes": "Dec 2026", "ingresos": 500000.0, "gastos": 420000.0 }]
}
```

---

## 🔮 Mejoras futuras

### Funcionalidades
- [ ] **Presupuestos y metas de ahorro** con seguimiento de progreso.
- [ ] **Transacciones recurrentes** (sueldo, alquiler, suscripciones) y recordatorios de vencimiento de pasivos.
- [ ] **Exportación de reportes** a PDF y CSV.
- [ ] **Importación de movimientos** desde archivos CSV o extractos bancarios.
- [ ] **Soporte multimoneda** y manejo de inflación.
- [ ] **Reglas configurables por usuario** (umbrales propios en lugar de valores fijos) y nuevas reglas, como la evolución del patrimonio o la concentración de gastos.
- [ ] **Recomendaciones personalizadas** y proyecciones a futuro (por ejemplo, "en cuántos meses alcanzás tu fondo de emergencia").
- [ ] Categorías personalizadas por usuario.
- [ ] Modo oscuro y diseño responsive para móviles.

### Calidad técnica y seguridad
- [ ] **Tests automatizados** (pytest para el backend y Vitest / Testing Library para el frontend), con foco en las reglas del motor de inferencia.
- [ ] **Configuración por entorno**: mover la URL de la API del frontend a una variable de entorno (`VITE_API_URL`) y restringir los orígenes de CORS en producción.
- [ ] **Endurecer la seguridad**: exigir `SECRET_KEY` sin valor por defecto, proteger `/auth/cambiar-contraseña` con autenticación, agregar *refresh tokens* y límite de intentos de login.
- [ ] **Optimizar consultas**: filtrar por usuario y fecha directamente en la base de datos en lugar de cargar las tablas completas y filtrarlas en Python.
- [ ] **Validaciones más estrictas** de `email` y `username` (formato, longitud, política de contraseñas). Las restricciones `UNIQUE` del script SQL conviene mantenerlas a nivel de base de datos.
- [ ] **Migraciones de base de datos** (por ejemplo, con Alembic) para no depender de scripts SQL manuales.
- [ ] Revisar la consistencia de algunas reglas: por ejemplo, el límite de endeudamiento podría usar el `pago_mensual` de los pasivos en lugar de los egresos de categoría "Deudas", y el fondo de emergencia podría considerar el ahorro acumulado y no solo el del período.
- [ ] **Dockerización** y pipeline de CI/CD (lint, tests y despliegue automático).
- [ ] Guardar `requirements.txt` en UTF-8 y separar dependencias de producción y desarrollo.
