# 📘 Tema 04: Fundamentos de Programación

## Índice
- [4.1 Conceptos básicos y pilares POO](#41-conceptos-básicos-y-pilares-poo)
- [4.2 Patrón MVC y DAO, Frameworks JSF, Primefaces y Persistencia de datos](#42-patrón-mvc-y-dao)
- [4.3 API, tipos de APIs y Servicio Rest](#43-api-tipos-de-apis-y-servicio-rest)
- [4.4 Fundamentos del DOM, NodeJS y TypeScript](#44-fundamentos-del-dom-nodejs-y-typescript)
- [4.5 Fundamentos de aplicaciones web SPA con Angular](#45-fundamentos-de-aplicaciones-web-spa-con-angular)
- [4.6 Framework para aplicaciones web back-end (SpringBoot)](#46-framework-para-aplicaciones-web-back-end-springboot)
- [4.7 Frameworks para aplicaciones web front-end](#47-frameworks-para-aplicaciones-web-front-end)
- [4.8 Fundamentos de microservicios y sus características](#48-fundamentos-de-microservicios-y-sus-características)
- [4.9 Patrones de diseño y arquitectura de microservicio](#49-patrones-de-diseño-y-arquitectura-de-microservicio)
- [4.10 Mecanismo de comunicación de microservicios](#410-mecanismo-de-comunicación-de-microservicios)

---

## 4.1 Conceptos básicos y pilares POO

### ¿Qué es la Programación Orientada a Objetos (POO)?
La **POO** es un paradigma de programación que organiza el software en **objetos** que combinan datos (atributos) y comportamiento (métodos).

### Conceptos básicos

| Concepto | Descripción | Ejemplo |
|---|---|---|
| **Clase** | Plantilla o molde para crear objetos | `class Persona { }` |
| **Objeto** | Instancia de una clase | `Persona juan = new Persona();` |
| **Atributo** | Variable que pertenece a un objeto | `nombre`, `edad` |
| **Método** | Función que pertenece a un objeto | `saludar()`, `calcularEdad()` |
| **Constructor** | Método especial para inicializar un objeto | `public Persona(String nombre)` |

### Los 4 pilares de la POO

#### 1. Abstracción
Representar las **características esenciales** de un objeto, ocultando los detalles innecesarios.

```java
// Abstraemos las características esenciales de un Animal
abstract class Animal {
    abstract void hacerSonido();  // Qué hace, no cómo
    abstract void moverse();
}
```

#### 2. Encapsulamiento
**Ocultar** los datos internos del objeto y exponer solo lo necesario a través de métodos (getters/setters).

```java
class CuentaBancaria {
    private double saldo;  // Atributo privado (oculto)

    public double getSaldo() {        // Getter: acceso controlado
        return saldo;
    }

    public void depositar(double monto) {  // Solo se modifica a través de métodos
        if (monto > 0) {
            this.saldo += monto;
        }
    }
}
```

**Modificadores de acceso:**
| Modificador | Clase | Paquete | Subclase | Mundo |
|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ |
| `default` (sin modificador) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

#### 3. Herencia
Una clase (hija) puede **heredar** atributos y métodos de otra clase (padre), reutilizando código.

```java
class Animal {
    String nombre;
    void comer() { System.out.println("Comiendo..."); }
}

class Perro extends Animal {   // Hereda de Animal
    void ladrar() { System.out.println("¡Guau!"); }
}

// Uso:
Perro miPerro = new Perro();
miPerro.nombre = "Rex";   // Heredado de Animal
miPerro.comer();           // Heredado de Animal
miPerro.ladrar();          // Propio de Perro
```

#### 4. Polimorfismo
Un mismo método puede tener **diferentes comportamientos** según el objeto que lo invoca.

```java
class Animal {
    void hacerSonido() { System.out.println("..."); }
}

class Perro extends Animal {
    @Override
    void hacerSonido() { System.out.println("¡Guau!"); }
}

class Gato extends Animal {
    @Override
    void hacerSonido() { System.out.println("¡Miau!"); }
}

// Polimorfismo en acción:
Animal animal1 = new Perro();
Animal animal2 = new Gato();
animal1.hacerSonido();  // ¡Guau!
animal2.hacerSonido();  // ¡Miau!
```

**Tipos de polimorfismo:**
- **Sobrecarga (Overloading):** Mismo nombre, diferentes parámetros (en la misma clase).
- **Sobreescritura (Overriding):** Mismo nombre y parámetros, en clase hija.

### Otros conceptos importantes

| Concepto | Descripción |
|---|---|
| **Interfaz** | Contrato que define métodos que una clase debe implementar. No tiene implementación. |
| **Clase abstracta** | Clase que no se puede instanciar directamente. Puede tener métodos abstractos y concretos. |
| **Sobrecarga** | Varios métodos con el mismo nombre pero diferentes parámetros. |
| **Composición** | Un objeto contiene a otro objeto como atributo ("tiene un"). |

---

## 4.2 Patrón MVC y DAO

### Patrón MVC (Model-View-Controller)

Patrón arquitectónico que separa la aplicación en 3 capas:

```
┌───────────┐     ┌──────────────┐     ┌───────────┐
│   Vista   │ ←→  │ Controlador  │ ←→  │  Modelo   │
│  (View)   │     │ (Controller) │     │  (Model)  │
└───────────┘     └──────────────┘     └───────────┘
  UI/HTML           Lógica de           Datos/BD
  Presentación      negocio             Entidades
```

| Componente | Responsabilidad | Ejemplo |
|---|---|---|
| **Modelo (Model)** | Datos y lógica de negocio | Clases Java, entidades JPA |
| **Vista (View)** | Interfaz de usuario, presentación | JSP, XHTML, HTML |
| **Controlador (Controller)** | Intermediario, recibe peticiones y coordina | Servlets, Managed Beans |

### Patrón DAO (Data Access Object)

Patrón que **separa la lógica de acceso a datos** de la lógica de negocio.

```java
// Interfaz DAO
public interface EmpleadoDAO {
    void crear(Empleado emp);
    Empleado buscarPorId(int id);
    List<Empleado> listarTodos();
    void actualizar(Empleado emp);
    void eliminar(int id);
}

// Implementación
public class EmpleadoDAOImpl implements EmpleadoDAO {
    @Override
    public void crear(Empleado emp) {
        // SQL INSERT INTO empleados...
    }
    // ... otras implementaciones
}
```

### JSF (JavaServer Faces)
- Framework **MVC** para construir interfaces de usuario en aplicaciones Java web.
- Usa **componentes UI** basados en XML (XHTML con Facelets).
- Ciclo de vida: Restore View → Apply Request → Process Validations → Update Model → Invoke Application → Render Response.

### PrimeFaces
- Librería de **componentes UI ricos** para JSF.
- Proporciona: DataTables, Charts, Calendarios, Dialogos, etc.
- Es **responsivo** y con soporte de temas.

```xhtml
<!-- Ejemplo PrimeFaces -->
<p:dataTable value="#{empleadoBean.empleados}" var="emp">
    <p:column headerText="Nombre">#{emp.nombre}</p:column>
    <p:column headerText="Email">#{emp.email}</p:column>
</p:dataTable>
```

### Persistencia de datos (JPA / Hibernate)
- **JPA (Java Persistence API):** Especificación estándar para ORM en Java.
- **Hibernate:** Implementación más popular de JPA.
- **ORM (Object-Relational Mapping):** Mapea objetos Java a tablas de BD.

```java
@Entity
@Table(name = "empleados")
public class Empleado {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "nombre", nullable = false)
    private String nombre;

    @ManyToOne
    @JoinColumn(name = "departamento_id")
    private Departamento departamento;
}
```

---

## 4.3 API, tipos de APIs y Servicio Rest

### ¿Qué es una API?
**API (Application Programming Interface)** es un conjunto de reglas y protocolos que permite que dos aplicaciones se comuniquen entre sí.

```
┌─────────┐     API     ┌─────────┐
│ App A   │ ──────────→ │ App B   │
│(Cliente)│ ←────────── │(Servidor│
└─────────┘  Request/   └─────────┘
             Response
```

### Tipos de APIs

| Tipo | Descripción | Protocolo |
|---|---|---|
| **REST** | Arquitectura basada en recursos y HTTP | HTTP/HTTPS |
| **SOAP** | Protocolo XML más formal y estricto | HTTP, SMTP |
| **GraphQL** | Lenguaje de consultas, el cliente define qué datos quiere | HTTP |
| **gRPC** | Framework de Google, usa Protocol Buffers, alto rendimiento | HTTP/2 |
| **WebSocket** | Comunicación bidireccional en tiempo real | WS/WSS |

### API REST (Representational State Transfer)

#### Principios REST
1. **Arquitectura cliente-servidor**
2. **Sin estado (Stateless):** Cada petición contiene toda la información necesaria.
3. **Cacheable:** Las respuestas pueden ser cacheadas.
4. **Interfaz uniforme:** URLs representan recursos.
5. **Sistema en capas:** El cliente no sabe si conecta al servidor directamente.

#### Métodos HTTP

| Método | Acción | CRUD | Ejemplo |
|---|---|---|---|
| `GET` | Obtener recurso | Read | `GET /api/empleados` |
| `POST` | Crear recurso | Create | `POST /api/empleados` |
| `PUT` | Actualizar recurso completo | Update | `PUT /api/empleados/1` |
| `PATCH` | Actualizar parcialmente | Update | `PATCH /api/empleados/1` |
| `DELETE` | Eliminar recurso | Delete | `DELETE /api/empleados/1` |

#### Códigos de estado HTTP

| Código | Significado |
|---|---|
| **200** | OK - Éxito |
| **201** | Created - Recurso creado |
| **204** | No Content - Éxito sin contenido |
| **400** | Bad Request - Error del cliente |
| **401** | Unauthorized - No autenticado |
| **403** | Forbidden - No autorizado |
| **404** | Not Found - Recurso no encontrado |
| **500** | Internal Server Error - Error del servidor |

#### Ejemplo de respuesta REST (JSON)
```json
{
  "id": 1,
  "nombre": "Juan Pérez",
  "email": "juan@email.com",
  "departamento": {
    "id": 1,
    "nombre": "Tecnología"
  }
}
```

---

## 4.4 Fundamentos del DOM, NodeJS y TypeScript

### DOM (Document Object Model)

El **DOM** es una representación en forma de **árbol** del documento HTML que permite a JavaScript acceder y manipular los elementos de la página.

```
         document
            │
          <html>
         /      \
     <head>    <body>
       |       /    \
    <title>  <h1>   <p>
```

#### Métodos principales del DOM

```javascript
// Seleccionar elementos
document.getElementById("titulo");
document.querySelector(".clase");
document.querySelectorAll("p");

// Modificar contenido
elemento.textContent = "Nuevo texto";
elemento.innerHTML = "<b>HTML</b>";

// Modificar estilos
elemento.style.color = "red";
elemento.classList.add("activo");

// Crear y agregar elementos
const nuevoDiv = document.createElement("div");
document.body.appendChild(nuevoDiv);

// Eventos
boton.addEventListener("click", () => {
    console.log("¡Click!");
});
```

### Node.js

**Node.js** es un entorno de ejecución de JavaScript fuera del navegador, basado en el motor **V8** de Google Chrome.

| Característica | Descripción |
|---|---|
| **No bloqueante (Non-blocking)** | Operaciones I/O asíncronas |
| **Event-driven** | Basado en eventos |
| **Single-threaded** | Un solo hilo con Event Loop |
| **npm** | Gestor de paquetes más grande del mundo |
| **Uso** | APIs, servidores web, herramientas CLI, microservicios |

```javascript
// Servidor HTTP básico en Node.js
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ mensaje: 'Hola Mundo' }));
});

server.listen(3000, () => {
    console.log('Servidor en puerto 3000');
});
```

#### Módulos importantes de Node.js
| Módulo | Uso |
|---|---|
| `express` | Framework web minimalista |
| `mongoose` | ODM para MongoDB |
| `cors` | Manejo de CORS |
| `dotenv` | Variables de entorno |
| `jsonwebtoken` | JWT para autenticación |

### TypeScript

**TypeScript** es un **superconjunto de JavaScript** con tipado estático, desarrollado por Microsoft.

```typescript
// Variables con tipos
let nombre: string = "Juan";
let edad: number = 25;
let activo: boolean = true;
let lista: string[] = ["a", "b", "c"];

// Interfaces
interface Empleado {
    id: number;
    nombre: string;
    email: string;
    salario?: number;  // Opcional
}

// Funciones tipadas
function sumar(a: number, b: number): number {
    return a + b;
}

// Clases
class Persona {
    constructor(
        private nombre: string,
        private edad: number
    ) {}

    saludar(): string {
        return `Hola, soy ${this.nombre}`;
    }
}

// Enums
enum Estado {
    ACTIVO = "ACTIVO",
    INACTIVO = "INACTIVO"
}

// Generics
function obtenerPrimero<T>(lista: T[]): T {
    return lista[0];
}
```

| Ventaja de TypeScript | Descripción |
|---|---|
| **Tipado estático** | Detecta errores en tiempo de desarrollo |
| **Autocompletado** | Mejor soporte en IDEs |
| **Interfaces** | Contratos claros entre módulos |
| **Compatible con JS** | Todo JS válido es TS válido |

---

## 4.5 Fundamentos de aplicaciones web SPA con Angular

### ¿Qué es una SPA?
Una **SPA (Single Page Application)** es una aplicación web que se carga en una sola página HTML, actualizando dinámicamente el contenido sin recargar la página completa.

| Característica | SPA | Tradicional (MPA) |
|---|---|---|
| **Carga de página** | Una vez | Cada navegación |
| **Navegación** | Sin recarga (routing) | Recarga completa |
| **Experiencia** | Fluida, como app nativa | Interrupciones al navegar |
| **SEO** | Más difícil (requiere SSR) | Mejor por defecto |

### Angular

**Angular** es un framework de desarrollo web front-end creado por **Google**, basado en TypeScript.

#### Conceptos fundamentales

| Concepto | Descripción |
|---|---|
| **Componente** | Bloque de construcción básico. Tiene: template (HTML), clase (TS), estilos (CSS). |
| **Módulo (NgModule)** | Agrupa componentes, directivas, pipes y servicios relacionados. |
| **Template** | HTML con extensiones de Angular (directivas, binding). |
| **Servicio** | Clase que encapsula lógica de negocio o acceso a datos. |
| **Directiva** | Extiende el HTML con comportamiento (`*ngIf`, `*ngFor`). |
| **Pipe** | Transforma datos en el template (`date`, `currency`, `uppercase`). |
| **Routing** | Sistema de navegación entre vistas/componentes. |
| **Dependency Injection (DI)** | Angular inyecta automáticamente las dependencias necesarias. |

#### Estructura de un componente Angular

```typescript
// empleado.component.ts
@Component({
    selector: 'app-empleado',
    templateUrl: './empleado.component.html',
    styleUrls: ['./empleado.component.css']
})
export class EmpleadoComponent implements OnInit {
    empleados: Empleado[] = [];

    constructor(private empleadoService: EmpleadoService) {}

    ngOnInit(): void {
        this.empleadoService.listar().subscribe(data => {
            this.empleados = data;
        });
    }
}
```

```html
<!-- empleado.component.html -->
<h2>Lista de Empleados</h2>
<ul>
    <li *ngFor="let emp of empleados">
        {{ emp.nombre }} - {{ emp.email }}
    </li>
</ul>
<p *ngIf="empleados.length === 0">No hay empleados</p>
```

#### Data Binding en Angular

| Tipo | Sintaxis | Dirección |
|---|---|---|
| **Interpolación** | `{{ variable }}` | Componente → Vista |
| **Property Binding** | `[propiedad]="valor"` | Componente → Vista |
| **Event Binding** | `(evento)="metodo()"` | Vista → Componente |
| **Two-Way Binding** | `[(ngModel)]="variable"` | Bidireccional |

#### Ciclo de vida de un componente Angular

| Hook | Momento |
|---|---|
| `ngOnInit()` | Después de inicializar el componente |
| `ngOnChanges()` | Cuando cambian los inputs |
| `ngOnDestroy()` | Antes de destruir el componente |
| `ngAfterViewInit()` | Después de renderizar la vista |

---

## 4.6 Framework para aplicaciones web back-end (SpringBoot)

### ¿Qué es Spring Boot?
**Spring Boot** es un framework de Java que simplifica la creación de aplicaciones Spring, con configuración automática y servidor embebido.

### Características principales

| Característica | Descripción |
|---|---|
| **Auto-configuración** | Configura automáticamente beans basándose en las dependencias |
| **Servidor embebido** | Tomcat incluido, no necesita servidor externo |
| **Starter dependencies** | Paquetes predefinidos (spring-boot-starter-web, etc.) |
| **Actuator** | Monitoreo y métricas de la aplicación |
| **Spring Data JPA** | Simplifica acceso a base de datos |

### Arquitectura por capas en Spring Boot

```
┌────────────────────────┐
│     Controller         │  ← Recibe peticiones HTTP
├────────────────────────┤
│     Service            │  ← Lógica de negocio
├────────────────────────┤
│     Repository (DAO)   │  ← Acceso a datos
├────────────────────────┤
│     Entity (Model)     │  ← Entidades/Tablas
└────────────────────────┘
```

#### Ejemplo completo

```java
// Entity
@Entity
@Table(name = "empleados")
public class Empleado {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nombre;
    private String email;
    private Double salario;
    // getters y setters
}

// Repository
@Repository
public interface EmpleadoRepository extends JpaRepository<Empleado, Long> {
    List<Empleado> findByNombre(String nombre);
}

// Service
@Service
public class EmpleadoService {
    @Autowired
    private EmpleadoRepository repository;

    public List<Empleado> listar() {
        return repository.findAll();
    }

    public Empleado guardar(Empleado emp) {
        return repository.save(emp);
    }
}

// Controller
@RestController
@RequestMapping("/api/empleados")
public class EmpleadoController {
    @Autowired
    private EmpleadoService service;

    @GetMapping
    public List<Empleado> listar() {
        return service.listar();
    }

    @PostMapping
    public Empleado crear(@RequestBody Empleado emp) {
        return service.guardar(emp);
    }

    @GetMapping("/{id}")
    public Empleado obtener(@PathVariable Long id) {
        return service.buscarPorId(id);
    }

    @DeleteMapping("/{id}")
    public void eliminar(@PathVariable Long id) {
        service.eliminar(id);
    }
}
```

### Anotaciones importantes de Spring Boot

| Anotación | Uso |
|---|---|
| `@SpringBootApplication` | Clase principal de la aplicación |
| `@RestController` | Controlador REST |
| `@RequestMapping` | Ruta base del controlador |
| `@GetMapping`, `@PostMapping`, etc. | Mapear métodos HTTP |
| `@Autowired` | Inyección de dependencias |
| `@Service` | Capa de lógica de negocio |
| `@Repository` | Capa de acceso a datos |
| `@Entity` | Clase que mapea a una tabla |
| `@PathVariable` | Captura variable de la URL |
| `@RequestBody` | Captura cuerpo de la petición |

---

## 4.7 Frameworks para aplicaciones web front-end

### Bootstrap
- Framework **CSS** más popular del mundo.
- Proporciona un **sistema de grid** de 12 columnas responsivo.
- Componentes listos: botones, modales, nav bars, cards, tablas.

```html
<!-- Grid responsivo Bootstrap -->
<div class="container">
    <div class="row">
        <div class="col-md-6">Columna 1</div>
        <div class="col-md-6">Columna 2</div>
    </div>
</div>

<!-- Breakpoints: xs, sm, md, lg, xl, xxl -->
```

### Angular Material
- Librería de componentes UI para Angular basada en **Material Design de Google**.
- Componentes: buttons, cards, tables, dialogs, forms, toolbars.

```typescript
// Importar módulos de Angular Material
import { MatTableModule } from '@angular/material/table';
import { MatButtonModule } from '@angular/material/button';
import { MatDialogModule } from '@angular/material/dialog';
```

```html
<!-- Tabla con Angular Material -->
<mat-table [dataSource]="empleados">
    <ng-container matColumnDef="nombre">
        <mat-header-cell *matHeaderCellDef>Nombre</mat-header-cell>
        <mat-cell *matCellDef="let emp">{{ emp.nombre }}</mat-cell>
    </ng-container>
</mat-table>
```

### PrimeNG
- Librería de **componentes UI ricos** para Angular (versión Angular de PrimeFaces).
- +80 componentes: DataTable, Calendar, Chart, Tree, Editor, etc.

```html
<!-- Tabla con PrimeNG -->
<p-table [value]="empleados">
    <ng-template pTemplate="header">
        <tr>
            <th>Nombre</th>
            <th>Email</th>
        </tr>
    </ng-template>
    <ng-template pTemplate="body" let-emp>
        <tr>
            <td>{{ emp.nombre }}</td>
            <td>{{ emp.email }}</td>
        </tr>
    </ng-template>
</p-table>
```

### Comparación rápida

| Aspecto | Bootstrap | Angular Material | PrimeNG |
|---|---|---|---|
| **Ecosistema** | Cualquier framework | Solo Angular | Solo Angular |
| **Diseño** | Genérico | Material Design | Propio/Temable |
| **Componentes** | Básicos | Intermedios | Muy ricos |
| **Personalización** | Alta (Sass) | Temas personalizados | Temas variados |

---

## 4.8 Fundamentos de microservicios y sus características

### Monolito vs Microservicios

```
Monolito:                      Microservicios:
┌──────────────────┐           ┌────┐ ┌────┐ ┌────┐
│  UI + Negocio +  │           │ MS │ │ MS │ │ MS │
│  Datos + Auth    │    vs     │ 1  │ │ 2  │ │ 3  │
│  TODO JUNTO      │           └──┬─┘ └──┬─┘ └──┬─┘
└──────────────────┘              │      │      │
                                  ▼      ▼      ▼
                                BD 1   BD 2   BD 3
```

### Características de los microservicios

| Característica | Descripción |
|---|---|
| **Independientes** | Cada servicio se despliega, escala y actualiza independientemente |
| **Un solo propósito** | Cada servicio realiza una función específica |
| **Base de datos propia** | Cada servicio tiene su propia BD (Database per Service) |
| **Comunicación por API** | Se comunican mediante REST, mensajería, gRPC |
| **Despliegue independiente** | Se puede desplegar un servicio sin afectar a los demás |
| **Tecnología heterogénea** | Cada servicio puede usar diferente lenguaje/tecnología |
| **Equipos autónomos** | Cada equipo gestiona uno o más microservicios |
| **Tolerante a fallos** | Si un servicio falla, los demás siguen funcionando |

### Comparación Monolito vs Microservicios

| Aspecto | Monolito | Microservicios |
|---|---|---|
| **Despliegue** | Todo junto | Independiente por servicio |
| **Escalabilidad** | Vertical (todo) | Horizontal (por servicio) |
| **Complejidad** | Baja al inicio | Alta (red, comunicación) |
| **Tecnología** | Una sola | Múltiples posibles |
| **Base de datos** | Una compartida | Una por servicio |
| **Testing** | Más simple | Más complejo (integración) |
| **Equipo** | Un equipo grande | Equipos pequeños autónomos |

---

## 4.9 Patrones de diseño y arquitectura de microservicio

### Patrones de diseño principales

| Patrón | Descripción |
|---|---|
| **API Gateway** | Punto de entrada único para todas las peticiones. Enruta a los microservicios correspondientes. |
| **Service Discovery** | Los servicios se registran y descubren automáticamente (Eureka, Consul). |
| **Circuit Breaker** | Evita llamadas a servicios que están fallando. Si falla X veces, se "abre" el circuito y retorna fallback. |
| **Load Balancer** | Distribuye la carga entre múltiples instancias de un servicio. |
| **Config Server** | Centraliza la configuración de todos los microservicios. |
| **Event Sourcing** | Almacena los cambios de estado como una secuencia de eventos. |
| **CQRS** | Separa las operaciones de lectura (Query) de las de escritura (Command). |
| **Saga** | Gestiona transacciones distribuidas entre múltiples servicios. |
| **Bulkhead** | Aísla servicios para que el fallo de uno no afecte a otros. |
| **Sidecar** | Componente auxiliar desplegado junto al servicio principal (logging, proxy). |

### Arquitectura típica de microservicios

```
                    ┌──────────────┐
     Clientes ────→ │  API Gateway │
                    └──────┬───────┘
                           │
            ┌──────────────┼──────────────┐
            ▼              ▼              ▼
     ┌────────────┐ ┌────────────┐ ┌────────────┐
     │ MS Usuarios│ │ MS Pedidos │ │ MS Pagos   │
     │   (Java)   │ │  (Node.js) │ │  (Python)  │
     ├────────────┤ ├────────────┤ ├────────────┤
     │  MySQL     │ │  MongoDB   │ │ PostgreSQL │
     └────────────┘ └────────────┘ └────────────┘
            ↕              ↕              ↕
         ┌──────────────────────────────────┐
         │        Message Broker            │
         │      (RabbitMQ / Kafka)          │
         └──────────────────────────────────┘
```

### Spring Cloud (Implementación en Java)

| Componente | Tecnología |
|---|---|
| **API Gateway** | Spring Cloud Gateway |
| **Service Discovery** | Netflix Eureka |
| **Circuit Breaker** | Resilience4j |
| **Config Server** | Spring Cloud Config |
| **Load Balancer** | Spring Cloud LoadBalancer |

---

## 4.10 Mecanismo de comunicación de microservicios

### Comunicación síncrona vs asíncrona

| Tipo | Descripción | Tecnología | Cuando usar |
|---|---|---|---|
| **Síncrona** | El servicio espera respuesta inmediata | REST, gRPC | Cuando se necesita respuesta inmediata |
| **Asíncrona** | El servicio envía mensaje y no espera | RabbitMQ, Kafka | Cuando no se necesita respuesta inmediata |

### Orquestación

Un **servicio central (orquestador)** coordina y dirige las interacciones entre los servicios.

```
           ┌──────────────┐
           │ Orquestador  │
           │  (Servicio   │
           │   Central)   │
           └──────┬───────┘
          ┌───────┼───────┐
          ▼       ▼       ▼
       ┌────┐  ┌────┐  ┌────┐
       │ S1 │  │ S2 │  │ S3 │
       └────┘  └────┘  └────┘
```

| Aspecto | Detalle |
|---|---|
| **Control** | Centralizado en el orquestador |
| **Flujo** | El orquestador llama a cada servicio en orden |
| **Ventaja** | Fácil de entender y depurar. Flujo claro. |
| **Desventaja** | Punto único de fallo. Acoplamiento con el orquestador. |
| **Ejemplo** | Proceso de compra: Orquestador → Validar stock → Procesar pago → Enviar notificación |
| **Herramientas** | Camunda, Netflix Conductor |

### Coreografía

Cada servicio **reacciona a eventos** publicados por otros servicios, sin un coordinador central.

```
       ┌────┐  evento  ┌────┐  evento  ┌────┐
       │ S1 │ ───────→ │ S2 │ ───────→ │ S3 │
       └────┘          └────┘          └────┘
           ↑                               │
           └───────────── evento ──────────┘
```

| Aspecto | Detalle |
|---|---|
| **Control** | Descentralizado, cada servicio decide |
| **Flujo** | Basado en eventos publicados/suscritos |
| **Ventaja** | Sin punto único de fallo. Mayor desacoplamiento. |
| **Desventaja** | Difícil de rastrear el flujo completo. Complejidad en debugging. |
| **Ejemplo** | Pedido creado (evento) → Servicio Stock escucha → Stock reservado (evento) → Servicio Pagos escucha |
| **Herramientas** | Apache Kafka, RabbitMQ, Amazon SNS/SQS |

### Comparación directa

| Criterio | Orquestación | Coreografía |
|---|---|---|
| **Control** | Centralizado | Distribuido |
| **Acoplamiento** | Mayor | Menor |
| **Complejidad** | Baja | Alta |
| **Escalabilidad** | Limitada por orquestador | Alta |
| **Trazabilidad** | Fácil | Difícil |
| **Tolerancia a fallos** | Punto único | Más resiliente |

---

## 📝 Preguntas frecuentes de examen

1. **¿Cuáles son los 4 pilares de la POO?**
   → Abstracción, Encapsulamiento, Herencia, Polimorfismo.

2. **¿Qué es el patrón MVC?**
   → Modelo-Vista-Controlador. Separa datos, presentación y lógica.

3. **¿Qué es REST?**
   → Estilo arquitectónico para APIs basado en recursos y métodos HTTP.

4. **¿Cuáles son los métodos HTTP principales?**
   → GET, POST, PUT, PATCH, DELETE.

5. **¿Qué es un microservicio?**
   → Servicio independiente con un solo propósito que se despliega y escala de forma autónoma.

6. **¿Cuál es la diferencia entre Orquestación y Coreografía?**
   → Orquestación: control centralizado. Coreografía: control distribuido por eventos.

7. **¿Qué es TypeScript?**
   → Superconjunto de JavaScript con tipado estático, desarrollado por Microsoft.

8. **¿Qué es Angular?**
   → Framework de Google para construir SPAs, basado en TypeScript.
