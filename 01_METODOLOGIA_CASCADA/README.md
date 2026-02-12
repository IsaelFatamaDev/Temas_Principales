# 📘 Tema 01: Metodología Cascada

## Índice
- [1.1 Fases de la metodología](#11-fases-de-la-metodología)
- [1.2 Aplicación de la metodología en proyectos de desarrollo de Software](#12-aplicación-de-la-metodología-en-proyectos-de-desarrollo-de-software)
- [1.3 Pros y contras de esta metodología en comparación con Agile](#13-pros-y-contras-de-esta-metodología-en-comparación-con-agile)

---

## 1.1 Fases de la metodología

La **metodología cascada** (Waterfall) es un modelo de desarrollo de software **secuencial y lineal**, donde cada fase debe completarse antes de pasar a la siguiente. Fue propuesto por **Winston W. Royce** en 1970.

### Fases principales

```
┌─────────────────┐
│  1. Requisitos   │
└───────┬─────────┘
        ▼
┌─────────────────┐
│  2. Diseño       │
└───────┬─────────┘
        ▼
┌─────────────────┐
│ 3. Implementación│
└───────┬─────────┘
        ▼
┌─────────────────┐
│ 4. Verificación  │
└───────┬─────────┘
        ▼
┌─────────────────┐
│ 5. Mantenimiento │
└─────────────────┘
```

#### 1) Análisis de Requisitos
- Se recopilan **todos** los requisitos del sistema antes de iniciar el diseño.
- Se documentan en un **SRS** (Software Requirements Specification / Especificación de Requisitos de Software).
- Participan: clientes, analistas, stakeholders.
- **Salida:** Documento de requisitos aprobado.

#### 2) Diseño del Sistema
- Se traduce la especificación de requisitos a un **diseño arquitectónico**.
- **Diseño de alto nivel (HLD):** Arquitectura general, módulos, flujo de datos.
- **Diseño de bajo nivel (LLD):** Diseño detallado de cada módulo, algoritmos, estructuras de datos.
- **Salida:** Documento de diseño del sistema (SDD).

#### 3) Implementación (Codificación)
- Los desarrolladores escriben el **código fuente** basándose en los documentos de diseño.
- Se desarrollan los módulos individuales.
- Se realizan **pruebas unitarias** de cada módulo.
- **Salida:** Código fuente funcional.

#### 4) Verificación (Pruebas / Testing)
- Se integran todos los módulos y se realizan pruebas:
  - **Pruebas de integración:** Verificar la comunicación entre módulos.
  - **Pruebas de sistema:** Validar el sistema completo contra los requisitos.
  - **Pruebas de aceptación (UAT):** El cliente valida el producto.
- **Salida:** Software verificado y validado.

#### 5) Mantenimiento
- Se entrega el software al cliente y entra en producción.
- Se corrigen **errores** encontrados post-entrega (mantenimiento correctivo).
- Se realizan **mejoras** y adaptaciones (mantenimiento adaptativo y perfectivo).
- **Salida:** Software en producción con soporte continuo.

### Características clave
| Característica | Descripción |
|---|---|
| **Secuencial** | Cada fase se ejecuta en orden estricto |
| **No hay retroceso** | Una vez completada una fase, no se regresa (en teoría) |
| **Documentación pesada** | Cada fase genera documentación exhaustiva |
| **Requisitos fijos** | Los requisitos se definen al inicio y no cambian |

---

## 1.2 Aplicación de la metodología en proyectos de desarrollo de Software

### ¿Cuándo usar Cascada?

La metodología cascada es ideal para proyectos donde:

1. **Los requisitos están bien definidos y no cambiarán:**
   - Sistemas gubernamentales con normativas estrictas.
   - Proyectos con contratos de precio fijo.

2. **El proyecto es de corta duración y baja complejidad:**
   - Aplicaciones internas simples.
   - Sistemas de reportería.

3. **Se requiere documentación extensiva:**
   - Proyectos regulados (banca, salud, defensa).
   - Sistemas críticos donde la trazabilidad es obligatoria.

4. **El equipo tiene experiencia limitada en metodologías ágiles.**

### Ejemplo práctico: Sistema de Facturación

```
Fase 1 - Requisitos:
  → Reunirse con el cliente
  → Definir: módulos de facturación, reportes, usuarios
  → Documento SRS aprobado

Fase 2 - Diseño:
  → Diseñar base de datos (tablas: facturas, clientes, productos)
  → Diseñar interfaces de usuario
  → Diagrama de arquitectura cliente-servidor

Fase 3 - Implementación:
  → Codificar módulo de facturación
  → Codificar módulo de reportes
  → Codificar módulo de autenticación

Fase 4 - Pruebas:
  → Probar emisión de facturas
  → Probar generación de reportes
  → Pruebas de aceptación con el cliente

Fase 5 - Mantenimiento:
  → Despliegue en producción
  → Corrección de bugs reportados
  → Actualizaciones normativas
```

### Roles típicos en un proyecto Cascada
| Rol | Responsabilidad |
|---|---|
| **Analista de requisitos** | Recopilar y documentar requisitos |
| **Arquitecto de software** | Diseñar la solución técnica |
| **Desarrollador** | Codificar los módulos |
| **Tester / QA** | Ejecutar pruebas y reportar defectos |
| **Project Manager** | Planificar y controlar el proyecto |

---

## 1.3 Pros y contras de esta metodología en comparación con Agile

### ✅ Ventajas de Cascada

| Ventaja | Detalle |
|---|---|
| **Estructura clara** | Cada fase tiene entregables definidos |
| **Fácil de gestionar** | Cronograma predecible, hitos claros |
| **Buena documentación** | Todo queda documentado para referencia futura |
| **Ideal para requisitos estables** | Funciona bien cuando no hay cambios |
| **Fácil estimación** | Se puede estimar costo y tiempo desde el inicio |
| **Roles bien definidos** | Cada miembro sabe exactamente qué hacer |

### ❌ Desventajas de Cascada

| Desventaja | Detalle |
|---|---|
| **Inflexible al cambio** | Cambios en requisitos son costosos |
| **Entrega tardía** | El cliente ve el producto solo al final |
| **Alto riesgo** | Los errores se detectan tarde |
| **No apto para proyectos complejos** | Proyectos grandes con requisitos cambiantes fallan |
| **Feedback tardío** | El usuario no puede validar hasta la fase final |

### Comparación directa: Cascada vs Agile

| Aspecto | Cascada | Agile |
|---|---|---|
| **Enfoque** | Secuencial, lineal | Iterativo, incremental |
| **Requisitos** | Fijos al inicio | Evolucionan con cada iteración |
| **Entrega** | Al final del proyecto | Entregas frecuentes (sprints) |
| **Participación del cliente** | Solo al inicio y al final | Continua durante todo el proyecto |
| **Documentación** | Extensa y formal | Ligera, lo justo y necesario |
| **Gestión de cambios** | Difícil y costosa | Natural y bienvenida |
| **Gestión de riesgos** | Se identifican al inicio | Se gestionan iterativamente |
| **Tamaño de equipo** | Puede ser grande | Equipos pequeños (5-9 personas) |
| **Testing** | Al final | Continuo en cada sprint |
| **Adecuado para** | Proyectos estables y regulados | Proyectos innovadores y cambiantes |

### Dato clave para el examen 💡
> La metodología cascada **NO** está obsoleta. Sigue siendo válida para ciertos contextos (regulatorio, defensa, sistemas embebidos). Lo importante es **elegir la metodología correcta según el contexto del proyecto**.

---

## 📝 Preguntas frecuentes de examen

1. **¿Cuáles son las 5 fases del modelo cascada?**
   → Requisitos, Diseño, Implementación, Verificación, Mantenimiento.

2. **¿Cuál es la principal desventaja del modelo cascada?**
   → Su inflexibilidad ante cambios en los requisitos.

3. **¿Quién propuso el modelo cascada?**
   → Winston W. Royce en 1970.

4. **¿En qué tipo de proyectos es recomendable usar cascada?**
   → Proyectos con requisitos bien definidos, estables, y que requieren documentación extensiva.

5. **¿Qué documento se genera en la fase de requisitos?**
   → El SRS (Software Requirements Specification).
