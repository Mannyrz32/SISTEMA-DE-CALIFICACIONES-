# Sistema de Calificaciones — Panel de Evaluación por Rúbricas

Aplicación web ligera desarrollada en **HTML, CSS y JavaScript** que permite a docentes evaluar alumnos de forma rápida y organizada a partir de materias, unidades y tareas con rúbricas predefinidas, cálculo automático de porcentajes y descarga de resultados en archivo de texto.

---

## Características Principales

- **Pantalla de Inicio Moderna:** Interfaz de bienvenida (`index_2.html` / `estilos.css`) con estilo oscuro, efecto *glassmorphism*, tipografía **Poppins** y transición animada (`fade-out`) hacia el panel principal.
- **Navegación Dinámica por Niveles (`dashboard.html`):** Selección progresiva de **Materia → Unidad → Tarea**, con botones para regresar en cada paso.
- **Materias y Rúbricas Incluidas:**
  - *Fundamentos de programación* (Unidad 1: Tarea 1 de pseudocódigo y Tarea 2 de algoritmo de suma).
  - *Programación 2* (Unidad 1: Tarea 1 de herencia en Java).
- **Carga de Alumnos desde `.txt`:** Lectura directa en el navegador mediante `FileReader` para evaluar alumno por alumno a partir de una lista en texto plano.
- **Evaluación con Cálculo en Tiempo Real:** Tabla de criterios con casillas de verificación (*checkboxes*) que actualizan instantáneamente el porcentaje de calificación antes de pasar al siguiente estudiante.
- **Resumen y Exportación:** Tabla final con todos los alumnos evaluados y opción para **descargar los resultados** en un archivo `.txt` (`Calificaciones_<Materia>_<Tarea>.txt`).
- **Diseño Visual Renovado:** Panel con tema oscuro y acentos verde esmeralda/turquesa (`#00f5a0` / `#00d9f5`), tipografías **Space Grotesk** y **Plus Jakarta Sans**, tarjetas en cuadrícula y tablas estilizadas.

---

## Estructura del Proyecto

```text
Sistema-Experto-de-Calificaciones/
├── index_2.html      # Pantalla de bienvenida con transición animada
├── dashboard.html    # Panel principal (navegación, carga .txt, rúbrica y resultados)
├── estilos.css       # Hoja de estilos moderna para la pantalla de inicio
└── dash.css          # Hoja de estilos clásica alternativa del panel
