# 📘 Tema 08: Inteligencia de Negocios

## Índice
- [8.1 Procesamiento de datos: ETL](#81-procesamiento-de-datos-etl)
- [8.2 Google Sheets para análisis y visualización de datos](#82-google-sheets-para-análisis-y-visualización-de-datos)
- [8.3 Herramientas: PowerBI, Tableau y QlikSense](#83-herramientas-powerbi-tableau-y-qliksense)

---

## 8.1 Procesamiento de datos: ETL

### ¿Qué es Business Intelligence (BI)?
**Inteligencia de Negocios** es el conjunto de estrategias, tecnologías y prácticas para **transformar datos en información útil** para la toma de decisiones empresariales.

### Componentes de un sistema de BI

```
Fuentes de datos → ETL → Data Warehouse → Análisis → Visualización
 (BD, Excel,       │     (Almacén de       │      (Dashboards,
  APIs, CSV)        │      datos)            │       Reportes)
                    ▼
            Extract, Transform, Load
```

### ¿Qué es ETL?

**ETL (Extract, Transform, Load)** es el proceso de mover datos desde múltiples fuentes a un almacén de datos centralizado.

| Fase | Descripción | Ejemplo |
|---|---|---|
| **Extract (Extraer)** | Obtener datos de diversas fuentes | Leer datos de MySQL, Excel, APIs, CSV |
| **Transform (Transformar)** | Limpiar, validar, formatear y enriquecer datos | Eliminar duplicados, estandarizar fechas, calcular KPIs |
| **Load (Cargar)** | Almacenar los datos transformados en el destino | Insertar en Data Warehouse |

### Tipos de carga

| Tipo | Descripción |
|---|---|
| **Full Load** | Se carga toda la data desde cero cada vez |
| **Incremental Load** | Solo se cargan los datos nuevos o modificados |
| **CDC (Change Data Capture)** | Detectar cambios en la fuente y replicarlos |

### Data Warehouse vs Data Lake

| Aspecto | Data Warehouse | Data Lake |
|---|---|---|
| **Tipo de datos** | Estructurados | Estructurados, semi y no estructurados |
| **Esquema** | Schema-on-write (antes de cargar) | Schema-on-read (al consultar) |
| **Procesamiento** | ETL | ELT (Extract, Load, Transform) |
| **Usuarios** | Analistas de negocio | Data scientists, data engineers |
| **Costo** | Mayor | Menor (almacenamiento en la nube) |
| **Herramientas** | BigQuery, Redshift, Snowflake | S3, Azure Data Lake, GCS |

### Otros conceptos clave

| Concepto | Descripción |
|---|---|
| **Data Mart** | Subconjunto de un Data Warehouse enfocado en un área (ventas, RRHH) |
| **OLAP** | Online Analytical Processing – Análisis multidimensional (cubos) |
| **OLTP** | Online Transaction Processing – Operaciones transaccionales del día a día |
| **KPI** | Key Performance Indicator – Indicador clave de rendimiento |
| **Dimensión** | Contexto del dato (tiempo, región, producto) |
| **Hecho (Fact)** | Medida numérica (ventas, cantidades, ingresos) |
| **Modelo Estrella** | Tabla de hechos central rodeada de tablas de dimensiones |

### Modelo Estrella (Star Schema)

```
                ┌──────────┐
                │ Dim_Tiempo│
                └─────┬────┘
                      │
┌──────────┐   ┌──────┴──────┐   ┌──────────┐
│Dim_Producto│──│ Fact_Ventas │──│Dim_Cliente │
└──────────┘   └──────┬──────┘   └──────────┘
                      │
                ┌─────┴────┐
                │Dim_Región │
                └──────────┘
```

### Herramientas ETL

| Herramienta | Descripción |
|---|---|
| **Talend** | Open source, interfaz gráfica drag & drop |
| **Apache NiFi** | Flujos de datos en tiempo real |
| **Informatica** | Enterprise, líder del mercado |
| **AWS Glue** | ETL serverless de AWS |
| **SSIS** | SQL Server Integration Services (Microsoft) |
| **Python (pandas)** | Scripts personalizados de ETL |

---

## 8.2 Google Sheets para análisis y visualización de datos

### Google Sheets como herramienta de BI

Google Sheets es una herramienta accesible y colaborativa para **análisis básico de datos**.

### Funciones importantes para análisis

| Función | Descripción | Ejemplo |
|---|---|---|
| `SUMA` / `SUM` | Sumar valores | `=SUMA(A1:A100)` |
| `PROMEDIO` / `AVERAGE` | Calcular promedio | `=PROMEDIO(B1:B50)` |
| `CONTAR.SI` / `COUNTIF` | Contar con condición | `=CONTAR.SI(C:C,"Lima")` |
| `SUMAR.SI` / `SUMIF` | Sumar con condición | `=SUMAR.SI(A:A,"Producto A",B:B)` |
| `BUSCARV` / `VLOOKUP` | Buscar en tabla | `=BUSCARV(D2,Tabla,2,0)` |
| `BUSCARX` / `XLOOKUP` | Búsqueda flexible | `=BUSCARX(D2,A:A,B:B)` |
| `SI` / `IF` | Condicional | `=SI(A1>100,"Alto","Bajo")` |
| `IMPORTRANGE` | Importar de otro Sheet | `=IMPORTRANGE("url","Hoja1!A:C")` |
| `QUERY` | Consultas tipo SQL | `=QUERY(A:D,"SELECT A, SUM(D) GROUP BY A")` |
| `UNIQUE` | Valores únicos | `=UNIQUE(A2:A100)` |

### Tablas Dinámicas (Pivot Tables)
- Resumir grandes cantidades de datos
- Filas, Columnas, Valores (SUM, COUNT, AVG) y Filtros
- Ideal para análisis exploratorio rápido

### Gráficos en Google Sheets
| Tipo | Uso |
|---|---|
| **Barras / Columnas** | Comparar categorías |
| **Líneas** | Tendencias en el tiempo |
| **Circular (Pie)** | Proporción del todo |
| **Dispersión (Scatter)** | Relación entre 2 variables |
| **Área** | Evolución acumulada |
| **Scorecards** | Mostrar un KPI individual |

---

## 8.3 Herramientas: PowerBI, Tableau y QlikSense

### Power BI (Microsoft)

| Aspecto | Descripción |
|---|---|
| **¿Qué es?** | Herramienta de BI de Microsoft para crear dashboards interactivos |
| **Componentes** | Power BI Desktop (crear), Power BI Service (publicar), Power BI Mobile |
| **Lenguaje** | DAX (Data Analysis Expressions) para fórmulas y medidas |
| **Conectores** | SQL Server, Excel, CSV, APIs, SharePoint, SAP, etc. |
| **ETL Interno** | Power Query (editor de transformación de datos) |
| **Modelo de datos** | Modelo relacional con relaciones entre tablas |
| **Precio** | Versión gratuita (Desktop) + Pro ($10/mes) + Premium |

#### Ejemplo DAX
```
Ventas Totales = SUM(Ventas[Monto])
Margen% = DIVIDE(SUM(Ventas[Ganancia]), SUM(Ventas[Ingreso]))
Ventas Año Anterior = CALCULATE(SUM(Ventas[Monto]), SAMEPERIODLASTYEAR(Calendario[Fecha]))
```

#### Proceso en Power BI
1. **Conectar** a fuentes de datos (Get Data)
2. **Transformar** datos con Power Query
3. **Modelar** relaciones entre tablas
4. **Visualizar** con gráficos interactivos
5. **Publicar** al servicio web

### Tableau

| Aspecto | Descripción |
|---|---|
| **¿Qué es?** | Herramienta de visualización de datos líder del mercado |
| **Fortaleza** | Visualizaciones avanzadas con drag & drop intuitivo |
| **Componentes** | Tableau Desktop, Tableau Server, Tableau Online, Tableau Public |
| **Conectores** | Bases de datos, archivos, APIs, servicios en la nube |
| **Concepto clave** | Worksheets → Dashboards → Stories |
| **Precio** | Tableau Public (gratis), Creator ($70/mes), Explorer, Viewer |

#### Conceptos Tableau
| Concepto | Descripción |
|---|---|
| **Worksheet** | Lienzo donde se crea una visualización |
| **Dashboard** | Combina múltiples worksheets en una vista |
| **Story** | Secuencia de dashboards que cuenta una narrativa |
| **Dimensión** | Campo categórico (región, producto) → color azul |
| **Medida** | Campo numérico (ventas, cantidad) → color verde |
| **Pill (pastilla)** | Los campos que se arrastran a filas, columnas, filtros |

### QlikSense

| Aspecto | Descripción |
|---|---|
| **¿Qué es?** | Plataforma de BI con motor asociativo (Qlik Associative Engine) |
| **Fortaleza** | Motor asociativo que permite explorar datos libremente sin rutas predefinidas |
| **Componentes** | Qlik Sense Desktop, Qlik Sense Enterprise, Qlik Cloud |
| **Concepto clave** | Motor asociativo: muestra relaciones entre datos, resaltando asociados (verde) y no asociados (gris) |
| **Self-service** | Los usuarios crean sus propias visualizaciones |

### Comparación de herramientas BI

| Aspecto | Power BI | Tableau | QlikSense |
|---|---|---|---|
| **Empresa** | Microsoft | Salesforce | Qlik |
| **Fortaleza** | Integración Microsoft, precio | Visualizaciones avanzadas | Motor asociativo |
| **ETL interno** | Power Query | Tableau Prep | Script de carga |
| **Curva aprendizaje** | Media | Media-Alta | Media |
| **Precio** | El más económico | El más caro | Intermedio |
| **Conectores** | Excelentes (ecosistema MS) | Muy buenos | Buenos |
| **Cloud** | Power BI Service | Tableau Online | Qlik Cloud |
| **Mobile** | ✅ | ✅ | ✅ |

---

## 📝 Preguntas frecuentes de examen

1. **¿Qué es ETL?** → Extract, Transform, Load – proceso para mover datos a un Data Warehouse.
2. **¿Cuál es la diferencia entre OLAP y OLTP?** → OLAP: análisis; OLTP: transacciones.
3. **¿Qué es un Data Warehouse?** → Almacén centralizado de datos estructurados para análisis.
4. **¿Qué es el Modelo Estrella?** → Tabla de hechos central rodeada de tablas de dimensiones.
5. **¿Qué es DAX en Power BI?** → Lenguaje de fórmulas para crear medidas y cálculos.
6. **¿Cuál es la fortaleza de Tableau?** → Visualizaciones avanzadas con interfaz intuitiva.
7. **¿Qué hace único a QlikSense?** → Su motor asociativo para exploración libre de datos.
