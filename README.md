# Proyecto VDI - Frontend

Sistema web para la gestión y visualización de datos académicos del **Vicerrectorado de Investigación**. Permite el registro, importación y gestión de revistas académicas, listas cerradas de profesores, y generación de reportes estadísticos. Incluye autenticación completa, un ChatBot interactivo con FAQ, e importación/exportación de datos en múltiples formatos.

![Vue.js](https://img.shields.io/badge/Vue.js-3-42b883?logo=vue.js&logoColor=white)
![Quasar](https://img.shields.io/badge/Quasar-2-1976D2?logo=quasar&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Bundler-646CFF?logo=vite&logoColor=white)

## Vista previa

![Pantalla principal](docs/screenshot-home.png)

## Características

- ✅ Sistema de autenticación completo (login, registro, recuperación de contraseña)
- ✅ Gestión de revistas académicas (CRUD completo con validaciones)
- ✅ Gestión de listas cerradas de profesores (importación masiva e individual)
- ✅ Sistema de reportes avanzado (visualización y exportación en múltiples formatos)
- ✅ ChatBot interactivo con FAQ integrado
- ✅ Importación/exportación de datos (Excel, CSV, PDF)
- ✅ Diseño responsivo (móvil, tablet y desktop)
- ✅ Tablas dinámicas (QTable de Quasar con paginación y filtros)

## Tecnologías

- **Vue.js 3** — framework principal de la interfaz de usuario
- **Quasar Framework** — componentes UI con diseño Material Design
- **Vite** — bundler y entorno de desarrollo (`@quasar/app-vite`)
- **Axios** — cliente HTTP para consumir la API
- **jsPDF / xlsx** — exportación de reportes a PDF y Excel

## Requisitos previos

- Node.js (ver versiones soportadas en `package.json` → `engines`)
- Backend de la API corriendo (por defecto en `http://localhost:5009`)

## Instalación y ejecución

```bash
# Instalar dependencias
npm install

# Levantar entorno de desarrollo
npm run dev

# Compilar para producción
npm run build

# Lint y formato
npm run lint
npm run format
```

## Estructura del proyecto

```
src/
  boot/        # configuración inicial (axios, etc.)
  components/  # componentes reutilizables
  pages/       # vistas/páginas de la app
  router/      # rutas de la aplicación
public/        # assets estáticos
docs/          # capturas y documentación visual
```

## Equipo

Proyecto desarrollado en el ciclo 2025-1 (Desarrollo Web Avanzado) por:

| Nombre | Rol | GitHub |
|---|---|---|
| Andrés Quiliche Castro | Líder del Proyecto | [@23-Andres-QC](https://github.com/23-Andres-QC) |
| Eduardo Vergara Morales | Frontend Lead | [@eduvm107](https://github.com/eduvm107) |
| Alex Perales Maldonado | UI/UX Developer | [@Alex-Perales](https://github.com/Alex-Perales) |
| Jehu Salazar Cruz | Developer | [@Jehu-Salazar](https://github.com/Jehu-Salazar) |
| Glem Ramos Castillo | Backend Support | [@glemrc](https://github.com/glemrc) |

## Enlaces

- Repositorio original: [23-Andres-QC/Proyecto_VDI_FRONTED](https://github.com/23-Andres-QC/Proyecto_VDI_FRONTED)
