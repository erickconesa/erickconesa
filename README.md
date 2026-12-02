
# Hola, soy Erick Conesa Pérez 👋

### Administración de Sistemas Linux | Infraestructura IT | Redes y Ciberseguridad

Soy estudiante de **2.º de Administración de Sistemas Informáticos en Red (ASIR)**, con especial interés en la administración de servidores, infraestructuras informáticas, virtualización, redes y seguridad.

Actualmente desarrollo proyectos y laboratorios técnicos basados en escenarios prácticos de infraestructura, trabajando con tecnologías como **Linux, Windows Server, Docker, Nginx, PostgreSQL, Redis, MongoDB, Next.js y Node.js**.

Me gusta documentar no solo las configuraciones realizadas, sino también las **pruebas de validación, incidencias detectadas, soluciones aplicadas y resultados obtenidos**.

🎯 **Objetivo profesional:** Incorporarme al sector IT en un puesto de Administrador de Sistemas Junior, Técnico de Sistemas, Soporte IT o Infraestructura, donde pueda seguir desarrollando mis conocimientos y aportar las competencias adquiridas durante mi formación.

---

## 🛠️ Competencias técnicas

**Sistemas operativos**
- Administración de Linux y Windows
- Ubuntu Server y Alpine Linux
- Gestión de usuarios, permisos y servicios
- Mantenimiento y seguridad de sistemas
- Gestión de servicios y temporizadores mediante systemd

**Virtualización y contenedores**
- Hyper-V y VMware Workstation
- Docker y Docker Compose
- Construcción de imágenes Docker multi-stage
- Optimización de imágenes y entornos de ejecución
- Redes privadas, aislamiento y persistencia
- Control de recursos y ejecución sin privilegios root
- Despliegue y supervisión de servicios

**Redes y seguridad**
- SSH y autenticación mediante claves Ed25519
- Hardening de sistemas Linux
- Firewall mediante UFW y nftables
- Segmentación de redes y prevención de accesos laterales
- Nginx, proxy inverso y HTTPS
- Gestión de certificados y autoridades certificadoras privadas
- TLS 1.3 y verificación de identidad del servidor
- Content Security Policy (CSP)
- Autenticación, permisos y principio de mínimo privilegio

**Bases de datos**
- PostgreSQL: administración, seguridad y optimización
- Conectividad cifrada con PostgreSQL mediante TLS
- Redis: caché, sesiones, persistencia y colas
- MongoDB: almacenamiento documental y control de acceso
- Análisis de rendimiento SQL
- Auditoría de accesos

**Entornos de ejecución y backend**
- Next.js y Node.js
- Despliegue de aplicaciones mediante Docker
- Compilación y distribución standalone
- Gestión de dependencias con npm
- Monitorización mediante endpoints API
- Integración de aplicaciones con bases de datos

**Automatización y diagnóstico**
- Bash, PowerShell y Python
- Automatización de tareas administrativas
- Automatización de reglas de seguridad mediante systemd
- Revisión de logs
- Diagnóstico y resolución de incidencias
- Documentación y validación técnica

---

## 🔬 Laboratorio de infraestructura

Dispongo de un laboratorio virtualizado propio donde practico la instalación, configuración, administración y securización de sistemas informáticos.

Los proyectos incluyen documentación técnica, ejemplos de configuración y evidencias de las pruebas realizadas.

Mi metodología de trabajo se basa en:

1. Analizar los requisitos y el entorno.
2. Preparar y desplegar los servicios.
3. Aplicar medidas de seguridad y configuración.
4. Realizar pruebas funcionales y técnicas.
5. Identificar y resolver incidencias.
6. Documentar los resultados y las limitaciones.

---

## 🚀 Proyectos destacados

### 🔐 [Ubuntu Server Hardening Lab](https://github.com/erickconesa/ubuntu-server-hardening-lab)

**Linux | SSH | Hardening | Seguridad**

Administración y securización de un servidor Ubuntu Server en un entorno virtualizado.

- Autenticación SSH mediante claves Ed25519.
- Restricción del acceso remoto y de los privilegios.
- Configuración de servicios y actualizaciones de seguridad.
- Diagnóstico de incidencias relacionadas con SSH y cloud-init.
- Validación de configuraciones y evidencias técnicas.

