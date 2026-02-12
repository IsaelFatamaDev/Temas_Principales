# 📘 Tema 03: Fundamentos de Base de Datos

## Índice
- [3.1 Sistema Gestor de Base de Datos](#31-sistema-gestor-de-base-de-datos)
- [3.2 Análisis, Modelamiento y Diseño de Base de Datos](#32-análisis-modelamiento-y-diseño-de-base-de-datos)
- [3.3 Gestión de consultas con lenguaje SQL](#33-gestión-de-consultas-con-lenguaje-sql)
- [3.4 Tipos de tecnologías de base de datos](#34-tipos-de-tecnologías-de-base-de-datos)
- [3.5 Utilización de Joins, Funciones y Procedimientos Almacenados](#35-utilización-de-joins-funciones-y-procedimientos-almacenados)

---

## 3.1 Sistema Gestor de Base de Datos

### ¿Qué es una Base de Datos?
Una **base de datos (BD)** es un conjunto organizado de datos estructurados, almacenados electrónicamente, que permite operaciones de consulta, inserción, actualización y eliminación de forma eficiente.

### ¿Qué es un SGBD (DBMS)?
Un **Sistema Gestor de Base de Datos (SGBD)** o **Database Management System (DBMS)** es el software que permite crear, administrar y gestionar bases de datos. Actúa como intermediario entre los usuarios/aplicaciones y los datos.

### Funciones principales del SGBD

| Función | Descripción |
|---|---|
| **Definición de datos** | Crear, modificar y eliminar la estructura de la BD (DDL) |
| **Manipulación de datos** | Insertar, consultar, actualizar y eliminar datos (DML) |
| **Control de acceso** | Gestionar permisos y seguridad de los usuarios |
| **Control de concurrencia** | Permitir acceso simultáneo de varios usuarios sin conflictos |
| **Integridad de datos** | Garantizar exactitud y consistencia de los datos |
| **Recuperación ante fallos** | Restaurar la BD en caso de errores o caídas del sistema |
| **Optimización de consultas** | Ejecutar consultas de la forma más eficiente posible |

### SGBD Populares

| SGBD | Tipo | Características |
|---|---|---|
| **MySQL** | Relacional, Open Source | Popular en aplicaciones web. Comunidad grande. |
| **PostgreSQL** | Relacional, Open Source | Robusto, cumple estándares SQL, soporte JSON. |
| **Oracle Database** | Relacional, Comercial | Enterprise, alto rendimiento, costo elevado. |
| **SQL Server** | Relacional, Comercial | De Microsoft, integración con ecosistema .NET. |
| **MongoDB** | NoSQL (Documentos) | Almacena documentos JSON/BSON. Flexible. |
| **Redis** | NoSQL (Clave-Valor) | En memoria, ultra rápido, para caché. |
| **Cassandra** | NoSQL (Columnar) | Distribuida, alta disponibilidad, escalable. |

### Arquitectura de un SGBD

```
┌─────────────────────────────────────┐
│          Usuarios / Apps            │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│      Motor de Consultas (SQL)       │
├─────────────────────────────────────┤
│      Gestor de Transacciones        │
├─────────────────────────────────────┤
│      Gestor de Almacenamiento       │
├─────────────────────────────────────┤
│      Sistema de Archivos / Disco    │
└─────────────────────────────────────┘
```

### Propiedades ACID (Transacciones)

| Propiedad | Descripción | Ejemplo |
|---|---|---|
| **Atomicidad** | La transacción se ejecuta completamente o no se ejecuta | Transferencia bancaria: se debita Y se acredita, o ninguna |
| **Consistencia** | La BD pasa de un estado válido a otro estado válido | No se viola ninguna restricción de integridad |
| **Aislamiento** | Una transacción no afecta a otra que se ejecuta simultáneamente | Dos usuarios no interfieren al modificar el mismo dato |
| **Durabilidad** | Los cambios confirmados persisten incluso ante fallos | Después del COMMIT, los datos se guardan en disco |

---

## 3.2 Análisis, Modelamiento y Diseño de Base de Datos

### Niveles de abstracción de una BD

```
┌─────────────────────────┐
│    Nivel Externo         │  ← Vistas de los usuarios
│    (Esquemas de usuario) │
├─────────────────────────┤
│    Nivel Conceptual      │  ← Modelo Entidad-Relación (ER)
│    (Esquema lógico)      │
├─────────────────────────┤
│    Nivel Interno         │  ← Almacenamiento físico
│    (Esquema físico)      │
└─────────────────────────┘
```

### Modelo Entidad-Relación (ER)

Es una representación gráfica de la estructura de la BD.

#### Componentes del modelo ER

| Componente | Símbolo | Descripción |
|---|---|---|
| **Entidad** | Rectángulo | Objeto del mundo real (Ej: Cliente, Producto) |
| **Atributo** | Óvalo | Propiedad de la entidad (Ej: nombre, email) |
| **Relación** | Rombo | Asociación entre entidades (Ej: "compra") |
| **Clave primaria** | Atributo subrayado | Identificador único (Ej: id_cliente) |

#### Tipos de relaciones (Cardinalidad)

| Tipo | Ejemplo |
|---|---|
| **1:1 (Uno a uno)** | Un empleado tiene un solo pasaporte |
| **1:N (Uno a muchos)** | Un departamento tiene muchos empleados |
| **N:M (Muchos a muchos)** | Un estudiante cursa muchas materias y una materia tiene muchos estudiantes |

### Normalización

Proceso de organizar los datos para **reducir redundancia** y **mejorar la integridad**.

| Forma Normal | Regla |
|---|---|
| **1FN** | Eliminar grupos repetitivos. Cada celda debe contener un valor atómico (indivisible). |
| **2FN** | Cumplir 1FN + todos los atributos no clave dependen completamente de la clave primaria. |
| **3FN** | Cumplir 2FN + no deben existir dependencias transitivas (atributo no clave depende de otro atributo no clave). |

#### Ejemplo de normalización

**Sin normalizar:**
```
| id_pedido | cliente  | producto1 | producto2 |
|-----------|----------|-----------|-----------|
| 1         | Juan     | Laptop    | Mouse     |
```

**1FN (valores atómicos):**
```
| id_pedido | cliente  | producto |
|-----------|----------|----------|
| 1         | Juan     | Laptop   |
| 1         | Juan     | Mouse    |
```

**2FN (separar entidades):**
```
Tabla Pedidos: | id_pedido | id_cliente |
Tabla Clientes: | id_cliente | nombre |
Tabla Detalle_Pedido: | id_pedido | id_producto |
Tabla Productos: | id_producto | nombre |
```

---

## 3.3 Gestión de consultas con lenguaje SQL

### ¿Qué es SQL?
**SQL (Structured Query Language)** es el lenguaje estándar para gestionar bases de datos relacionales.

### Tipos de comandos SQL

| Categoría | Comandos | Descripción |
|---|---|---|
| **DDL** (Data Definition Language) | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | Define la estructura de la BD |
| **DML** (Data Manipulation Language) | `INSERT`, `UPDATE`, `DELETE`, `SELECT` | Manipula los datos |
| **DCL** (Data Control Language) | `GRANT`, `REVOKE` | Controla permisos de acceso |
| **TCL** (Transaction Control Language) | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Controla transacciones |

### Comandos DDL

```sql
-- Crear tabla
CREATE TABLE empleados (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    salario DECIMAL(10,2),
    departamento_id INT,
    fecha_ingreso DATE DEFAULT CURRENT_DATE
);

-- Modificar tabla
ALTER TABLE empleados ADD COLUMN telefono VARCHAR(20);
ALTER TABLE empleados DROP COLUMN telefono;
ALTER TABLE empleados MODIFY COLUMN nombre VARCHAR(200);

-- Eliminar tabla
DROP TABLE empleados;

-- Vaciar tabla (sin eliminar estructura)
TRUNCATE TABLE empleados;
```

### Comandos DML

```sql
-- Insertar datos
INSERT INTO empleados (nombre, email, salario, departamento_id)
VALUES ('Juan Pérez', 'juan@email.com', 3500.00, 1);

-- Consultar datos
SELECT * FROM empleados;
SELECT nombre, salario FROM empleados WHERE salario > 3000;
SELECT nombre, salario FROM empleados ORDER BY salario DESC;
SELECT departamento_id, COUNT(*) as total FROM empleados GROUP BY departamento_id;
SELECT departamento_id, AVG(salario) FROM empleados GROUP BY departamento_id HAVING AVG(salario) > 3000;

-- Actualizar datos
UPDATE empleados SET salario = 4000 WHERE id = 1;

-- Eliminar datos
DELETE FROM empleados WHERE id = 1;
```

### Cláusulas importantes

| Cláusula | Uso |
|---|---|
| `WHERE` | Filtrar filas |
| `ORDER BY` | Ordenar resultados (ASC/DESC) |
| `GROUP BY` | Agrupar filas por columna |
| `HAVING` | Filtrar grupos (se usa con GROUP BY) |
| `LIMIT` | Limitar número de resultados |
| `DISTINCT` | Eliminar duplicados |
| `LIKE` | Buscar patrones (`%` = cualquier cadena, `_` = un carácter) |
| `IN` | Filtrar por lista de valores |
| `BETWEEN` | Filtrar por rango |

---

## 3.4 Tipos de tecnologías de base de datos

### Base de Datos Relacional (SQL)

| Característica | Descripción |
|---|---|
| **Estructura** | Tablas con filas y columnas |
| **Esquema** | Fijo, definido previamente |
| **Lenguaje** | SQL |
| **Relaciones** | Claves primarias y foráneas |
| **Ejemplos** | MySQL, PostgreSQL, Oracle, SQL Server |
| **Ideal para** | Datos estructurados, transacciones ACID |

### Base de Datos NoSQL

| Tipo | Estructura | Ejemplos | Ideal para |
|---|---|---|---|
| **Documentos** | JSON/BSON | MongoDB, CouchDB | Contenido flexible, CMS, catálogos |
| **Clave-Valor** | Key → Value | Redis, DynamoDB | Caché, sesiones, configuraciones |
| **Columnar** | Columnas agrupadas | Cassandra, HBase | Big Data, analítica, series temporales |
| **Grafos** | Nodos y relaciones | Neo4j, Amazon Neptune | Redes sociales, recomendaciones |

### Comparación SQL vs NoSQL

| Aspecto | SQL | NoSQL |
|---|---|---|
| **Esquema** | Rígido | Flexible |
| **Escalabilidad** | Vertical (más potencia al servidor) | Horizontal (más servidores) |
| **Transacciones** | ACID | BASE (Basically Available, Soft-state, Eventually consistent) |
| **Consultas** | SQL estándar | Propias de cada BD |
| **Rendimiento** | Excelente para datos estructurados | Excelente para grandes volúmenes |

### Storage (Almacenamiento en la nube)

| Servicio | Proveedor | Uso |
|---|---|---|
| **Amazon S3** | AWS | Almacenamiento de objetos (archivos, imágenes, backups) |
| **Azure Blob Storage** | Microsoft | Similar a S3 para ecosistema Azure |
| **Google Cloud Storage** | Google | Almacenamiento de objetos en GCP |

### Bases de Datos Distribuidas

- Los datos se **reparten en múltiples nodos/servidores**.
- **Ventajas:** Alta disponibilidad, tolerancia a fallos, escalabilidad.
- **Teorema CAP:** Un sistema distribuido solo puede garantizar 2 de 3:
  - **C**onsistencia: Todos los nodos ven los mismos datos.
  - **A**vailability (Disponibilidad): Toda solicitud recibe respuesta.
  - **P**artition Tolerance (Tolerancia a particiones): El sistema funciona aunque falle la red entre nodos.

---

## 3.5 Utilización de Joins, Funciones y Procedimientos Almacenados

### JOINS

Los JOINs permiten **combinar datos de dos o más tablas** basándose en una columna relacionada.

#### Tipos de JOIN

```
Tabla A          Tabla B
┌────┐          ┌────┐
│ 1  │          │ 2  │
│ 2  │          │ 3  │
│ 3  │          │ 4  │
└────┘          └────┘
```

| Tipo | Descripción | Resultado |
|---|---|---|
| **INNER JOIN** | Solo los registros que coinciden en ambas tablas | {2, 3} |
| **LEFT JOIN** | Todos los de la tabla izquierda + coincidencias de la derecha | {1, 2, 3} |
| **RIGHT JOIN** | Todos los de la tabla derecha + coincidencias de la izquierda | {2, 3, 4} |
| **FULL JOIN** | Todos los registros de ambas tablas | {1, 2, 3, 4} |
| **CROSS JOIN** | Producto cartesiano (todas las combinaciones posibles) | 3×3 = 9 filas |

#### Ejemplos prácticos

```sql
-- INNER JOIN: Empleados con su departamento
SELECT e.nombre, d.nombre AS departamento
FROM empleados e
INNER JOIN departamentos d ON e.departamento_id = d.id;

-- LEFT JOIN: Todos los empleados (incluso sin departamento)
SELECT e.nombre, d.nombre AS departamento
FROM empleados e
LEFT JOIN departamentos d ON e.departamento_id = d.id;

-- RIGHT JOIN: Todos los departamentos (incluso sin empleados)
SELECT e.nombre, d.nombre AS departamento
FROM empleados e
RIGHT JOIN departamentos d ON e.departamento_id = d.id;

-- Múltiples JOINs
SELECT e.nombre, d.nombre AS departamento, p.nombre AS proyecto
FROM empleados e
INNER JOIN departamentos d ON e.departamento_id = d.id
INNER JOIN proyectos p ON e.proyecto_id = p.id;
```

### Funciones SQL

#### Funciones de Agregación
```sql
SELECT COUNT(*) FROM empleados;                    -- Contar registros
SELECT SUM(salario) FROM empleados;                -- Sumar
SELECT AVG(salario) FROM empleados;                -- Promedio
SELECT MAX(salario) FROM empleados;                -- Máximo
SELECT MIN(salario) FROM empleados;                -- Mínimo
```

#### Funciones de cadena
```sql
SELECT UPPER(nombre) FROM empleados;               -- Mayúsculas
SELECT LOWER(nombre) FROM empleados;               -- Minúsculas
SELECT CONCAT(nombre, ' ', apellido) FROM empleados; -- Concatenar
SELECT LENGTH(nombre) FROM empleados;              -- Longitud
SELECT SUBSTRING(nombre, 1, 3) FROM empleados;     -- Subcadena
SELECT TRIM(nombre) FROM empleados;                -- Eliminar espacios
```

#### Funciones de fecha
```sql
SELECT NOW();                                      -- Fecha y hora actual
SELECT CURDATE();                                  -- Fecha actual
SELECT YEAR(fecha_ingreso) FROM empleados;         -- Extraer año
SELECT DATEDIFF(NOW(), fecha_ingreso) FROM empleados; -- Diferencia en días
```

### Procedimientos Almacenados (Stored Procedures)

Un **procedimiento almacenado** es un bloque de código SQL guardado en el servidor que se puede ejecutar repetidamente.

#### Ventajas
- **Rendimiento:** Se compila una sola vez.
- **Reutilización:** Se invoca con un simple CALL.
- **Seguridad:** Los usuarios ejecutan el procedimiento sin acceso directo a las tablas.
- **Mantenimiento:** La lógica está centralizada en la BD.

#### Ejemplo completo

```sql
-- Crear procedimiento
DELIMITER //
CREATE PROCEDURE obtener_empleados_por_departamento(IN dept_id INT)
BEGIN
    SELECT nombre, email, salario
    FROM empleados
    WHERE departamento_id = dept_id
    ORDER BY nombre;
END //
DELIMITER ;

-- Ejecutar procedimiento
CALL obtener_empleados_por_departamento(1);

-- Procedimiento con parámetro de salida
DELIMITER //
CREATE PROCEDURE contar_empleados(IN dept_id INT, OUT total INT)
BEGIN
    SELECT COUNT(*) INTO total
    FROM empleados
    WHERE departamento_id = dept_id;
END //
DELIMITER ;

-- Ejecutar y obtener resultado
CALL contar_empleados(1, @resultado);
SELECT @resultado;
```

### Funciones definidas por el usuario

```sql
-- Crear función
DELIMITER //
CREATE FUNCTION calcular_bono(salario DECIMAL(10,2)) 
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN salario * 0.10;
END //
DELIMITER ;

-- Usar función
SELECT nombre, salario, calcular_bono(salario) AS bono FROM empleados;
```

### Diferencia entre Procedimiento y Función

| Aspecto | Procedimiento | Función |
|---|---|---|
| **Retorno** | Puede o no retornar valores (vía OUT) | Siempre retorna un valor |
| **Uso en SELECT** | No se puede usar en SELECT | Se puede usar en SELECT |
| **Invocación** | CALL procedimiento() | SELECT función() |
| **Propósito** | Ejecutar lógica de negocio | Calcular y retornar un valor |

---

## 📝 Preguntas frecuentes de examen

1. **¿Qué es un SGBD y para qué sirve?**
   → Software que permite crear, administrar y gestionar bases de datos.

2. **¿Qué significan las propiedades ACID?**
   → Atomicidad, Consistencia, Aislamiento y Durabilidad.

3. **¿Cuáles son las 3 formas normales?**
   → 1FN (valores atómicos), 2FN (dependencia total de la PK), 3FN (sin dependencias transitivas).

4. **¿Qué diferencia hay entre INNER JOIN y LEFT JOIN?**
   → INNER JOIN solo muestra coincidencias; LEFT JOIN muestra todos los de la izquierda.

5. **¿Cuál es la diferencia entre un Procedimiento Almacenado y una Función?**
   → El procedimiento ejecuta lógica; la función siempre retorna un valor y puede usarse en SELECT.

6. **¿Qué es el Teorema CAP?**
   → En sistemas distribuidos solo se pueden garantizar 2 de 3: Consistencia, Disponibilidad, Tolerancia a particiones.
