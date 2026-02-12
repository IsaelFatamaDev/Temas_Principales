# 📘 Tema 02: Framework Agile

## Índice
- [2.1 El manifiesto ágil](#21-el-manifiesto-ágil)
- [2.2 Conceptos y terminología ágil](#22-conceptos-y-terminología-ágil)
- [2.3 Aplicación de la agilidad en proyectos de desarrollo de software](#23-aplicación-de-la-agilidad-en-proyectos-de-desarrollo-de-software)
- [2.4 Pros y contras del framework ágil en comparación con cascada](#24-pros-y-contras-del-framework-ágil-en-comparación-con-cascada)

---

## 2.1 El manifiesto ágil

### Origen
El **Manifiesto Ágil** fue creado en febrero de **2001** por 17 desarrolladores de software reunidos en Snowbird, Utah (EE.UU.). Entre ellos: Kent Beck, Martin Fowler, Robert C. Martin, Ken Schwaber y Jeff Sutherland.

### Los 4 valores del Manifiesto Ágil

> _"Estamos descubriendo formas mejores de desarrollar software haciéndolo y ayudando a otros a hacerlo."_

| Valoramos más... | Sobre... |
|---|---|
| **Individuos e interacciones** | Procesos y herramientas |
| **Software funcionando** | Documentación extensiva |
| **Colaboración con el cliente** | Negociación contractual |
| **Respuesta ante el cambio** | Seguir un plan |

> ⚠️ **Importante:** Los elementos de la derecha tienen valor, pero valoramos **más** los de la izquierda.

### Los 12 principios del Manifiesto Ágil

| # | Principio |
|---|---|
| 1 | Nuestra mayor prioridad es **satisfacer al cliente** mediante la entrega temprana y continua de software con valor. |
| 2 | **Aceptar cambios** en los requisitos, incluso en etapas tardías del desarrollo. |
| 3 | Entregar **software funcional frecuentemente** (semanas, no meses). |
| 4 | Los responsables de negocio y los desarrolladores deben **trabajar juntos diariamente**. |
| 5 | Construir proyectos con **individuos motivados**, dándoles el entorno y soporte necesario. |
| 6 | La **conversación cara a cara** es el método más eficiente de comunicación. |
| 7 | El **software funcionando** es la medida principal de progreso. |
| 8 | Los procesos ágiles promueven el **desarrollo sostenible** (ritmo constante). |
| 9 | La atención continua a la **excelencia técnica** y al buen diseño mejora la agilidad. |
| 10 | La **simplicidad** (maximizar el trabajo no realizado) es esencial. |
| 11 | Las mejores arquitecturas, requisitos y diseños emergen de **equipos autoorganizados**. |
| 12 | El equipo reflexiona regularmente sobre cómo ser **más efectivo** y ajusta su comportamiento. |

---

## 2.2 Conceptos y terminología ágil

### Frameworks ágiles principales

| Framework | Descripción |
|---|---|
| **Scrum** | Framework más popular. Usa sprints (iteraciones de 2-4 semanas) con roles definidos. |
| **Kanban** | Visualización del flujo de trabajo con un tablero. No tiene iteraciones fijas. |
| **XP (Extreme Programming)** | Enfocado en prácticas técnicas como TDD, pair programming, refactoring. |
| **Lean** | Eliminar desperdicios, optimizar el flujo de valor. |
| **SAFe** | Scaled Agile Framework, para escalar Agile en grandes organizaciones. |

### Terminología clave de Scrum

#### Roles
| Rol | Responsabilidad |
|---|---|
| **Product Owner (PO)** | Define y prioriza el Product Backlog. Representa al cliente. Decide qué se construye. |
| **Scrum Master (SM)** | Facilita el proceso Scrum. Elimina impedimentos. No es jefe del equipo. |
| **Development Team** | Equipo autoorganizado (3-9 personas). Construyen el incremento de producto. |

#### Artefactos
| Artefacto | Descripción |
|---|---|
| **Product Backlog** | Lista priorizada de todas las funcionalidades deseadas del producto (historias de usuario). |
| **Sprint Backlog** | Subconjunto del Product Backlog seleccionado para el sprint actual. |
| **Incremento** | Suma de todos los ítems del Product Backlog completados durante el sprint + sprints anteriores. Debe ser potencialmente entregable. |

#### Eventos (Ceremonias)
| Evento | Descripción | Duración |
|---|---|---|
| **Sprint** | Iteración de trabajo con duración fija. | 2-4 semanas |
| **Sprint Planning** | Planificación del trabajo del sprint. | Máx. 8h (sprint de 4 sem.) |
| **Daily Scrum** | Reunión diaria de sincronización. 3 preguntas: ¿Qué hice? ¿Qué haré? ¿Impedimentos? | 15 min |
| **Sprint Review** | Demostración del incremento al cliente/stakeholders. | Máx. 4h |
| **Sprint Retrospective** | Reflexión del equipo sobre mejoras en el proceso. | Máx. 3h |

#### Otros conceptos importantes
| Concepto | Descripción |
|---|---|
| **Historia de Usuario** | Requisito escrito desde la perspectiva del usuario: _"Como [rol], quiero [funcionalidad] para [beneficio]"_ |
| **Criterios de Aceptación** | Condiciones que debe cumplir una historia para considerarse terminada. |
| **Definition of Done (DoD)** | Criterios que el equipo acuerda para considerar una tarea COMPLETADA. |
| **Velocity (Velocidad)** | Cantidad de puntos de historia completados en un sprint. Sirve para planificar futuros sprints. |
| **Burndown Chart** | Gráfico que muestra el trabajo restante vs. tiempo. |
| **Epic** | Historia de usuario grande que se divide en historias más pequeñas. |
| **Story Points** | Unidad de medida subjetiva para estimar el esfuerzo relativo de una historia. |

### Tablero Kanban

```
┌──────────────┬──────────────┬──────────────┬──────────────┐
│   BACKLOG    │  EN PROGRESO │  EN REVISIÓN │   TERMINADO  │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Historia #5  │ Historia #3  │ Historia #1  │ Historia #0  │
│ Historia #6  │ Historia #4  │              │              │
│ Historia #7  │              │              │              │
└──────────────┴──────────────┴──────────────┴──────────────┘
         Límite WIP: máximo 2 tareas en progreso
```

---

## 2.3 Aplicación de la agilidad en proyectos de desarrollo de software

### Flujo de un proyecto Scrum

```
Product Backlog → Sprint Planning → Sprint (2-4 sem) → Sprint Review → Retrospective
                                       ↓
                                  Daily Scrum (diario)
                                       ↓
                                  Incremento entregable
```

### Ejemplo práctico: App de E-commerce

**Sprint 1 (2 semanas):**
- Historia: "Como usuario, quiero registrarme con email y contraseña"
- Historia: "Como usuario, quiero iniciar sesión"
- Resultado: Módulo de autenticación funcionando

**Sprint 2 (2 semanas):**
- Historia: "Como usuario, quiero ver un catálogo de productos"
- Historia: "Como usuario, quiero buscar productos por categoría"
- Resultado: Módulo de catálogo funcionando

**Sprint 3 (2 semanas):**
- Historia: "Como usuario, quiero agregar productos a mi carrito"
- Historia: "Como usuario, quiero realizar un pago"
- Resultado: Módulo de carrito y pago funcionando

> 📌 **Nótese:** Al final de cada sprint, hay un **producto funcional** que el cliente puede revisar y dar feedback.

### Prácticas ágiles en el desarrollo

| Práctica | Descripción |
|---|---|
| **TDD (Test-Driven Development)** | Escribir las pruebas ANTES del código. Ciclo: Red → Green → Refactor. |
| **Pair Programming** | Dos programadores trabajan juntos en una misma estación. |
| **Integración Continua (CI)** | Integrar código cada vez que se hace un commit. |
| **Refactoring** | Mejorar la estructura interna del código sin cambiar su comportamiento. |
| **Code Review** | Revisión del código por pares antes de integrarlo. |
| **User Stories Mapping** | Técnica para organizar historias de usuario en un mapa visual. |

---

## 2.4 Pros y contras del framework ágil en comparación con cascada

### ✅ Ventajas de Agile

| Ventaja | Detalle |
|---|---|
| **Flexibilidad ante cambios** | Los requisitos pueden cambiar en cualquier momento |
| **Entregas frecuentes** | El cliente recibe valor cada sprint |
| **Feedback temprano** | Los errores se detectan rápidamente |
| **Mayor satisfacción del cliente** | Participación activa del cliente |
| **Mejor calidad** | Testing continuo y refactoring |
| **Equipos motivados** | Autoorganización y empoderamiento |
| **Reducción de riesgos** | Se identifican y mitigan incrementalmente |

### ❌ Desventajas de Agile

| Desventaja | Detalle |
|---|---|
| **Difícil estimar costo y tiempo total** | Al ser iterativo, es difícil dar un precio fijo |
| **Requiere compromiso del cliente** | El cliente debe estar disponible constantemente |
| **No apto para todos los equipos** | Requiere madurez y disciplina |
| **Menos documentación** | Puede ser un problema en proyectos regulados |
| **Scope creep** | Sin control, los requisitos crecen indefinidamente |
| **Difícil de escalar** | En equipos grandes, necesita frameworks como SAFe |

### Tabla comparativa final

| Criterio | Cascada | Agile |
|---|---|---|
| **Planificación** | Todo al inicio | Por iteración |
| **Cambios** | Resistente | Bienvenidos |
| **Entrega** | Una sola al final | Múltiples incrementales |
| **Documentación** | Exhaustiva | Mínima necesaria |
| **Testing** | Fase separada al final | Continuo |
| **Riesgo** | Alto (detección tardía) | Bajo (detección temprana) |
| **Cliente** | Poco involucrado | Muy involucrado |
| **Mejor para** | Requisitos estables | Requisitos cambiantes |

---

## 📝 Preguntas frecuentes de examen

1. **¿Cuáles son los 4 valores del Manifiesto Ágil?**
   → Individuos e interacciones, software funcionando, colaboración con el cliente, respuesta ante el cambio.

2. **¿Cuántos principios tiene el Manifiesto Ágil?**
   → 12 principios.

3. **¿Cuáles son los 3 roles en Scrum?**
   → Product Owner, Scrum Master, Development Team.

4. **¿Qué es un Sprint?**
   → Iteración de trabajo con duración fija (2-4 semanas) donde se entrega un incremento.

5. **¿Qué es el Daily Scrum?**
   → Reunión diaria de 15 minutos para sincronización del equipo.

6. **¿Qué es la Definition of Done?**
   → Criterios acordados por el equipo para considerar una tarea completada.

7. **¿Qué es una Historia de Usuario?**
   → Requisito descrito como: "Como [rol], quiero [funcionalidad] para [beneficio]".
