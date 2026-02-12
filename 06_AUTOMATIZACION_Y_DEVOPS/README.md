# 📘 Tema 06: Automatización y DevOps

## Índice
- [6.1 Fundamentos sobre DevOps](#61-fundamentos-sobre-devops)
- [6.2 Buenas prácticas en un entorno DevOps](#62-buenas-prácticas-en-un-entorno-devops)
- [6.3 Automatización del testing en DevOps](#63-automatización-del-testing-en-devops)
- [6.4 Infraestructura como Código (IaC)](#64-infraestructura-como-código-iac)
- [6.5 Pruebas Unitarias (jUnit) y calidad de código (SonarQube)](#65-pruebas-unitarias-junit-y-calidad-de-código-sonarqube)
- [6.6 Pruebas de front-end (Selenium) y rendimiento (jMeter)](#66-pruebas-de-front-end-selenium-y-rendimiento-jmeter)
- [6.7 Pruebas de Seguridad (BurpSuite)](#67-pruebas-de-seguridad-burpsuite)
- [6.8 Aplicación de DevOps en Proyectos de Responsabilidad Social](#68-aplicación-de-devops-en-proyectos-de-responsabilidad-social)

---

## 6.1 Fundamentos sobre DevOps

### ¿Qué es DevOps?
**DevOps** es una cultura, conjunto de prácticas y herramientas que **une Development (Dev) y Operations (Ops)** para acortar el ciclo de vida del desarrollo de software y entregar valor continuamente.

### Principios CALMS
| Principio | Descripción |
|---|---|
| **C**ultura | Colaboración entre Dev y Ops |
| **A**utomatización | Automatizar procesos repetitivos |
| **L**ean | Eliminar desperdicios, flujo de valor continuo |
| **M**edición | Métricas para mejorar continuamente |
| **S**haring | Compartir conocimiento y responsabilidad |

### Ciclo de vida DevOps (Infinity Loop)

```
    Plan → Code → Build → Test
     ↑                       ↓
  Monitor ← Operate ← Deploy ← Release
```

| Fase | Descripción | Herramientas |
|---|---|---|
| **Plan** | Planificación del trabajo | Jira, Trello, Azure Boards |
| **Code** | Desarrollo de código | Git, GitHub, GitLab, VS Code |
| **Build** | Compilación y empaquetado | Maven, Gradle, npm |
| **Test** | Pruebas automatizadas | JUnit, Selenium, jMeter |
| **Release** | Preparar para producción | Jenkins, GitLab CI |
| **Deploy** | Despliegue en producción | Docker, Kubernetes, Ansible |
| **Operate** | Gestión de infraestructura | Terraform, AWS CloudFormation |
| **Monitor** | Monitoreo y alertas | Prometheus, Grafana, ELK |

### CI/CD

| Concepto | Descripción |
|---|---|
| **CI (Integración Continua)** | Integrar código frecuentemente al repositorio + ejecutar pruebas automáticas en cada commit |
| **CD (Entrega Continua)** | Automatizar el proceso de release hasta staging, listo para producción |
| **CD (Despliegue Continuo)** | Despliegue automático a producción sin intervención manual |

```
CI:     Code → Build → Test (automático en cada commit)
CD:     CI → Release → Deploy to Staging (automático)
CD++:   CI → Release → Deploy to Production (automático)
```

---

## 6.2 Buenas prácticas en un entorno DevOps

| Práctica | Descripción |
|---|---|
| **Control de versiones** | Todo el código en Git. Branches, pull requests, code reviews. |
| **Automatización de builds** | Compilación automática con cada cambio (Jenkins, GitHub Actions) |
| **Testing automatizado** | Ejecutar pruebas en cada commit |
| **Infrastructure as Code** | Infraestructura definida en archivos de código |
| **Monitoreo continuo** | Alertas proactivas, dashboards |
| **Feedback loops cortos** | Detectar errores lo antes posible |
| **Cultura blameless** | Sin culpables, enfocarse en mejora |
| **Feature flags** | Activar/desactivar features sin redesplegar |
| **Blue-Green Deployment** | Dos entornos idénticos para cero downtime |
| **Canary Deployment** | Desplegar a un porcentaje pequeño de usuarios primero |
| **Trunk-based development** | Commits frecuentes a la rama principal |

### Estrategias de despliegue

| Estrategia | Descripción |
|---|---|
| **Rolling** | Actualizar instancias gradualmente |
| **Blue-Green** | Dos entornos: Blue (actual) y Green (nueva versión). Switch instantáneo. |
| **Canary** | Desplegar nueva versión al 5-10% de usuarios, luego al 100% |
| **A/B Testing** | Dos versiones para comparar cuál funciona mejor |

---

## 6.3 Automatización del testing en DevOps

### Pirámide de testing

```
         /\
        /  \     UI / E2E Tests (pocas, lentas)
       /────\
      /      \   Integration Tests
     /────────\
    /          \  Unit Tests (muchas, rápidas)
   /────────────\
```

### Pipeline de CI/CD con Tests

```
Commit → Build → Unit Tests → Integration Tests → Deploy Staging → E2E Tests → Deploy Prod
```

### Herramientas de automatización

| Tipo | Herramienta | Uso |
|---|---|---|
| **CI/CD** | Jenkins | Servidor de automatización open source |
| **CI/CD** | GitHub Actions | CI/CD integrado en GitHub |
| **CI/CD** | GitLab CI/CD | CI/CD integrado en GitLab |
| **Unit Test** | JUnit | Pruebas unitarias en Java |
| **Front-end** | Selenium | Automatización de navegador |
| **Performance** | JMeter | Pruebas de carga |
| **Seguridad** | BurpSuite | Pruebas de seguridad web |
| **Calidad** | SonarQube | Análisis de calidad de código |

### Ejemplo de GitHub Actions

```yaml
name: CI Pipeline
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Java
        uses: actions/setup-java@v3
        with:
          java-version: '17'
      - name: Build
        run: mvn clean package
      - name: Test
        run: mvn test
      - name: SonarQube
        run: mvn sonar:sonar
```

---

## 6.4 Infraestructura como Código (IaC)

### ¿Qué es IaC?
**Infrastructure as Code (IaC)** es la práctica de gestionar y aprovisionar infraestructura mediante archivos de código en lugar de procesos manuales.

### Beneficios
- **Reproducibilidad:** Crear el mismo entorno cada vez
- **Versionamiento:** Historial de cambios con Git
- **Automatización:** Provisionar en minutos, no horas
- **Consistencia:** Eliminar errores humanos

### Herramientas principales

| Herramienta | Tipo | Descripción |
|---|---|---|
| **Terraform** | Aprovisionamiento | Multi-cloud, declarativo (HashiCorp) |
| **Ansible** | Configuración | Agentless, basado en YAML playbooks |
| **AWS CloudFormation** | Aprovisionamiento | Específico para AWS |
| **Puppet** | Configuración | Agente en cada nodo |
| **Chef** | Configuración | Basado en Ruby |

### Ejemplo Terraform
```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbf"
  instance_type = "t2.micro"
  tags = {
    Name = "MiServidor"
  }
}
```

### Ejemplo Ansible
```yaml
- hosts: webservers
  tasks:
    - name: Instalar nginx
      apt:
        name: nginx
        state: present
    - name: Iniciar nginx
      service:
        name: nginx
        state: started
```

---

## 6.5 Pruebas Unitarias (jUnit) y calidad de código (SonarQube)

### JUnit (Pruebas Unitarias)

**JUnit** es el framework estándar para pruebas unitarias en Java. Verifica que **cada unidad** (método/clase) funcione correctamente de forma aislada.

#### Anotaciones JUnit 5

| Anotación | Descripción |
|---|---|
| `@Test` | Marca un método como prueba |
| `@BeforeEach` | Se ejecuta antes de cada test |
| `@AfterEach` | Se ejecuta después de cada test |
| `@BeforeAll` | Se ejecuta una vez antes de todos los tests |
| `@DisplayName` | Nombre legible para el test |
| `@Disabled` | Desactiva un test |

#### Ejemplo JUnit
```java
class CalculadoraTest {
    private Calculadora calc;

    @BeforeEach
    void setUp() {
        calc = new Calculadora();
    }

    @Test
    @DisplayName("Suma de dos números positivos")
    void testSuma() {
        assertEquals(5, calc.sumar(2, 3));
    }

    @Test
    void testDivisionPorCero() {
        assertThrows(ArithmeticException.class, 
            () -> calc.dividir(10, 0));
    }
}
```

#### Assertions comunes
```java
assertEquals(esperado, actual);
assertNotEquals(a, b);
assertTrue(condicion);
assertFalse(condicion);
assertNull(objeto);
assertNotNull(objeto);
assertThrows(Excepcion.class, () -> metodo());
```

### SonarQube (Calidad de Código)

**SonarQube** analiza el código fuente para detectar problemas de calidad.

| Métrica | Descripción |
|---|---|
| **Bugs** | Errores potenciales en el código |
| **Vulnerabilities** | Problemas de seguridad |
| **Code Smells** | Código que funciona pero es difícil de mantener |
| **Coverage** | % del código cubierto por pruebas unitarias |
| **Duplications** | % de código duplicado |
| **Technical Debt** | Tiempo estimado para corregir todos los code smells |

#### Quality Gate
Conjunto de condiciones que el código debe cumplir:
- Coverage > 80%
- Duplications < 3%
- 0 Bugs críticos
- 0 Vulnerabilidades

---

## 6.6 Pruebas de front-end (Selenium) y rendimiento (jMeter)

### Selenium

**Selenium** automatiza navegadores web para pruebas de interfaz de usuario (UI/E2E).

#### Componentes
| Componente | Descripción |
|---|---|
| **Selenium WebDriver** | API para controlar el navegador programáticamente |
| **Selenium IDE** | Plugin de grabación/reproducción para el navegador |
| **Selenium Grid** | Ejecución paralela en múltiples máquinas/navegadores |

#### Ejemplo con Java
```java
WebDriver driver = new ChromeDriver();
driver.get("https://miapp.com/login");

// Localizar elementos e interactuar
driver.findElement(By.id("username")).sendKeys("admin");
driver.findElement(By.id("password")).sendKeys("12345");
driver.findElement(By.id("loginBtn")).click();

// Verificar resultado
String titulo = driver.findElement(By.tagName("h1")).getText();
assertEquals("Dashboard", titulo);

driver.quit();
```

### Apache JMeter

**JMeter** es una herramienta para pruebas de **carga y rendimiento**.

| Tipo de prueba | Descripción |
|---|---|
| **Carga (Load)** | Simula N usuarios concurrentes |
| **Estrés (Stress)** | Incrementa carga hasta que falla |
| **Resistencia (Soak)** | Carga sostenida por largo tiempo |
| **Pico (Spike)** | Incremento repentino de usuarios |

#### Métricas que mide JMeter
- **Throughput:** Peticiones por segundo
- **Response Time:** Tiempo de respuesta promedio
- **Error Rate:** Porcentaje de errores
- **Latency:** Tiempo hasta el primer byte

---

## 6.7 Pruebas de Seguridad (BurpSuite)

**BurpSuite** es una herramienta para pruebas de seguridad de aplicaciones web.

### Funcionalidades principales

| Herramienta | Descripción |
|---|---|
| **Proxy** | Intercepta y modifica tráfico HTTP entre navegador y servidor |
| **Scanner** | Análisis automático de vulnerabilidades |
| **Intruder** | Ataques personalizados (fuerza bruta, inyección) |
| **Repeater** | Reenviar y modificar peticiones manualmente |
| **Decoder** | Codificar/decodificar datos (Base64, URL, HTML) |

### Vulnerabilidades comunes (OWASP Top 10)
1. **Inyección SQL** – Insertar código SQL malicioso
2. **XSS** – Inyectar scripts en páginas web
3. **Autenticación rota** – Debilidades en login
4. **CSRF** – Peticiones falsificadas
5. **Exposición de datos sensibles**

---

## 6.8 Aplicación de DevOps en Proyectos de Responsabilidad Social

### Cómo aplicar DevOps en proyectos sociales

| Práctica | Aplicación |
|---|---|
| **CI/CD** | Entregas rápidas de software para comunidades |
| **IaC** | Infraestructura reproducible y de bajo costo (cloud) |
| **Monitoreo** | Asegurar disponibilidad del servicio |
| **Automatización** | Reducir costos operativos con scripts |
| **Colaboración** | Equipos multidisciplinarios trabajando juntos |
| **Docker** | Despliegue fácil en infraestructura limitada |
| **Testing** | Garantizar calidad incluso con recursos limitados |

### Beneficios para proyectos sociales
- **Reducción de costos** mediante automatización
- **Mayor calidad** con testing continuo
- **Entregas frecuentes** de valor a la comunidad
- **Escalabilidad** con cloud computing

---

## 📝 Preguntas frecuentes de examen

1. **¿Qué es DevOps?** → Cultura y prácticas que unen Development y Operations.
2. **¿Qué es CI/CD?** → CI: integrar y testear automáticamente. CD: desplegar automáticamente.
3. **¿Qué es IaC?** → Gestionar infraestructura mediante código versionado.
4. **¿Para qué sirve JUnit?** → Pruebas unitarias en Java.
5. **¿Qué mide SonarQube?** → Bugs, vulnerabilidades, code smells, coverage, duplicaciones.
6. **¿Qué hace Selenium?** → Automatiza pruebas de interfaz web en navegadores.
7. **¿Qué mide JMeter?** → Rendimiento: throughput, response time, error rate.
8. **¿Para qué sirve BurpSuite?** → Pruebas de seguridad web (interceptar tráfico, detectar vulnerabilidades).
