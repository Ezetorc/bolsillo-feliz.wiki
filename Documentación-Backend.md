## 1. Estructura de Carpetas

Este backend sigue una arquitectura modular basada en **responsabilidad por capa**, usando Express, TypeScript y Prisma. A continuación se detalla el propósito de cada carpeta y archivo clave.


### 📂 /src/controllers/

Contiene los **controladores**, responsables de recibir y responder a las peticiones HTTP.

- Llaman a los servicios para ejecutar la lógica de negocio.
- No contienen lógica compleja.
- Validan y formatean inputs/outputs.

**Ejemplo:**

- `user.controller.ts` – Maneja el login, registro, perfil, etc.


### 📂 /src/services/

Contiene la **lógica de negocio** de la aplicación.

- Procesan datos, aplican reglas, validan autorizaciones.
- Usan los `repositories` para acceder a la base de datos.

**Ejemplo:**

- `user.service.ts` – Crea usuario, valida contraseña, etc.


### 📂 /src/repositories/

Responsables del **acceso a datos** usando Prisma.

- Realizan operaciones CRUD.
- No contienen lógica de negocio.

**Ejemplo:**

- `user.repository.ts` – `findByEmail`, `createUser`, etc.

> Se recomienda usar Prisma Client con funciones tipadas y desacopladas.
> 

### 📂 /src/routes/

Define las **rutas de Express** y las enlaza con los controladores.

- Agrupadas por entidad o dominio.
- Usan middlewares como auth o validación de inputs.

**Ejemplo:**

- `user.routes.ts` – `/auth/login`, `/auth/register`, `/me`


### 📂 /src/models/

Contiene **interfaces TypeScript** y **DTOs** usados en la app.

- Define la forma de los datos de entrada/salida.
- No son modelos de base de datos, sino de aplicación.

**Ejemplo:**

- `user.model.ts` – `LoginDTO`, `UserResponse`, etc.


### 📂 /src/middlewares/

Contiene middlewares para Express:

- Manejo de errores
- Validación de datos
- Autenticación / autorización

**Ejemplo:**

- `error.middleware.ts`, `auth.middleware.ts`

### 📂 /src/prisma/

Contiene todo lo relacionado a Prisma:

- `schema.prisma`: definición de modelos de la base de datos.
- `client.ts`: instancia única de Prisma Client para usar en toda la app.

> Prisma recomienda inicializar el cliente una vez y compartirlo.
> 

### 📂 /src/utils/

Funciones auxiliares reutilizables en distintos puntos de la app.

- `logger.ts`: logueo de errores o información.
- `token.ts`: generación y validación de JWT.
- `hash.ts`: helpers para bcrypt.


### 📄 app.ts

Archivo que configura e inicia la **aplicación Express**:

- Middleware global (`cors`, `json`, etc.)
- Registro de rutas
- Manejo de errores

### ✅ Buenas prácticas

- Separar claramente controladores, lógica de negocio y acceso a datos.
- Usar DTOs y tipos explícitos en `/models/` para mantener el tipado fuerte.
- Mantener los middlewares desacoplados y reutilizables.
- Configurar una única instancia de Prisma Client.
- Manejar los errores de forma centralizada con un middleware.
- Escribir tests unitarios por capa (services, controllers).

<aside>
💡 Falta agregar

- Endpoints disponibles en la API REST
- Controladores y servicios clave
- Autenticación y autorización
- Modelado de datos y repositorios (ORM Prisma)
</aside>


# 2. **Base de Datos**

<aside>
💡 Falta agregar

- Diagrama entidad-relación (ER), si está disponible
- Tablas principales y descripción de sus campos
- Relaciones entre entidades (1:N, N:M, etc.)
</aside>

# 3. **Guía de Instalación y Despliegue**

Para comenzar a trabajar con este proyecto, seguí estos pasos:

1. **Clonar el repositorio con ssh**

```bash
git clone git@github.com:Ezetorc/gestor-gastos.git
```

1. Entrar en la carpeta del backend

```bash
cd ./backend
```

1. Instalar las dependencias

```bash
npm install
```

1. Generá el Prisma Client

```bash
npx prisma generate
```

1. Generá las tablas en la base de datos

```bash
npx prisma db push
```

1. Generá los datos de prueba de la base de datos

```bash
npm run seed
```

1. Iniciar el servidor de desarrollo

```bash
npm run dev
```

Una vez iniciado el servidor, podés abrir la aplicación en tu navegador en:

```bash
http://localhost:3000
```

Vas a necesitar tener instalado MySQL e iniciar su servicio para hacer funcionar la base de datos local.

<aside>
💡 Falta agregar

- Como iniciar proyecto en el backend
- Requisitos previos (Node.js, MySQL, etc.)
- Instalación local de frontend y backend
- Configuración de variables de entorno y base de datos
- Instrucciones para despliegue (Vercel, Railway, etc.)
</aside>