### 🌐 [Nginx Reverse Proxy & Web Security Lab](https://github.com/erickconesa/nginx-reverse-proxy-security-lab)

**Nginx | HTTPS | Docker | Seguridad Web**

Configuración y validación de un proxy inverso Nginx con medidas de seguridad HTTP.

- Redirección HTTP a HTTPS.
- Configuración TLS y cabeceras de seguridad.
- Limitación de peticiones mediante rate limiting.
- Diagnóstico y resolución de incidencias.
- Scripts de comprobación y evidencias de validación.

### 🗄️ [PostgreSQL Administration, Security & Optimization Lab](https://github.com/erickconesa/postgresql-administration-security-optimization-lab)

**PostgreSQL 17 | Docker | SQL | Seguridad**

Administración y optimización de PostgreSQL en una infraestructura de laboratorio.

- Aislamiento del servicio mediante redes Docker privadas.
- Autenticación SCRAM-SHA-256 y restricciones con pg_hba.conf.
- Separación de roles y permisos DDL/DML.
- Ajuste de memoria y concurrencia.
- Análisis de consultas mediante EXPLAIN ANALYZE.
- Verificación de persistencia y disponibilidad.

### ⚡ [Redis & MongoDB Security and Performance Lab](https://github.com/erickconesa/redis-mongodb-security-performance-lab)

**Redis 7.4 | Percona Server for MongoDB 8.0 | Docker | NoSQL**

Implementación y administración de servicios de almacenamiento en memoria y bases de datos documentales.

- Configuración de caché Redis y políticas LRU.
- Gestión de sesiones y persistencia.
- Colas de trabajos asíncronos y recuperación de tareas.
- Pruebas comparativas de acceso a datos con PostgreSQL.
- Autenticación y control de permisos RBAC.
- Auditoría nativa de operaciones autorizadas y denegadas.

### 🐳 [Next.js & Node.js — Secure Backend Deployment Lab](https://github.com/erickconesa/nextjs-nodejs-docker-security-lab)

**Next.js | Node.js | Docker | PostgreSQL | Nginx | nftables | systemd**

Aprovisionamiento, optimización y securización de un entorno de ejecución backend mediante contenedores Docker, integrado con una infraestructura privada de servicios.

- Construcción de imágenes Docker mediante multi-stage build.
- Optimización del runtime mediante Alpine Linux y Next.js standalone.
- Reducción de la imagen Docker de 253,39 MB a 134,11 MB.
- Ejecución sin privilegios root y limitación de recursos.
- Comunicación cifrada con PostgreSQL mediante TLS 1.3.
- Autenticación SCRAM-SHA-256 y verificación de certificados.
- Despliegue privado mediante Docker Compose.
- Integración con Nginx, HTTPS y políticas CSP.
- Prevención de accesos laterales mediante nftables.
- Automatización de seguridad y recuperación mediante systemd.
- Monitorización del backend y de la conectividad con PostgreSQL.

**Resultados técnicos destacados:**

| Indicador | Resultado |
|---|---:|
| Reducción del tamaño de imagen | 47,07 % |
| Tamaño definitivo | 134,11 MB |
| Límite de memoria | 256 MiB |
| Cifrado con PostgreSQL | TLS 1.3 |
| Puertos del backend publicados | 0 |
| Controles técnicos validados | 2/2 |
| Evidencias técnicas | 6 |

---

Los proyectos incluyen ejemplos de configuración y documentación de laboratorio. No se publica código de aplicaciones privadas ni se deben incluir credenciales o claves privadas. Las evidencias gráficas están sujetas a revisión de información sensible.

---

## 📚 Actualmente

- Cursando **2.º de ASIR**.
- Desarrollando prácticas de administración de sistemas e infraestructura.
- Profundizando en Linux, redes, Docker y seguridad.
- Ampliando mis conocimientos en despliegue de aplicaciones backend.
- Trabajando con optimización de contenedores y automatización de infraestructura.
- Ampliando mi portfolio de proyectos técnicos.
- Buscando oportunidades profesionales para iniciar mi carrera en administración de sistemas e infraestructura IT.

---

## 📍 Ubicación y contacto

📍 Getafe, Madrid, España


💼 [LinkedIn](https://www.linkedin.com/in/erick-conesa-p%C3%A9rez-564794b9/)
📂 [GitHub](https://github.com/erickconesa)
