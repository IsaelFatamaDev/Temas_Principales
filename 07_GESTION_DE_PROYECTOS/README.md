# 📘 Tema 07: Gestión de Proyectos de Software

## Índice
- [7.1 Fundamentos de gestión de proyectos](#71-fundamentos-de-gestión-de-proyectos)
- [7.2 Fases para la gestión de proyectos bajo el enfoque PMI](#72-fases-para-la-gestión-de-proyectos-bajo-el-enfoque-pmi)

---

## 7.1 Fundamentos de gestión de proyectos

### ¿Qué es un proyecto?
Un **proyecto** es un esfuerzo **temporal** que se realiza para crear un producto, servicio o resultado **único**. Tiene un inicio y un fin definidos.

### ¿Qué es la Gestión de Proyectos?
Aplicación de **conocimientos, habilidades, herramientas y técnicas** a las actividades del proyecto para cumplir con los requisitos del mismo.

### Triple restricción (Triángulo de hierro)

```
        Alcance
         /\
        /  \
       /    \
      /  ✓   \
     /________\
   Tiempo    Costo
```

| Factor | Descripción |
|---|---|
| **Alcance** | Lo que el proyecto debe entregar (features, funcionalidades) |
| **Tiempo** | Duración del proyecto (cronograma, plazos) |
| **Costo** | Presupuesto del proyecto (recursos, personal) |
| **Calidad** | El proyecto debe cumplir estándares de calidad (factor central) |

> ⚠️ Si cambias uno, afectas a los otros. Ej: Si quieres más alcance → necesitas más tiempo O más costo.

### Roles principales

| Rol | Responsabilidad |
|---|---|
| **Project Manager (PM)** | Planifica, ejecuta, monitorea y cierra el proyecto |
| **Sponsor** | Financia el proyecto y toma decisiones ejecutivas |
| **Stakeholders** | Personas interesadas o afectadas por el proyecto |
| **Equipo de proyecto** | Ejecutan las tareas del proyecto |
| **Cliente/Usuario** | Reciben el producto final |

### ¿Qué es PMI?
**PMI (Project Management Institute)** es la organización líder mundial en gestión de proyectos. Publica el **PMBOK (Project Management Body of Knowledge)**, que es la guía estándar de buenas prácticas.

### Certificaciones PMI
| Certificación | Descripción |
|---|---|
| **CAPM** | Certified Associate in Project Management (nivel inicial) |
| **PMP** | Project Management Professional (nivel avanzado) |
| **PMI-ACP** | Agile Certified Practitioner |

---

## 7.2 Fases para la gestión de proyectos bajo el enfoque PMI

### Los 5 Grupos de Procesos del PMBOK

```
Inicio → Planificación → Ejecución → Monitoreo y Control → Cierre
                              ↕
                    (Monitoreo y Control se ejecuta
                     en paralelo durante todo el proyecto)
```

### 1. Grupo de Procesos de Inicio

| Proceso | Descripción |
|---|---|
| **Desarrollar el Acta de Constitución del Proyecto** | Documento que autoriza formalmente el proyecto. Define objetivos, alcance de alto nivel, presupuesto inicial, PM asignado. |
| **Identificar a los Interesados** | Listar todos los stakeholders y analizar su influencia e interés. |

#### Acta de Constitución (Project Charter)
Contiene:
- Propósito y justificación del proyecto
- Objetivos medibles
- Requisitos de alto nivel
- Descripción del proyecto
- Riesgos de alto nivel
- Cronograma de hitos
- Presupuesto estimado
- Director de proyecto asignado y su autoridad
- Nombre del sponsor

### 2. Grupo de Procesos de Planificación

| Proceso | Descripción |
|---|---|
| **Plan de Gestión del Proyecto** | Documento maestro que integra todos los planes subsidiarios |
| **Gestión del Alcance** | Definir y controlar qué se incluye y qué no (WBS) |
| **Gestión del Cronograma** | Definir actividades, secuenciar, estimar duración, crear cronograma |
| **Gestión de Costos** | Estimar costos, determinar presupuesto |
| **Gestión de Calidad** | Planificar cómo se garantizará la calidad |
| **Gestión de Recursos** | Planificar recursos humanos y materiales |
| **Gestión de Comunicaciones** | Planificar cómo se comunicará el equipo |
| **Gestión de Riesgos** | Identificar, analizar y planificar respuestas a riesgos |
| **Gestión de Adquisiciones** | Planificar compras y contrataciones |
| **Gestión de Interesados** | Estrategia para gestionar expectativas |

#### WBS (Work Breakdown Structure / EDT)
**Estructura de Desglose del Trabajo**: Descomposición jerárquica del alcance total.

```
Proyecto: Sistema E-commerce
├── 1. Análisis
│   ├── 1.1 Requisitos funcionales
│   └── 1.2 Requisitos no funcionales
├── 2. Diseño
│   ├── 2.1 Diseño de BD
│   └── 2.2 Diseño de UI
├── 3. Desarrollo
│   ├── 3.1 Backend
│   ├── 3.2 Frontend
│   └── 3.3 Integración
├── 4. Pruebas
│   ├── 4.1 Unitarias
│   └── 4.2 Integración
└── 5. Despliegue
    └── 5.1 Producción
```

#### Gestión de Riesgos

| Paso | Descripción |
|---|---|
| **Identificar** | Listar riesgos potenciales |
| **Análisis cualitativo** | Clasificar por probabilidad × impacto |
| **Análisis cuantitativo** | Calcular impacto numérico |
| **Planificar respuestas** | Evitar, mitigar, transferir o aceptar |
| **Monitorear** | Seguimiento continuo |

**Matriz de riesgos:**
```
Probabilidad ↑
   Alta    │ Media  │ Alta   │ Crítica
   Media   │ Baja   │ Media  │ Alta
   Baja    │ Baja   │ Baja   │ Media
           └────────┴────────┴────────→ Impacto
              Bajo    Medio    Alto
```

### 3. Grupo de Procesos de Ejecución

| Proceso | Descripción |
|---|---|
| **Dirigir y gestionar el trabajo** | Ejecutar las actividades del plan |
| **Gestionar la calidad** | Implementar actividades de calidad |
| **Adquirir recursos** | Obtener los recursos planificados |
| **Dirigir el equipo** | Liderar y motivar al equipo |
| **Gestionar comunicaciones** | Distribuir información según el plan |
| **Gestionar involucramiento de interesados** | Comunicarse con stakeholders |

### 4. Grupo de Procesos de Monitoreo y Control

| Proceso | Descripción |
|---|---|
| **Monitorear y controlar el trabajo** | Seguimiento del progreso vs. plan |
| **Realizar control integrado de cambios** | Gestionar solicitudes de cambio |
| **Validar el alcance** | Verificar que los entregables cumplen requisitos |
| **Controlar cronograma/costos** | Comparar real vs. planificado |
| **Controlar calidad** | Verificar que se cumplen estándares |
| **Monitorear riesgos** | Seguimiento de riesgos identificados |

#### Valor Ganado (EVM - Earned Value Management)

| Métrica | Fórmula | Descripción |
|---|---|---|
| **PV** (Planned Value) | Presupuesto planificado | Cuánto se planeaba gastar |
| **EV** (Earned Value) | Valor del trabajo completado | Cuánto vale lo que se ha hecho |
| **AC** (Actual Cost) | Costo real | Cuánto se ha gastado realmente |
| **SV** (Schedule Variance) | EV - PV | >0 adelantado, <0 retrasado |
| **CV** (Cost Variance) | EV - AC | >0 bajo presupuesto, <0 sobre presupuesto |
| **SPI** (Schedule Performance Index) | EV / PV | >1 adelantado, <1 retrasado |
| **CPI** (Cost Performance Index) | EV / AC | >1 ahorrando, <1 gastando de más |

### 5. Grupo de Procesos de Cierre

| Proceso | Descripción |
|---|---|
| **Cerrar el proyecto o fase** | Finalizar todas las actividades y entregar formalmente |
| **Lecciones aprendidas** | Documentar qué funcionó y qué no |
| **Liberación de recursos** | Liberar al equipo y recursos |
| **Archivo de documentos** | Archivar toda la documentación |
| **Aceptación formal** | El cliente firma la aceptación del producto |

### Las 10 Áreas de Conocimiento del PMBOK

| # | Área | Descripción |
|---|---|---|
| 1 | **Integración** | Coordinar todos los elementos del proyecto |
| 2 | **Alcance** | Definir y controlar qué incluye el proyecto |
| 3 | **Cronograma** | Gestionar los tiempos |
| 4 | **Costos** | Gestionar el presupuesto |
| 5 | **Calidad** | Asegurar estándares de calidad |
| 6 | **Recursos** | Gestionar personas y materiales |
| 7 | **Comunicaciones** | Gestionar la información del proyecto |
| 8 | **Riesgos** | Identificar y responder a riesgos |
| 9 | **Adquisiciones** | Gestionar compras y contratos |
| 10 | **Interesados** | Gestionar expectativas de stakeholders |

---

## 📝 Preguntas frecuentes de examen

1. **¿Cuáles son los 5 grupos de procesos del PMBOK?**
   → Inicio, Planificación, Ejecución, Monitoreo y Control, Cierre.

2. **¿Qué es el Acta de Constitución del Proyecto?**
   → Documento que autoriza formalmente el proyecto y nombra al PM.

3. **¿Qué es la Triple Restricción?**
   → Alcance, Tiempo y Costo (con Calidad en el centro).

4. **¿Qué es el WBS/EDT?**
   → Estructura de Desglose del Trabajo: descomposición jerárquica del alcance.

5. **¿Cuántas áreas de conocimiento tiene el PMBOK?**
   → 10 áreas de conocimiento.

6. **¿Qué es el PMI?**
   → Project Management Institute, organización líder en gestión de proyectos.

7. **Si CPI > 1, ¿qué significa?**
   → El proyecto está ahorrando dinero (bajo presupuesto).
