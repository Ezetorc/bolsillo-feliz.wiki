# 📂 1. Estructura de Carpetas

Este backend sigue una arquitectura modular basada en **responsabilidad por capa**, usando Express, TypeScript y Prisma. A continuación se detalla el propósito de cada carpeta y archivo clave.


## 📂 /src/controllers/

Contiene los **controladores**, responsables de recibir y responder a las peticiones HTTP.

- Llaman a los servicios para ejecutar la lógica de negocio.
- No contienen lógica compleja.
- Validan y formatean inputs/outputs.

**Ejemplo:**

- `user.controller.ts` – Maneja el login, registro, perfil, etc.


## 📂 /src/services/

Contiene la **lógica de negocio** de la aplicación.

- Procesan datos, aplican reglas, validan autorizaciones.
- Usan los `repositories` para acceder a la base de datos.

**Ejemplo:**

- `user.service.ts` – Crea usuario, valida contraseña, etc.


## 📂 /src/repositories/

Responsables del **acceso a datos** usando Prisma.

- Realizan operaciones CRUD.
- No contienen lógica de negocio.

**Ejemplo:**

- `user.repository.ts` – `findByEmail`, `createUser`, etc.

> Se recomienda usar Prisma Client con funciones tipadas y desacopladas.
> 

## 📂 /src/routers/

Define las **rutas de Express** y las enlaza con los controladores.

- Agrupadas por entidad o dominio.
- Usan middlewares como auth o validación de inputs.

**Ejemplo:**

- `user.router.ts` 


## 📂 /src/models/

Contiene **interfaces TypeScript** y **DTOs** usados en la app.

- Define la forma de los datos de entrada/salida.
- No son modelos de base de datos, sino de aplicación.

**Ejemplo:**

- `user.model.ts` – `LoginDTO`, `UserResponse`, etc.


## 📂 /src/middlewares/

Contiene middlewares para Express:

- Manejo de errores
- Validación de datos
- Autenticación / autorización

**Ejemplo:**

- `error.middleware.ts`, `auth.middleware.ts`

## 📂 /prisma/

Contiene todo lo relacionado a Prisma:

- `schema.prisma`: definición de modelos de la base de datos.
- `seed.ts`: generador de datos de prueba en la base de datos

> Prisma recomienda inicializar el cliente una vez y compartirlo.
> 

## 📂 /src/utilities/

Funciones auxiliares reutilizables en distintos puntos de la app.

- `logger.ts`: logueo de errores o información.
- `token.ts`: generación y validación de JWT.
- `hash.ts`: helpers para bcrypt.


## 📄 app.ts

Archivo que configura e inicia la **aplicación Express**:

- Middleware global (`cors`, `json`, etc.)
- Registro de rutas
- Manejo de errores

## ✅ Buenas prácticas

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

# 💾 2. **Base de Datos**

## ⚙️ 2.1 **Funcionamiento**

La base de datos es **MySQL**, y por consiguiente es relacional.
Se usa **Prisma** para iniciarla y para definir sus tablas mediante el archivo _/prisma/schema.prisma_

## 📋 2.2 **Tablas**

Hasta la última actualización de esta documentación (24/07/25), existen 3 tablas principales:

### 👤 1. **users**
* id       Int    @id @default(autoincrement())
* name     String
* password String
* email    String @unique
* image    String

### 📈 2. **incomes**
* id             Int      @id @default(autoincrement())
* amount         Int
* date           DateTime
* category       String
* description    String
* user_id        Int

### 📉 3. **expenses**
* id             Int      @id @default(autoincrement())
* amount         Int
* date           DateTime
* category       String
* payment_method String  
* description    String
* user_id        Int

# 🛠️ 3. **Guía de Instalación**

## ⚙️ 3.1 **Configuración previa**

1. Vas a necesitar tener instalado MySQL e iniciar su servicio para hacer funcionar la base de datos local.
2. Vas a necesitar inicializar variables de entorno en un archivo .env en la raíz del backend.
Las variables de entorno son:
- **PORT > (opcional)** Indica el puerto que va a escuchar el servidor. Está puesta en 3000 por defecto.
- **JWT_SECRET > (requerida)** Indica la clave secreta que se va a usar en los tokens de autorización. Se recomienda generar uno con librerias como crypto o en una página web.
- **DATABASE_URL > (requerida)** Indica la URL que va a usar Prisma para conectarse a la base de datos. La plantilla es la siguiente: mysql://usuario:contraseña@host:puerto/base_de_datos

## 💻 3.2 **Inicialización**

1. **Clonar el repositorio con ssh**

```bash
git clone git@github.com:Ezetorc/gestor-gastos.git
```

2. Entrar en la carpeta del backend

```bash
cd ./backend
```

3. Instalar las dependencias

```bash
npm install
```

4. Generá el Prisma Client

```bash
npx prisma generate
```

5. Generá las tablas en la base de datos

```bash
npx prisma db push
```

6. Generá los datos de prueba de la base de datos

```bash
npx prisma db seed
```

7. Iniciar el servidor de desarrollo

```bash
npm run dev
```

Una vez iniciado el servidor, podés abrir la aplicación en tu navegador en:

```bash
http://localhost:3000
```

# 🛠️ 4. **Respuestas del Backend**

## 💻 4.1 **Estructura**
El backend debe siempre proporcionar las respuestas al usuario con la siguiente estructura:

Si salió todo correcto:
```typescript
{
    "value": ...
}
```

Si algo salió mal:
```typescript
{
    "error": ...
}
```

## 💻 4.2 **Uso**

Para facilitar esto, se proporciona dos funciones: _failure_ y _success_, ubicados en la carpeta _utilities_.

Estos simplemente reciben un error o un valor correspondientemente y devuelven el objeto que debería ser la respuesta para el usuario.
De todas formas y siempre que sea posible, debería usarse el sistema de errores personalizados en lugar de _failure_.
En cuanto a _success_, si debería usarse seguido, especialmente en los controladores al devolver una respuesta que salió correctamente.

<aside>
💡 Falta agregar

- Instrucciones para despliegue (Vercel, Railway, etc.)
</aside>
