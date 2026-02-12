# 📘 Tema 05: Cloud Computing

## Índice
- [5.1 Fundamentos de Cloud Computing](#51-fundamentos-de-cloud-computing)
- [5.2 Fundamentos de la nube de AWS](#52-fundamentos-de-la-nube-de-aws)
- [5.3 Configuración de MV en Google Cloud Platform](#53-configuración-de-mv-en-google-cloud-platform)
- [5.4 Microservicios, Observabilidad y sistemas escalables](#54-microservicios-observabilidad-y-sistemas-escalables)
- [5.5 Docker](#55-docker)
- [5.6 Kubernetes](#56-kubernetes)

---

## 5.1 Fundamentos de Cloud Computing

**Cloud Computing** es la entrega de recursos informáticos (servidores, almacenamiento, BD, redes, software) a través de Internet, bajo demanda y con pago por uso.

### Características esenciales (NIST)
- **Autoservicio bajo demanda** – Aprovisionar sin intervención humana del proveedor
- **Acceso amplio a la red** – Disponible desde cualquier dispositivo
- **Pool de recursos compartidos** – Multi-tenant
- **Elasticidad rápida** – Escalar arriba/abajo automáticamente
- **Servicio medido** – Pay-as-you-go

### Modelos de servicio

| Modelo | Proveedor gestiona | Tú gestionas | Ejemplo |
|---|---|---|---|
| **IaaS** | Hardware, red, almacenamiento | SO, apps, datos | AWS EC2, GCP Compute |
| **PaaS** | Todo de IaaS + SO, middleware | Aplicación y datos | Heroku, App Engine |
| **SaaS** | Todo | Solo usar la app | Gmail, Slack, Salesforce |

### Modelos de despliegue
- **Nube Pública:** AWS, Azure, GCP – recursos compartidos
- **Nube Privada:** OpenStack, VMware – exclusiva para una organización
- **Nube Híbrida:** Combinación pública + privada
- **Multi-cloud:** Uso de múltiples proveedores

---

## 5.2 Fundamentos de la nube de AWS

**AWS (Amazon Web Services)** es la plataforma cloud más grande del mundo (lanzada 2006).

### Servicios principales

| Categoría | Servicio | Descripción |
|---|---|---|
| **Cómputo** | EC2 | Máquinas virtuales |
| | Lambda | Funciones serverless |
| | ECS/EKS | Contenedores Docker/Kubernetes |
| **Almacenamiento** | S3 | Objetos (archivos, imágenes) |
| | EBS | Discos virtuales para EC2 |
| | Glacier | Archivado bajo costo |
| **Base de Datos** | RDS | BD relacional gestionada |
| | DynamoDB | NoSQL clave-valor |
| | ElastiCache | Caché en memoria |
| **Red** | VPC | Red virtual privada |
| | Route 53 | DNS |
| | CloudFront | CDN |
| | ELB | Balanceador de carga |
| **Seguridad** | IAM | Usuarios, roles, permisos |
| | KMS | Claves de cifrado |

### Infraestructura global
- **Región:** Ubicación geográfica (ej: us-east-1, sa-east-1)
- **Zona de Disponibilidad (AZ):** Data centers aislados dentro de una región
- **Edge Location:** Puntos de presencia para CDN

---

## 5.3 Configuración de MV en Google Cloud Platform

**GCP** es la plataforma cloud de Google. **Compute Engine** es su servicio IaaS para máquinas virtuales.

### Configuración de una VM

| Parámetro | Ejemplo |
|---|---|
| Nombre | `mi-servidor-web` |
| Región/Zona | `us-central1-a` |
| Tipo de máquina | `e2-medium` (2 vCPU, 4 GB) |
| Imagen SO | Ubuntu 22.04 LTS |
| Disco | 10 GB SSD |
| Firewall | Allow HTTP/HTTPS |

### Comandos gcloud CLI
```bash
gcloud compute instances create mi-servidor \
    --zone=us-central1-a --machine-type=e2-medium \
    --image-family=ubuntu-2204-lts --image-project=ubuntu-os-cloud

gcloud compute instances list
gcloud compute ssh mi-servidor --zone=us-central1-a
gcloud compute instances stop mi-servidor --zone=us-central1-a
gcloud compute instances delete mi-servidor --zone=us-central1-a
```

---

## 5.4 Microservicios, Observabilidad y sistemas escalables

### Observabilidad – 3 Pilares

| Pilar | Descripción | Herramientas |
|---|---|---|
| **Logs** | Registros de eventos | ELK Stack, Fluentd |
| **Métricas** | Mediciones numéricas (CPU, latencia) | Prometheus, Grafana |
| **Trazas** | Seguimiento de peticiones entre servicios | Jaeger, Zipkin |

### Escalabilidad

| Tipo | Descripción |
|---|---|
| **Vertical** | Más recursos al mismo servidor (más CPU, RAM) |
| **Horizontal** | Agregar más servidores + Load Balancer |

### Alta Disponibilidad
- **Redundancia:** Múltiples instancias
- **Failover:** Si falla un servidor, otro toma su lugar
- **Load Balancing:** Distribuir tráfico
- **Auto-scaling:** Escalar según demanda

---

## 5.5 Docker

**Docker** empaqueta apps con todas sus dependencias en **contenedores** portátiles.

### Contenedor vs VM

| Aspecto | VM | Contenedor |
|---|---|---|
| Peso | GB (SO completo) | MB (comparte kernel) |
| Arranque | Minutos | Segundos |
| Aislamiento | Completo | A nivel de proceso |

### Conceptos clave
- **Imagen:** Plantilla inmutable (se crea con Dockerfile)
- **Contenedor:** Instancia en ejecución de una imagen
- **Docker Hub:** Registro público de imágenes
- **Docker Compose:** Apps multi-contenedor
- **Volumen:** Persistencia de datos

### Dockerfile ejemplo
```dockerfile
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY target/mi-app.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

### Comandos esenciales
```bash
docker build -t mi-app:1.0 .
docker run -d -p 8080:8080 --name mi-cont mi-app:1.0
docker ps          # Contenedores activos
docker logs mi-cont
docker stop mi-cont
docker rm mi-cont
docker exec -it mi-cont bash
```

### Docker Compose ejemplo
```yaml
version: '3.8'
services:
  app:
    build: .
    ports: ["8080:8080"]
    depends_on: [db]
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root123
    volumes: [db_data:/var/lib/mysql]
volumes:
  db_data:
```

---

## 5.6 Kubernetes

**Kubernetes (K8s)** orquesta contenedores en múltiples hosts (cluster).

### Arquitectura
- **Control Plane:** API Server, Scheduler, Controller Manager, etcd
- **Worker Nodes:** kubelet, kube-proxy, Pods

### Objetos principales

| Objeto | Descripción |
|---|---|
| **Pod** | Unidad mínima, contiene contenedor(es) |
| **Deployment** | Gestiona creación y réplicas de Pods |
| **Service** | Expone Pods a la red |
| **ConfigMap/Secret** | Configuración y datos sensibles |
| **Ingress** | Acceso HTTP/S externo |
| **Namespace** | Aislamiento lógico |

### YAML ejemplo
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mi-app
  template:
    metadata:
      labels:
        app: mi-app
    spec:
      containers:
      - name: mi-app
        image: mi-app:1.0
        ports:
        - containerPort: 8080
```

### Comandos kubectl
```bash
kubectl apply -f deployment.yaml
kubectl get pods / services / deployments
kubectl scale deployment mi-app --replicas=5
kubectl logs <pod>
kubectl exec -it <pod> -- bash
```

---

## 📝 Preguntas frecuentes de examen

1. **Modelos de servicio cloud:** IaaS, PaaS, SaaS
2. **Contenedor vs VM:** Contenedor comparte kernel (ligero); VM tiene SO propio (pesada)
3. **Kubernetes:** Orquestación de contenedores en múltiples hosts
4. **Pod:** Unidad mínima de ejecución en K8s
5. **Pilares de Observabilidad:** Logs, Métricas, Trazas
6. **Escalabilidad vertical vs horizontal:** Vertical = más recursos; Horizontal = más servidores
