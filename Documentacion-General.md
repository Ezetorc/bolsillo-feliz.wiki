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

# 2. **Ramas**

## 2.1 Rama "main"

Esta es la rama que representa al producto final. A esta solo se le hacen cambios completos que representen una funcionalidad entera para el proyecto.

## 2.2 Rama "develop"

Esta es la rama que representa el desarrollo. A esta se le hacen cambios específicos provenientes de ramas de trabajo.

## 2.3 Rama de trabajo

Estas ramas representan pequeñas funcionalidades que luego se agregan a la rama "develop". Por ejemplo, añadir un endpoint de login en el backend debería hacerse en una rama de trabajo que podría llamarse "backend/login-endpoint". Estas ramas se eliminan luego de que su contenido se mergee al de la rama "develop".

## 2.4 Flujo de ramas

A la hora de hacer cambios, empezamos con una rama de trabajo. Al terminar la rama de trabajo, se hace una Pull Request para subir el contenido de la rama de trabajo a la rama "develop". Cuando la rama "develop" tiene una funcionalidad completa, como por ejemplo la autenticación de usuario, se hace una Pull Request para subir su contenido dentro de la rama "main".

Por ejemplo, se crean ramas de trabajo que añaden endpoints de login y registro del Backend.
Después, cada rama a su debido tiempo se va integrando a la rama "develop".
Y por último, cuando la rama "develop" contiene en este caso la funcionalidad de autenticación de usuario, se sube a la rama "main".

---

# 3. **Arquitectura General**


<img width="962" height="458" alt="image" src="https://github.com/user-attachments/assets/7ab53029-b4ee-48fd-9dcc-6cf907d50cfb" />

## 3.1 Backend — API REST

El backend constituye el núcleo funcional de la aplicación. Su diseño apunta a la escalabilidad, eficiencia y mantenimiento claro del sistema.

**Node.js + Express + Prisma:**

- **Node.js** actúa como entorno de ejecución del lado del servidor, permitiendo usar JavaScript para todo el stack.
- **Express** proporciona una estructura liviana para definir rutas, middleware y lógica de negocio.
- **Prisma** es un ORM moderno, type-safe, que simplifica la interacción con la base de datos **MySQL** mediante modelos escritos en JavaScript/TypeScript, reduciendo errores y aumentando la productividad.

**MySQL:** Sistema gestor de bases de datos relacional confiable y ampliamente utilizado, ideal para almacenar los datos persistentes del sistema como usuarios, transacciones, categorías, etc.

La API REST actúa como intermediario entre el frontend y la lógica de negocio, facilitando una comunicación estandarizada y sin estado.

## 3.2 Frontend — Interfaz de Usuario

El frontend representa la capa visual de la aplicación e interactúa directamente con el usuario.

**React JS + TypeScript:**

- **React** permite construir interfaces modulares, reactivas y declarativas.
- **TypeScript** agrega tipado estático, lo que mejora la escalabilidad del código, facilita el mantenimiento y permite prevenir errores durante el desarrollo.

La comunicación con el backend se realiza mediante llamadas HTTP a la API REST, enviando y recibiendo datos en formato JSON.

---

# 4. **Diagramas UML**

## 4.1 🎯 Diagrama de Caso de Uso

### General

<img width="434" height="972" alt="image(1)" src="https://github.com/user-attachments/assets/b1a485f7-e8f4-4689-83fd-f2b9d9eecc89" />

### Login

<img width="877" height="1036" alt="image(2)" src="https://github.com/user-attachments/assets/be7f20d9-0659-4f1c-b26d-ffd8ae315d08" />



### Registro
<img width="1532" height="796" alt="image(3)" src="https://github.com/user-attachments/assets/ad60d20a-e070-4307-8e17-f6db601f8e38" />


---

## 📦 Diagrama de Clases

<img width="327" height="571" alt="image(4)" src="https://github.com/user-attachments/assets/83cc6dab-b006-46ba-a3bc-33443b601fc1" />


## 4.2 🔁 Diagramas de Secuencia

### Login

<img width="1027" height="577" alt="image(5)" src="https://github.com/user-attachments/assets/f040cbfb-a5fd-49fa-af3f-3135d149cf38" />

### Registro
<img width="1082" height="577" alt="image(6)" src="https://github.com/user-attachments/assets/f9429b65-f049-43a7-af75-2d702d6695fa" />


### Usuario Logueado

<img width="1010" height="544" alt="image(7)" src="https://github.com/user-attachments/assets/e350c14e-9d1a-4189-8783-1d8a2d500d05" />

## 5. Buenas Prácticas para Subir Commits

Para mantener un historial claro, ordenado y colaborativo en el repositorio, es importante seguir ciertas buenas prácticas al realizar commits. A continuación, se presentan algunas recomendaciones clave:

### 5.1. Mensajes claros y descriptivos

- El mensaje del commit debe explicar **qué** se hizo y, si es necesario, **por qué**.
- Usa el modo imperativo en el mensaje. Por ejemplo:
    
    ✅ `Agregar validación al formulario de registro`
    
    ❌ `Agregué validación al formulario de registro`
    
- Mantén el mensaje principal en una línea de no más de 50 caracteres.
- Si necesitás agregar más detalle, añadí un párrafo adicional separado por una línea en blanco.

### 5.2. Commits pequeños y atómicos

- Realizá commits que agrupen cambios relacionados y específicos.
- Evitá commits muy grandes que incluyan múltiples funcionalidades o arreglos.
- Esto facilita la revisión y el revertido de cambios si es necesario.

### 5.3. Usar prefijos o convenciones (opcional)

- Podés utilizar prefijos para identificar el tipo de cambio:
    - `feat:` para nuevas funcionalidades
    - `fix:` para correcciones de bugs
    - `docs:` para cambios en la documentación
    - `style:` para cambios de formato o estilo sin modificar lógica
    - `refactor:` para mejoras internas sin cambios funcionales
    - `test:` para agregar o modificar pruebas
    - `chore:` para tareas de mantenimiento
- Ejemplo: `fix: corregir validación de email`

### 5.4. Probar antes de commitear

- Asegurate de que los cambios no rompan la aplicación.
- Ejecutá pruebas unitarias o funcionales si están configuradas.

### 5.5. No subir archivos innecesarios

- Revisá que no estés incluyendo archivos temporales, logs, binarios o configuraciones locales.
- Usá un archivo `.gitignore` para excluir estos archivos del repositorio.

### 5.6. Sincronizar antes de subir

- Antes de hacer `git push`, actualizá tu rama con la última versión remota (`git pull`) para evitar conflictos.

### 5.7. Relacionar commits con issues o tareas (si aplica)

- Si usás un sistema de issues o tareas (como GitHub Issues), referenciá el número en el mensaje para facilitar el seguimiento.
    
    Ejemplo: `feat: agregar búsqueda avanzada #45`
