## Requisitos
- Node.js

## Instalación

1. Clonar el repositorio
   git clone https://github.com/usuari/nom-del-projecte.git
   cd nom-del-projecte

2. Instalar las dependencias
   npm install

3. Arrancar el servidor en modo desarrollo
   npm run dev



## Tabla de trazabilidad

| ID  | Requisito                               | Implementación                             | Estado      |
|-----|-----------------------------------------|--------------------------------------------|-------------|
| R1  | Proyecto creado con Vite + Tailwind     | `package.json`, `vite.config.ts`           | ✅ Hecho     |
| R2  | Cabecera con el título de la aplicación | `src/vistas/header.js`                     | ✅ Hecho     | 
| R3  | Contadores de incidencias por estado    | `header.js` → `headerVista()`, `dato()`    | ✅ Hecho     |
| R4  | Listado de incidencias en tabla         | `src/vistas/tabla.js`, `pintarTabla()`     | ✅ Hecho     | 
| R5  | Filtrar por estado y prioridad          | `src/main.js` → `filtrar()`                | ✅ Hecho     | 
| R6  | Limpiar filtros                         | `tabla.js` → botón `#netejar`              | ✅ Hecho     |
| R7  | Crear incidencia con un formulario      | `src/vistas/incidencia.js`, ruta `#nova`   | ✅ Hecho     | 
| R8  | Editar incidencia                       | `pintarFormulario(id)`, ruta `#editar/:id` | ✅ Hecho     | 
| R9  | Eliminar incidencia                     | `src/main.js` → botón `.deleteBtn`         | ✅ Hecho     | 
| R10 | Ver el detalle de una incidencia        | `src/vistas/detalls.js`, `#descripcio/:id` | ✅ Hecho     | 
| R11 | Persistencia con localStorage           | `src/main.js` → `guardarLocalStorage()`    | ✅ Hecho     | 
| R12 | Pie de página con el autor              | `src/vistas/footer.js`                     | ✅ Hecho     | 
| R13 | README con instalación y trazabilidad   | `README.md`                                | ✅ Hecho     | 



## Estructura

```
src/
├── main.js            # Datos, router y lógica de la tabla y el formulario
├── style.css
└── vistas/
    ├── header.js      # Cabecera y contadores
    ├── tabla.js       # Filtros y tabla
    ├── incidencia.js  # Formulario crear/editar
    ├── detalls.js     # Detalle de una incidencia
    └── footer.js
```
