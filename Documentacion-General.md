**Nombre del Proyecto:** Gestor de Gastos

**Descripción:** Aplicación web diseñada para ayudar a los usuarios a gestionar sus finanzas personales de forma sencilla. Permite registrar ingresos y egresos, visualizar el balance general, aplicar filtros por categorías y fechas, y mantener un control ordenado de los movimientos económicos.

🎨 Diseño en Figma

[https://www.figma.com/design/DOjk6VkEfS2mveUWELQOHA/gestor-gastos-mpv?node-id=0-1&t=hWrQqViHlnz5u9Ds-1](https://www.figma.com/design/DOjk6VkEfS2mveUWELQOHA/gestor-gastos-mpv?node-id=0-1&t=hWrQqViHlnz5u9Ds-1)

---

# 1. **Introducción**

**Objetivo:** Brindar una herramienta intuitiva y práctica para que los usuarios puedan organizar y visualizar sus ingresos y gastos, facilitando así una mejor toma de decisiones financieras.

**Alcance:** Gestión de usuarios, autenticación, registro y visualización de movimientos financieros, filtros por categoría/fecha, visualización de balance general.

**Tecnologías utilizadas:**

- **Frontend:** React, TypeScript
- **Backend:** Node.js, Express, Prisma

**Público objetivo:** Personas que perciben ingresos y desean mejorar la gestión de su dinero personal o familiar.

---

# 2. **Arquitectura General**


<img width="962" height="458" alt="image" src="https://github.com/user-attachments/assets/7ab53029-b4ee-48fd-9dcc-6cf907d50cfb" />

## 2.1 Backend — API REST

El backend constituye el núcleo funcional de la aplicación. Su diseño apunta a la escalabilidad, eficiencia y mantenimiento claro del sistema.

**Node.js + Express + Prisma:**

- **Node.js** actúa como entorno de ejecución del lado del servidor, permitiendo usar JavaScript para todo el stack.
- **Express** proporciona una estructura liviana para definir rutas, middleware y lógica de negocio.
- **Prisma** es un ORM moderno, type-safe, que simplifica la interacción con la base de datos **MySQL** mediante modelos escritos en JavaScript/TypeScript, reduciendo errores y aumentando la productividad.

**MySQL:** Sistema gestor de bases de datos relacional confiable y ampliamente utilizado, ideal para almacenar los datos persistentes del sistema como usuarios, transacciones, categorías, etc.

La API REST actúa como intermediario entre el frontend y la lógica de negocio, facilitando una comunicación estandarizada y sin estado.

## 2.2 Frontend — Interfaz de Usuario

El frontend representa la capa visual de la aplicación e interactúa directamente con el usuario.

**React JS + TypeScript:**

- **React** permite construir interfaces modulares, reactivas y declarativas.
- **TypeScript** agrega tipado estático, lo que mejora la escalabilidad del código, facilita el mantenimiento y permite prevenir errores durante el desarrollo.

La comunicación con el backend se realiza mediante llamadas HTTP a la API REST, enviando y recibiendo datos en formato JSON.

## 2.3 Tecnologías por módulo

### Frontend

- React
- TypeScript

### Backend

- Node.js
- Express
- Prisma
- MySQL

---

# 3. **Diagramas UML**

## 3.1 🎯 Diagrama de Caso de Uso

### General

<img width="434" height="972" alt="image(1)" src="https://github.com/user-attachments/assets/b1a485f7-e8f4-4689-83fd-f2b9d9eecc89" />

### Login

<img width="877" height="1036" alt="image(2)" src="https://github.com/user-attachments/assets/be7f20d9-0659-4f1c-b26d-ffd8ae315d08" />



### Registro
<img width="1532" height="796" alt="image(3)" src="https://github.com/user-attachments/assets/ad60d20a-e070-4307-8e17-f6db601f8e38" />


---

## 📦 Diagrama de Clases

<img width="327" height="571" alt="image(4)" src="https://github.com/user-attachments/assets/83cc6dab-b006-46ba-a3bc-33443b601fc1" />


## 3.2 🔁 Diagramas de Secuencia

### Login

<img width="1027" height="577" alt="image(5)" src="https://github.com/user-attachments/assets/f040cbfb-a5fd-49fa-af3f-3135d149cf38" />

### Registro
<img width="1082" height="577" alt="image(6)" src="https://github.com/user-attachments/assets/f9429b65-f049-43a7-af75-2d702d6695fa" />


### Usuario Logueado

<img width="1010" height="544" alt="image(7)" src="https://github.com/user-attachments/assets/e350c14e-9d1a-4189-8783-1d8a2d500d05" />



# 4. **Frontend**

## 4.1 Estructura de Carpetas

Este proyecto utiliza una estructura modular basada en buenas prácticas modernas de desarrollo con React + TypeScript. A continuación se detalla el propósito de cada carpeta.


### 📂 /src/assets/

Contiene recursos estáticos utilizados en la interfaz:

- Imágenes (`.png`, `.svg`)
- Íconos
- Fuentes (`.ttf`, `.woff`)
- Videos o audios si aplica


### 📂 /src/components/ui/

Componentes de UI atómicos y reutilizables:

- `Button.tsx`, `Input.tsx`, `Card.tsx`, etc.
- Son visuales, independientes de la lógica de negocio.
- Usados en múltiples páginas o features.

> Sugerencia: seguir principios de diseño atómico.
> 


### 📂 /src/features/

Contiene la lógica y componentes específicos de cada **feature (funcionalidad)** de la aplicación.

Cada feature se organiza en su propia carpeta, que puede incluir:

- Componentes relacionados a esa funcionalidad
- Lógica de estado (Redux, Zustand, etc.)
- Hooks propios del feature
- Subcarpetas si es un feature complejo

Ejemplos comunes:

- `/features/auth/` → manejo de autenticación
- `/features/gastos/` → manejo de gastos
- `/features/estadísticas/` → gráficos y métricas

> Cada feature debe ser lo más autónomo posible para facilitar el mantenimiento y la escalabilidad.
> 



### 📂 /src/hooks/

Hooks personalizados reutilizables que encapsulan lógica genérica:

- `useLocalStorage.ts`
- `useAuth.ts`
- `useDebounce.ts`


### 📂 /src/lib/

Código utilitario y librerías compartidas, como:

- Clientes HTTP: `axiosClient.ts`
- Funciones auxiliares: `formatDate.ts`
- Validaciones: `schemas/loginSchema.ts`

> Contiene lógica desacoplada de la UI y del estado global.
> 


### 📂 /src/pages/

Páginas principales de la aplicación:

- Cada archivo representa una vista o ruta.
- Ejemplo: `Login.tsx`, `Register.tsx`, `Main.tsx`
- Se usan en la configuración de rutas.


### 📂 /src/routes/

Definición y organización de rutas de la app:

- `AppRoutes.tsx`: configuración de rutas principales
- `ProtectedRoute.tsx`: rutas privadas
- `Layout.tsx`: layout general (opcional)

> Esta carpeta es el centro del enrutamiento de la app.
> 


### 📂 /src/store/

Estado global de la aplicación:

- `store.ts`: configuración de Redux o Zustand
- `authSlice.ts`, `gastosSlice.ts`: lógica de estado



### 📂 /src/styles/

Estilos globales y configuración de estilos:

- `tailwind.css`, `globals.css`
- Variables CSS o SCSS
- `tailwind.config.ts`


### 📂 /src/types/

Tipos globales y compartidos en TypeScript:

- Interfaces: `User.ts`, `Gasto.ts`, `Auth.ts`
- Enums, tipos utilitarios


### 📄 App.tsx

Punto de entrada **lógico** de la app. Se encarga de montar las rutas (`<AppRoutes />`) y envolver la app con providers si es necesario.



### 📄 main.tsx

Punto de entrada **físico** de la app. Monta la aplicación React en el DOM usando `ReactDOM.createRoot`.

### ✅ Buenas prácticas

- Separar UI genérica de lógica de negocio (feature-based).
- Centralizar validaciones y lógica auxiliar en `/lib/`.
- Reutilizar hooks y tipos donde sea posible.
- Manejar el enrutamiento desde un solo archivo (`AppRoutes.tsx`).
- Aislar el estado global en `/store/`.

## Configuración de alias `@` como raíz de importaciones

Se configuró un alias `@` para simplificar y mejorar la legibilidad de los imports dentro del proyecto. Esto permite importar archivos desde la raíz de `src/` sin necesidad de usar rutas relativas complejas como `../../../`.

### ✅ ¿Qué permite esto?

Antes:

```jsx
import Button from "../../../components/ui/Button";
```

Ahora:

```jsx
import Button from "@/components/ui/Button";
```

### 🔧 Configuración implementada

1. tsconfig.app.json

Se configuró baseUrl y paths para que TypeScript reconozca el alias:

```jsx
{
	"compilerOptions": {
	"baseUrl": "./src",
	"paths": {
		"@/": [""]
		}
	}
}
```

1. vite.config.ts

Se agregó el alias en la configuración de Vite:

```jsx
import path from "path";
export default defineConfig({
	resolve: {
	alias: {
		"@": path.resolve(__dirname, "src"),
		},
	},
});
```



# 5. **Backend**

## 5.1 Estructura de Carpetas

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

Archivo que configura y exporta la **aplicación Express**:

- Middleware global (`cors`, `json`, etc.)
- Registro de rutas
- Manejo de errores


### 📄 server.ts

Punto de entrada de la aplicación backend:

- Importa `app.ts`
- Lanza el servidor en un puerto determinado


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


# 6. **Base de Datos**

<aside>
💡 Falta agregar

- Diagrama entidad-relación (ER), si está disponible
- Tablas principales y descripción de sus campos
- Relaciones entre entidades (1:N, N:M, etc.)
</aside>

# 7. **Guía de Instalación y Despliegue**

## 7.1 Cómo iniciar el proyecto Frontend

Para comenzar a trabajar con este proyecto, seguí estos pasos:

1. **Clonar el repositorio con ssh**

```bash
git clone git@github.com:Ezetorc/gestor-gastos.git
```

1. Entrar en la carpeta del frontend

```bash
cd ./frontend
```

1. Instalar las dependencias

```bash
npm install
```

1. Iniiar el servidor de desarrollo

```bash
npm run dev
```

Una vez iniciado el servidor, podés abrir la aplicación en tu navegador en:

```bash
http://localhost:5173
```

<aside>
💡 Falta agregar

- Como iniciar proyecto en el backend
- Requisitos previos (Node.js, MySQL, etc.)
- Instalación local de frontend y backend
- Configuración de variables de entorno y base de datos
- Instrucciones para despliegue (Vercel, Railway, etc.)
</aside>

## 7.2 Buenas Prácticas para Subir Commits

Para mantener un historial claro, ordenado y colaborativo en el repositorio, es importante seguir ciertas buenas prácticas al realizar commits. A continuación, se presentan algunas recomendaciones clave:

### 1. Mensajes claros y descriptivos

- El mensaje del commit debe explicar **qué** se hizo y, si es necesario, **por qué**.
- Usa el modo imperativo en el mensaje. Por ejemplo:
    
    ✅ `Agregar validación al formulario de registro`
    
    ❌ `Agregué validación al formulario de registro`
    
- Mantén el mensaje principal en una línea de no más de 50 caracteres.
- Si necesitás agregar más detalle, añadí un párrafo adicional separado por una línea en blanco.

### 2. Commits pequeños y atómicos

- Realizá commits que agrupen cambios relacionados y específicos.
- Evitá commits muy grandes que incluyan múltiples funcionalidades o arreglos.
- Esto facilita la revisión y el revertido de cambios si es necesario.

### 3. Usar prefijos o convenciones (opcional)

- Podés utilizar prefijos para identificar el tipo de cambio:
    - `feat:` para nuevas funcionalidades
    - `fix:` para correcciones de bugs
    - `docs:` para cambios en la documentación
    - `style:` para cambios de formato o estilo sin modificar lógica
    - `refactor:` para mejoras internas sin cambios funcionales
    - `test:` para agregar o modificar pruebas
    - `chore:` para tareas de mantenimiento
- Ejemplo: `fix: corregir validación de email`

### 4. Probar antes de commitear

- Asegurate de que los cambios no rompan la aplicación.
- Ejecutá pruebas unitarias o funcionales si están configuradas.

### 5. No subir archivos innecesarios

- Revisá que no estés incluyendo archivos temporales, logs, binarios o configuraciones locales.
- Usá un archivo `.gitignore` para excluir estos archivos del repositorio.

### 6. Sincronizar antes de subir

- Antes de hacer `git push`, actualizá tu rama con la última versión remota (`git pull`) para evitar conflictos.

### 7. Relacionar commits con issues o tareas (si aplica)

- Si usás un sistema de issues o tareas (como GitHub Issues), referenciá el número en el mensaje para facilitar el seguimiento.
    
    Ejemplo: `feat: agregar búsqueda avanzada #45`
    


# 8. Test en React con Vitest + Testing Library

Esta guía explica cómo escribir tests para componentes React usando **Vitest** y **Testing Library**.

## ✍️ Escribir un test para un componente React

Supongamos que tenés el siguiente componente:

### 📄 `src/components/Button/Button.tsx`

```tsx
interface Props {
  label: string;
  onClick?: () => void;
}

export default function Button({ label, onClick }: Props) {
  return <button onClick={onClick}>{label}</button>;
}
```

### 🧪 Test básico del botón

📄 `src/components/Button/Button.test.tsx`

```tsx 
import { render, screen, fireEvent } from '@testing-library/react';
import Button from './Button';

describe('Button', () => {
  test('muestra el texto del label', () => {
    render(<Button label="Enviar" />);
    expect(screen.getByText('Enviar')).toBeInTheDocument();
  });

  test('llama a la función onClick cuando se hace clic', () => {
    const handleClick = vi.fn();
    render(<Button label="Click" onClick={handleClick} />);
    const button = screen.getByText('Click');
    fireEvent.click(button);
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});

```

### ✏️ Otros ejemplos útiles
**Testear inputs**
```tsx
test('actualiza el valor del input', () => {
  render(<input placeholder="Nombre" />);
  const input = screen.getByPlaceholderText('Nombre');
  fireEvent.change(input, { target: { value: 'Juan' } });
  expect(input).toHaveValue('Juan');
});
```

**Testear renderizado condicional**
```tsx
test('muestra un mensaje si está logueado', () => {
  render(<Bienvenida isLoggedIn={true} />);
  expect(screen.getByText('¡Hola de nuevo!')).toBeInTheDocument();
});

```

## 🧠 Explicación de un test típico

- `render(...)`: Renderiza el componente en un DOM virtual.
- `screen.getByText(...)`: Busca el componente por el texto visible.
- `expect(...).toBeInTheDocument()`: Verifica que esté en el DOM.
- `vi.fn()`: Crea una función espía para saber si se llamó.
- `fireEvent.click(...)`: Simula un clic del usuario.
- `toHaveBeenCalledTimes(1)`: Verifica que la función se haya llamado una vez.


## ✅ Buenas prácticas

- Usá `describe()` para agrupar tests por componente o comportamiento.
- Usá selectores como `getByText`, `getByRole`, `getByLabelText`, etc., como lo haría un usuario real.
- Evitá testear implementación interna (como estados), enfocándote en comportamiento visible.
- No hace falta testear componentes puramente visuales sin lógica.
- Mantené un archivo `.test.tsx` junto a cada componente.


## 📁 Estructura sugerida

```css
src/
  components/
    Button/
      Button.tsx
      Button.test.tsx
    Form/
      Form.tsx
      Form.test.tsx
  test/
    setup.ts
vitest.config.ts

```
