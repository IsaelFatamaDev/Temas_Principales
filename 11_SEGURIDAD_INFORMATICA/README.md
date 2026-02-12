# 📘 Tema 11: Seguridad Informática

## Índice
- [11.1 Pilares AAA, Triada CID, Eventos, Ataques e Incidentes](#111-pilares-aaa-triada-cid-eventos-ataques-e-incidentes)
- [11.2 Criptografía, cifrado simétrico y asimétrico](#112-criptografía-cifrado-simétrico-y-asimétrico)
- [11.3 Tecnologías de Vulnerabilidades](#113-tecnologías-de-vulnerabilidades)
- [11.4 Securización de Microservicios](#114-securización-de-microservicios)

---

## 11.1 Pilares AAA, Triada CID, Eventos, Ataques e Incidentes

### Triada CID (CIA Triad)

Los **3 pilares fundamentales** de la seguridad de la información:

```
          Confidencialidad
               /\
              /  \
             /    \
            /  CID \
           /________\
    Integridad    Disponibilidad
```

| Pilar | Descripción | Ejemplo |
|---|---|---|
| **Confidencialidad** | Solo personas autorizadas acceden a la información | Cifrado, control de acceso, autenticación |
| **Integridad** | Los datos no se modifican sin autorización | Hashing, firmas digitales, checksums |
| **Disponibilidad** | Los sistemas están accesibles cuando se necesitan | Redundancia, backups, balanceo de carga |

### Pilares AAA

| Pilar | Descripción | Ejemplo |
|---|---|---|
| **Autenticación (Authentication)** | Verificar la identidad del usuario → "¿Quién eres?" | Contraseña, biometría, token, MFA |
| **Autorización (Authorization)** | Verificar qué puede hacer el usuario → "¿Qué puedes hacer?" | Roles, permisos, ACLs, RBAC |
| **Auditoría (Accounting)** | Registrar qué hizo el usuario → "¿Qué hiciste?" | Logs, registros de actividad, SIEM |

### MFA (Autenticación Multifactor)

Combina **2 o más factores** de autenticación:

| Factor | Tipo | Ejemplo |
|---|---|---|
| **Algo que sabes** | Conocimiento | Contraseña, PIN |
| **Algo que tienes** | Posesión | Token, celular, tarjeta |
| **Algo que eres** | Inherencia | Huella, iris, reconocimiento facial |

### Eventos, Ataques e Incidentes

| Concepto | Descripción | Ejemplo |
|---|---|---|
| **Evento** | Cualquier ocurrencia observable en un sistema | Login exitoso, conexión a red |
| **Evento de seguridad** | Evento que podría afectar la seguridad | Intento de login fallido |
| **Ataque** | Acción maliciosa intencional contra un sistema | SQL Injection, DDoS |
| **Incidente** | Evento de seguridad que compromete la CID | Fuga de datos, ransomware exitoso |

### Tipos de ataques comunes

| Ataque | Descripción |
|---|---|
| **Phishing** | Engaño por email/web para robar credenciales |
| **DDoS** | Saturar un servidor con tráfico masivo |
| **SQL Injection** | Insertar código SQL malicioso en inputs |
| **XSS** | Inyectar scripts maliciosos en páginas web |
| **Man-in-the-Middle** | Interceptar comunicación entre dos partes |
| **Ransomware** | Cifrar archivos y pedir rescate |
| **Fuerza Bruta** | Probar todas las combinaciones posibles |
| **Social Engineering** | Manipular personas para obtener información |
| **Zero-Day** | Explotar vulnerabilidad no conocida/parchada |

---

## 11.2 Criptografía, cifrado simétrico y asimétrico

### ¿Qué es la Criptografía?
Ciencia de **proteger información** transformándola en un formato ilegible (cifrado) que solo puede ser leído por quienes poseen la clave correcta.

### Conceptos básicos

| Concepto | Descripción |
|---|---|
| **Texto plano** | Mensaje original, legible |
| **Texto cifrado** | Mensaje encriptado, ilegible |
| **Clave** | Secreto usado para cifrar/descifrar |
| **Cifrado** | Proceso de convertir texto plano en cifrado |
| **Descifrado** | Proceso inverso, de cifrado a plano |
| **Algoritmo** | Procedimiento matemático para cifrar/descifrar |

### Cifrado Simétrico

Usa la **misma clave** para cifrar y descifrar.

```
Texto plano + Clave → [Cifrado] → Texto cifrado
Texto cifrado + Misma Clave → [Descifrado] → Texto plano
```

| Algoritmo | Tamaño clave | Descripción |
|---|---|---|
| **AES** | 128, 192, 256 bits | Estándar actual, más usado y seguro |
| **DES** | 56 bits | Obsoleto, inseguro |
| **3DES** | 168 bits | Mejora de DES, en desuso |
| **Blowfish** | 32-448 bits | Rápido, open source |

| Ventaja | Desventaja |
|---|---|
| Rápido y eficiente | Problema de distribución de clave |
| Ideal para grandes volúmenes | Si la clave se compromete, todo se compromete |

### Cifrado Asimétrico

Usa un **par de claves**: una pública y una privada.

```
Cifrar con clave PÚBLICA del receptor → Solo se descifra con clave PRIVADA del receptor

Firmar con clave PRIVADA del emisor → Se verifica con clave PÚBLICA del emisor
```

| Algoritmo | Uso |
|---|---|
| **RSA** | Cifrado y firma digital. El más usado. |
| **ECC** | Curvas elípticas. Misma seguridad con claves más cortas. |
| **DSA** | Solo para firmas digitales |
| **Diffie-Hellman** | Intercambio seguro de claves |

| Ventaja | Desventaja |
|---|---|
| No necesita compartir clave secreta | Más lento que simétrico |
| Permite firma digital | Claves más grandes |
| No hay problema de distribución | Mayor costo computacional |

### Comparación

| Aspecto | Simétrico | Asimétrico |
|---|---|---|
| **Claves** | 1 clave compartida | 2 claves (pública + privada) |
| **Velocidad** | Rápido | Lento |
| **Uso** | Cifrar datos grandes | Cifrar claves, firmas digitales |
| **Distribución** | Problema de compartir clave | Sin problema (clave pública) |

### Hashing

El **hashing** NO es cifrado. Es una función unidireccional que genera un valor fijo (hash/digest) a partir de un dato. **No se puede revertir.**

| Algoritmo | Tamaño | Estado |
|---|---|---|
| **MD5** | 128 bits | Inseguro (colisiones) |
| **SHA-1** | 160 bits | Inseguro |
| **SHA-256** | 256 bits | Seguro, usado en Bitcoin |
| **SHA-512** | 512 bits | Seguro |
| **bcrypt** | Variable | Para contraseñas (salt + hash) |

**Usos:** Verificar integridad de archivos, almacenar contraseñas, blockchain.

### Firma Digital
Combina hashing + cifrado asimétrico para garantizar **autenticidad e integridad**.

```
Emisor: Hash del mensaje → Cifrar hash con clave PRIVADA → Firma Digital
Receptor: Descifrar firma con clave PÚBLICA → Comparar hash → ¿Coincide? ✅
```

### Certificados digitales y HTTPS

| Concepto | Descripción |
|---|---|
| **Certificado Digital** | Documento electrónico que vincula una clave pública con una identidad |
| **CA (Certificate Authority)** | Entidad que emite certificados (Let's Encrypt, DigiCert) |
| **SSL/TLS** | Protocolo para comunicación segura (cifrado en tránsito) |
| **HTTPS** | HTTP + TLS = comunicación web cifrada |

---

## 11.3 Tecnologías de Vulnerabilidades

### ¿Qué es una vulnerabilidad?
Una **debilidad** en un sistema que puede ser explotada por un atacante para comprometer la seguridad.

### OWASP Top 10 (Principales vulnerabilidades web)

| # | Vulnerabilidad | Descripción |
|---|---|---|
| 1 | **Broken Access Control** | Acceso a recursos no autorizados |
| 2 | **Cryptographic Failures** | Cifrado débil o ausente |
| 3 | **Injection** | SQL Injection, Command Injection |
| 4 | **Insecure Design** | Fallas de diseño de seguridad |
| 5 | **Security Misconfiguration** | Configuraciones por defecto, puertos abiertos |
| 6 | **Vulnerable Components** | Dependencias desactualizadas con CVEs |
| 7 | **Auth Failures** | Fallos de autenticación e identidad |
| 8 | **Data Integrity Failures** | Software sin verificar integridad |
| 9 | **Security Logging Failures** | Falta de monitoreo y registros |
| 10 | **SSRF** | Server-Side Request Forgery |

### Herramientas de análisis de vulnerabilidades

| Herramienta | Tipo | Descripción |
|---|---|---|
| **Nessus** | Escáner de vulnerabilidades | Escaneo de red y sistemas |
| **OWASP ZAP** | Testing web | Proxy/scanner de seguridad web (open source) |
| **BurpSuite** | Testing web | Suite profesional de pentesting web |
| **Nmap** | Escaneo de red | Descubrir hosts, puertos y servicios |
| **Wireshark** | Análisis de tráfico | Capturar y analizar paquetes de red |
| **Metasploit** | Framework de pentesting | Exploits, payloads para pruebas de penetración |
| **SonarQube** | Análisis de código | Detectar vulnerabilidades en código fuente |
| **Snyk** | Seguridad de dependencias | Detectar vulnerabilidades en librerías |

### CVE y CVSS

| Concepto | Descripción |
|---|---|
| **CVE** | Common Vulnerabilities and Exposures – Identificador único de vulnerabilidades (ej: CVE-2021-44228 = Log4Shell) |
| **CVSS** | Common Vulnerability Scoring System – Calificación de severidad (0-10) |
| **0-3.9** | Baja |
| **4.0-6.9** | Media |
| **7.0-8.9** | Alta |
| **9.0-10.0** | Crítica |

---

## 11.4 Securización de Microservicios

### Desafíos de seguridad en microservicios

| Desafío | Descripción |
|---|---|
| **Mayor superficie de ataque** | Múltiples servicios = múltiples puntos de entrada |
| **Comunicación entre servicios** | Tráfico interno puede ser interceptado |
| **Gestión de identidad** | Cada servicio necesita autenticación/autorización |
| **Gestión de secretos** | Contraseñas, tokens, API keys distribuidos |
| **Monitoreo** | Difícil rastrear eventos en múltiples servicios |

### Estándares y protocolos de seguridad

| Estándar | Descripción |
|---|---|
| **OAuth 2.0** | Protocolo de **autorización** delegada. Permite a apps acceder a recursos en nombre del usuario. |
| **OpenID Connect (OIDC)** | Capa de **autenticación** sobre OAuth 2.0. Verifica identidad. |
| **JWT (JSON Web Token)** | Token compacto y seguro para transmitir información de autenticación entre servicios. |
| **mTLS (Mutual TLS)** | Autenticación mutua entre servicios usando certificados. |
| **SAML** | Security Assertion Markup Language. SSO empresarial basado en XML. |

### JWT (JSON Web Token)

Estructura: `Header.Payload.Signature`

```
Header:    { "alg": "HS256", "typ": "JWT" }
Payload:   { "sub": "1234", "name": "Juan", "role": "admin", "exp": 1700000000 }
Signature: HMACSHA256(base64(header) + "." + base64(payload), secret)
```

| Parte | Contenido |
|---|---|
| **Header** | Algoritmo de firma y tipo de token |
| **Payload** | Claims (datos del usuario, roles, expiración) |
| **Signature** | Firma para verificar integridad y autenticidad |

### OAuth 2.0 – Flujo Authorization Code

```
Usuario → App → Authorization Server → Token → API Resource
  1. Usuario quiere acceder a un recurso
  2. App redirige al Authorization Server (login)
  3. Usuario se autentica y autoriza
  4. Authorization Server devuelve un code
  5. App intercambia code por access_token
  6. App usa access_token para acceder al API
```

### Buenas prácticas de seguridad en microservicios

| Práctica | Descripción |
|---|---|
| **API Gateway** | Punto único de entrada con autenticación/autorización centralizada |
| **JWT / OAuth 2.0** | Autenticación y autorización basada en tokens |
| **mTLS** | Cifrado y autenticación de comunicación entre servicios |
| **Vault (HashiCorp)** | Gestión centralizada de secretos (contraseñas, API keys) |
| **Rate Limiting** | Limitar cantidad de peticiones por cliente |
| **CORS** | Configurar correctamente Cross-Origin Resource Sharing |
| **Input Validation** | Validar y sanitizar todas las entradas |
| **Principle of Least Privilege** | Cada servicio tiene solo los permisos mínimos necesarios |
| **Security Headers** | CSP, X-Frame-Options, X-Content-Type-Options |
| **Escaneo de dependencias** | Snyk, OWASP Dependency Check |
| **Container Security** | Imágenes base seguras, escaneo de contenedores (Trivy) |
| **Network Policies** | Segmentar red, solo comunicación necesaria entre servicios |
| **Logging y SIEM** | Registrar eventos de seguridad, análisis centralizado |

### Herramientas de seguridad para microservicios

| Herramienta | Uso |
|---|---|
| **Keycloak** | Servidor de identidad open source (OAuth 2.0, OIDC, SAML) |
| **HashiCorp Vault** | Gestión de secretos |
| **Istio** | Service mesh con mTLS, políticas de seguridad |
| **Trivy** | Escaneo de vulnerabilidades en contenedores |
| **Spring Security** | Framework de seguridad para aplicaciones Java/Spring |
| **OWASP ZAP** | Testing de seguridad web |

---

## 📝 Preguntas frecuentes de examen

1. **¿Qué es la Triada CID?** → Confidencialidad, Integridad, Disponibilidad.
2. **¿Qué son los pilares AAA?** → Autenticación, Autorización, Auditoría.
3. **¿Diferencia entre cifrado simétrico y asimétrico?** → Simétrico: 1 clave; Asimétrico: 2 claves (pública/privada).
4. **¿Qué es JWT?** → Token compacto con Header.Payload.Signature para autenticación.
5. **¿Qué es OAuth 2.0?** → Protocolo de autorización delegada.
6. **¿Qué es OWASP Top 10?** → Lista de las 10 vulnerabilidades web más críticas.
7. **¿Qué es hashing?** → Función unidireccional que genera un valor fijo (no reversible).
8. **¿Qué es mTLS?** → Autenticación mutua entre servicios usando certificados digitales.
9. **¿Para qué sirve Keycloak?** → Servidor de identidad para autenticación/autorización.
