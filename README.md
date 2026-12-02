# 🐾 Veterinaria La Mary — Sistema de Gestión Administrativa

Sitio web institucional y panel privado de administración para la veterinaria **La Mary**. La aplicación permite administrar el padrón de mascotas, coordinar la agenda de turnos sin solapamientos y llevar el registro detallado de historias clínicas con exportación a PDF.

Este repositorio contiene una **versión individual refinada y optimizada** a partir del proyecto integrador desarrollado para la universidad, enfocada en la estabilidad del código, arquitectura modular en JavaScript (ES6 Modules) y una interfaz basada en modales interactivos para el registro de datos.

---

## 🚀 Demo en Vivo

Podés probar la aplicación desplegada en GitHub Pages:  
👉 **[Ver Demo en Vivo](https://pablobarberis79-ops.github.io/Veterinaria_La_Mary/)**

---

## ✨ Implementaciones y Módulos

### 1) Sitio público

- **Inicio (`index.html`):** Presentación principal con hero section, catálogo de servicios, especialidades médicas y sección de atención de urgencias.
- **Institucional (`pages/institucional.html`):** Información sobre la trayectoria de la clínica, valores y recorrido histórico.
- **Contacto (`pages/contacto.html`):** Canales de atención, formulario de contacto, teléfono directo e información de urgencias 24hs.
- **Navbar & Footer global:** Menú responsivo compartido entre todas las pantallas con navegación activa y pie de página institucional.

### 2) Login y protección de rutas

- **Pantalla `pages/login.html`:** Formulario de inicio de sesión administrativo.
- **Autenticación:** Simulación de autenticación contra la API pública de DummyJSON (`https://dummyjson.com/auth/login`).
- **Persistencia de sesión:** Almacenamiento del `accessToken` en `sessionStorage`.
- **Protección de rutas:** Redirección automática hacia el login si se intenta acceder a las páginas privadas (`panel-admin.html`, `mascotas.html`, `turnos.html`, `historia-clinica.html`) sin una sesión activa.
- **Estado en Navbar:** Renderizado dinámico del botón de ingreso/salida según el estado de autenticación.

### 3) Panel de administración

- **Pantalla principal `pages/panel-admin.html`:** Hub centralizado de gestión administrativa con tarjetas de acceso directo a los distintos módulos:
  - Gestión de Mascotas
  - Gestión de Turnos
- Diseñado con maquetación responsiva y accesos rápidos entre secciones.

### 4) Gestión de mascotas

- **Pantalla `pages/mascotas.html`:** Registro, consulta, edición y eliminación de pacientes.
- **Modales dinámicos:** Alta y modificación mediante modal interactivo de Bootstrap (`#contenedorFormulario`), manteniendo una vista limpia sin recargas.
- **Validaciones avanzadas:** Control en tiempo real de campos obligatorios, formato de texto y límites de edad configurados según la especie (perro, gato, ave, etc.).
- **Búsqueda y ordenamiento:** Filtro dinámico por texto (nombre de mascota, dueño o especie) y ordenamiento interactivo en la tabla al hacer clic en los encabezados.
- **Navegación directa:** Acceso a la historia clínica de cada paciente pasando su ID por parámetro de URL (`URLSearchParams`).
- **Persistencia:** Guardado en `localStorage` mediante la clave `mascotas`.

### 5) Gestión de turnos

- **Pantalla `pages/turnos.html`:** Agenda y control de citas médicas.
- **Asignación interactiva:** Registro de turnos desde formulario y ventana modal.
- **Selector de fecha:** Despliegue del almanaque nativo mediante `showPicker()` al interactuar con la fecha o el icono del calendario.
- **Control de solapamiento:** Verificación automática de horarios ocupados para evitar citas duplicadas en el mismo día y hora.
- **Filtros y ordenamiento:** Búsqueda por día, paciente o profesional, y ordenamiento por columnas.
- **Persistencia:** Guardado en `localStorage` mediante la clave `turnos`.

### 6) Historia clínica

- **Pantalla `pages/historia-clinica.html`:** Ficha médica detallada por paciente.
- **Vinculación dinámica:** Lectura del parámetro `?id=` en la URL para cargar automáticamente los datos de la mascota en la cabecera.
- **Modales médicos:** Registro de nuevas atenciones diagnósticas asociándolas a los turnos previos del paciente.
- **Filtro seguro de turnos:** Filtrado robusto por ID de mascota para garantizar la consistencia entre los turnos asignados y las historias registradas.
- **Exportación e Impresión:** Generación e impresión de la historia clínica en formato PDF mediante la API de impresión y `html2pdf.js`.
- **Persistencia:** Guardado en `localStorage` mediante la clave `historiasClinicas`.

### 7) Experiencia visual y responsividad

- **Bootstrap 5:** Sistema de grillas, componentes (modales, alertas, badges) y utilidades.
- **CSS Modular:** Hojas de estilo estructuradas por pantalla (`global.css`, `inicio.css`, `contacto.css`, `institucional.css`, `mascotas.css`, `turnos.css`, `historia-clinica.css`).
- **Variables CSS:** Estilos centralizados para colores, tipografías y sombras.
- **Iconografía:** Font Awesome 6 para la interfaz gráfica.

---

## 💻 Pantallas del Sistema

- `index.html` — Inicio / Landing page
- `pages/institucional.html` — Información institucional
- `pages/contacto.html` — Contacto y atención
- `pages/login.html` — Inicio de sesión
- `pages/panel-admin.html` — Panel administrativo
- `pages/mascotas.html` — Gestión de mascotas
- `pages/turnos.html` — Gestión de turnos
- `pages/historia-clinica.html` — Historia clínica

---

## 📁 Estructura del Proyecto

```text
veterinaria-la-mary/
├── assets/
│   ├── fonts/
│   └── imgs/
├── pages/
│   ├── contacto.html
│   ├── historia-clinica.html
│   ├── institucional.html
│   ├── login.html
│   ├── mascotas.html
│   ├── panel-admin.html
│   └── turnos.html
├── scripts/
│   ├── auth.js
│   ├── historia-clinica.js
│   ├── login.js
│   ├── mascotas.js
│   ├── navbar.js
│   ├── rutas-protegidas.js
│   ├── storage.js
│   └── turnos.js
├── styles/
│   ├── contacto.css
│   ├── global.css
│   ├── historia-clinica.css
│   ├── inicio.css
│   ├── institucional.css
│   ├── login.css
│   ├── mascotas.css
│   ├── turnos.css
│   └── variables.css
├── index.html
├── favicon.png
├── package.json
├── package-lock.json
├── vite.config.mjs
└── README.md
  ```

---

## 🛠️ Tecnologías

- HTML5 & CSS3 (Variables CSS y diseño responsivo)
- Bootstrap 5
- JavaScript (ES Modules)
- Node.js & Vite 8 (Entorno de desarrollo y bundler)
- Font Awesome 6
- LocalStorage & SessionStorage API para persistencia de datos y autenticación
- HTML2PDF para exportación de historias clínicas

---

## ⚙️ Requisitos

- [Node.js](https://nodejs.org/) 20.19+ o 22.12+
- npm (Gestor de paquetes de Node)

### Verificar instalación:

```bash
node --version
npm --version
```

## 🚀 Instalación y Ejecución Local

1. Clonar el repositorio.
```Bash

git clone https://github.com/pablobarberis79-ops/Veterinaria_La_Mary.git 
```

2. Abrir la terminal en la raíz del proyecto.
```Bash

cd Veterinaria_La_Mary
```

3. Instalar dependencias:

```bash
  npm install
```

4. Ejecutar el proyecto

```bash
npx vite
```

5. Abrir en el navegador:

http://localhost:5173

  ## Consideraciones

  - Los datos de la clínica (mascotas, veterinarios, turnos e historias clínicas) se almacenan en el navegador mediante `localStorage`.
  - La sesión de usuario autenticado se mantiene en `sessionStorage`.
  - El login utiliza una API externa (DummyJSON), por lo que requiere conexión a Internet para autenticarse.
  - Los íconos de Font Awesome se cargan desde CDN.
  - El sistema está pensado como un prototipo front-end funcional para administración de clínica veterinaria.

## 👤 Autor y Créditos

- Desarrollo y Refactorización Individual: **Pablo Barberis**

- Origen del Proyecto: TP Integrador de Introducción al desarrollo WEB — **Tecnicatura en programación y desarrollo WEB - UNER**.