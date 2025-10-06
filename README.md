🏦 Sistema de Gestión BFF Banco XYZ

Evaluación Final – PBY2203: Desarrollo Backend III (Semana 8)
Alumno: Duby (Plataforma TI)
Carrera: Ingeniería en Informática
Institución: Duoc UC

🧩 Descripción General

El sistema BFF Banco XYZ implementa una arquitectura de microservicios con resiliencia y mensajería asíncrona, utilizando tecnologías modernas de Spring Boot, Docker, y RabbitMQ.

La solución contempla 4 servicios principales:

Servicio	Descripción
🗃️ data-mock	Simula datos de clientes y cuentas bancarias.
💻 bff-web	Backend For Frontend para aplicaciones web.
📱 bff-mobile	Backend For Frontend para la app móvil.
🏧 bff-atm	Backend For Frontend para cajeros automáticos.

Además, se utiliza RabbitMQ para mensajería asíncrona y Nginx como proxy reverso.

🏗️ Arquitectura del Sistema
                ┌──────────────────┐
                │     NGINX        │
                │ Reverse Proxy    │
                └──────┬───────────┘
                       │
 ┌────────────┬────────┼──────────┬────────────┐
 │            │        │          │            │
 │  BFF-WEB   │  BFF-MOBILE   BFF-ATM    DATA-MOCK  │
 │ (8081)     │  (8082)       (8083)      (8090)   │
 └────────────┴────────┴──────────┴────────────┘
                       │
                  RabbitMQ (5672)


Cada BFF expone endpoints REST y se comunica con data-mock para obtener datos, implementando resiliencia con Resilience4j y autenticación con Spring Security.

⚙️ Tecnologías Utilizadas
Categoría	Tecnología
Backend	Java 17, Spring Boot 3.2.5
Seguridad	Spring Security (Basic Auth + BCrypt)
Mensajería	RabbitMQ (AMQP)
Resiliencia	Resilience4j (Circuit Breaker)
Contenedores	Docker, Docker Compose
Proxy / Red	Nginx
Build	Maven multi-módulo
Configuración	YAML
🧱 Estructura del Proyecto
bff-banco-xyz-parent/
├── pom.xml
├── docker-compose.yml
├── reverse-proxy/
│   ├── nginx.conf
│   └── certs/
├── data-mock/
│   ├── Dockerfile
│   └── src/...
├── bff-web/
│   ├── Dockerfile
│   └── src/...
├── bff-mobile/
│   ├── Dockerfile
│   └── src/...
├── bff-atm/
│   ├── Dockerfile
│   └── src/...
└── common-lib/

🚀 Ejecución del Proyecto
📋 Requisitos Previos

Docker y Docker Compose instalados

Maven 3.9+ (opcional si quieres compilar manualmente)

Java 17

▶️ Pasos de ejecución

1️⃣ Clonar o descomprimir el proyecto

cd bff-banco-xyz-parent


2️⃣ Compilar los artefactos (opcional)

mvn clean package -DskipTests


3️⃣ Levantar todos los servicios con Docker Compose:

docker-compose up --build


4️⃣ Esperar hasta ver los logs de inicio de Spring Boot.

🌐 Endpoints Principales
Servicio	Puerto	Endpoint	Autenticación
BFF-WEB	8081	/api/web/balance/{accountId}	bffweb : bff123
BFF-MOBILE	8082	/api/mobile/balance/{accountId}	bffmobile : bff123
BFF-ATM	8083	/api/atm/balance/{accountId}	bffatm : bff123
DATA-MOCK	8090	/mock/accounts	Libre acceso
RABBITMQ (UI)	15672	http://localhost:15672
	admin : admin

Ejemplo de consulta:

curl -u bffatm:bff123 http://localhost:8083/api/atm/balance/1001

💪 Tolerancia a Fallos (Resilience4j)

Si el servicio data-mock se cae o no responde, el BFF activa un Circuit Breaker y retorna:

{"accountId":"1001","balance":0.0}


El fallback mantiene la disponibilidad del sistema sin afectar a los usuarios finales.

📨 Mensajería Asíncrona (RabbitMQ)

Cada consulta de saldo envía un mensaje al exchange “notificaciones” en RabbitMQ:

NotificacionProducer → envía mensaje

NotificacionConsumer → lo recibe y muestra en consola:

📩 Mensaje recibido: Consulta de saldo para la cuenta 1001

🔒 Seguridad

Implementación con Spring Security:

Autenticación HTTP Basic con credenciales por módulo.

Contraseñas cifradas con BCrypt.

Endpoints /actuator/** públicos para monitoreo.

Acceso protegido para endpoints /api/**.

🧩 Conclusión

El sistema demuestra:

Implementación sólida de microservicios Java con Spring Boot

Seguridad, resiliencia y mensajería integradas

Despliegue automatizado y modular con Docker
