## 1. Estructura de Carpetas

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

2. vite.config.ts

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

# 2. **Guía de Instalación y Despliegue**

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


# 3. Test en React con Vitest + Testing Library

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


# 4. Agregar Íconos SVG al Proyecto

## 🗂 Estructura general

Todos los íconos personalizados en formato SVG deben:

1. Estar ubicados dentro de `src/assets/icons/`.
2. Exportarse como componentes React con el nombre `SvgNombre.tsx`.
3. Ser registrados en el archivo `src/constants/icons.ts` para usarse dinámicamente en el proyecto.

---

## ✅ 1. Crear el componente SVG

### 📍 Ubicación
`src/assets/icons/SvgPelota.tsx` (por ejemplo)

### 📦 Estructura básica del archivo

```tsx
// src/assets/icons/SvgPelota.tsx
import { PropsIcon } from "@/constants/icons";

export const SvgPelota = ({ size = 24, color = "currentColor" }: PropsIcon) => (
  <svg
    width={size}
    height={size}
    viewBox="0 0 24 24"
    fill="none"
    xmlns="[http://www.w3.org/2000/svg](http://www.w3.org/2000/svg)"
  >
    <circle cx="12" cy="12" r="10" stroke={color} strokeWidth="2" />
    <path d="M12 2 L12 22" stroke={color} strokeWidth="2" />
    <path d="M2 12 L22 12" stroke={color} strokeWidth="2" />
  </svg>
);
```
> ⚠️ Todos los componentes deben aceptar las props `size` y `color`, tipadas con `PropsIcon`.

---

## ✅ 2. Registrar el ícono en icons.ts
### 📍 Ubicación

`src/constants/icons.ts`

### 🧩 Agregar el import y mapear el ícono

```ts
import { SvgPelota } from "@/assets/icons/SvgPelota";

// Otros imports existentes...
import { SvgLogin } from "@/assets/icons/SvgLogin";
import { SvgRegister } from "@/assets/icons/SvgRegister";
import { SvgVisibility } from "@/assets/icons/SvgVisibility";
import { SvgVisibilityOff } from "@/assets/icons/SvgVisibilityOff";

export const icons = {
  login: SvgLogin,
  register: SvgRegister,
  visibility: SvgVisibility,
  visibilityOff: SvgVisibilityOff,
  pelota: SvgPelota, // ← Agregado acá
} as const;

export type IconName = keyof typeof icons;

export interface PropsIcon {
  size?: number;
  color?: string;
}
```

---

## ✅ 3. Usar el ícono desde otro componente
### ⛏ Opción 1: Usar directamente el componente
```tsx
import { SvgPelota } from "@/assets/icons/SvgPelota";

<SvgPelota size={32} color="#ff5733" />
```

### 🔁 Opción 2: Usar un ícono dinámico con su nombre

Esto es útil si querés elegir el ícono por nombre (por ejemplo, desde una prop o config).

```tsx
import { icons, IconName } from "@/constants/icons";

interface IconRendererProps {
  name: IconName;
  size?: number;
  color?: string;
}

const IconRenderer = ({ name, size, color }: IconRendererProps) => {
  const IconComponent = icons[name];
  return <IconComponent size={size} color={color} />;
};

// Uso:
<IconRenderer name="pelota" size={28} color="blue" />
```

---

## 📌 Notas

- `size` representa el ancho y alto del SVG. Por defecto es 24.
- `color` puede ser un color en HEX, nombre CSS, o "currentColor" para heredar el color del texto padre.
- Recordá mantener el nombre del archivo y del componente en formato `SvgNombre`.
