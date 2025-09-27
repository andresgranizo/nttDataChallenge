# 🏦 Sistema Bancario con Microservicios - Explicación Completa

> **¡Una explicación súper simple para entender todo lo que construimos en este proyecto!**

---

## 🎯 **¿Qué son los MICROSERVICIOS?**

### 📦 **La Analogía de las Cajas de Juguetes**

Imagínate que tienes una **caja de juguetes GIGANTE** con todos los juguetes mezclados (eso sería una aplicación monolítica). Es difícil encontrar lo que buscas, ¿verdad?

Ahora imagina que separas los juguetes en **cajitas pequeñas**:
- 📦 Una caja para los carros
- 📦 Una caja para los muñecos
- 📦 Una caja para los bloques

**¡ESO son microservicios!** Cada "cajita" hace una cosa específica y puede trabajar sola.

### 🏦 **Nuestro Banco Digital**

En tu banco creamos **2 cajitas principales**:

1. **`cliente-service`** (Puerto 8081)
   - Solo se encarga de los **CLIENTES** y sus datos personales
   - Como la **recepción del banco**

2. **`cuenta-service`** (Puerto 8082)
   - Solo se encarga de las **CUENTAS** y **MOVIMIENTOS** de dinero
   - Como la **bóveda del banco**

---

## 🎨 **PATRONES DE DISEÑO utilizados**

> *Los patrones son como "recetas de cocina" que seguimos para escribir código bien organizado*

### 🎯 **1. Patrón MVC (Modelo-Vista-Controlador)**

Es como una **hamburguesa en capas**:

```
🍞 Controller (Controlador) = La parte de arriba que ves
   ↓ Recibe las peticiones HTTP

🥩 Service (Servicio) = La carne - lógica del negocio
   ↓ Procesa las reglas de negocio

🧀 Repository = El queso - habla con la base de datos
   ↓ Guarda y recupera datos

🍞 Entity/DTO = Pan de abajo - los datos
   ↓ Estructura de la información
```

**Ejemplo en el código:**
- `ClienteController.java:16` → `@RestController` (Es el mesero que toma tu pedido)
- `ClienteService.java:15` → `@Service` (Es el cocinero que prepara la comida)

### 🎯 **2. Patrón Repository**
Como una **librería organizada** - cada cosa tiene su lugar para buscar datos:
- `ClienteRepository` → Solo busca datos de clientes
- `CuentaRepository` → Solo busca datos de cuentas
- `MovimientoRepository` → Solo busca movimientos bancarios

### 🎯 **3. Patrón DTO (Data Transfer Object)**
Como **cajas de envío** - empacamos los datos antes de mandarlos por internet:
- `ClienteDTO` → Empaca datos del cliente para enviar
- `CuentaDTO` → Empaca datos de la cuenta para enviar
- `MovimientoDTO` → Empaca datos del movimiento para enviar

### 🎯 **4. Patrón Feign Client (Comunicación entre Microservicios)**
Como un **teléfono mágico** - cuando el microservicio de CUENTAS necesita información de CLIENTES:

```java
@FeignClient(name = "cliente-service", url = "http://localhost:8081")
public interface ClienteClient {
    @GetMapping("/clientes/cliente-id/{clienteId}")
    ClienteDTO getClienteByClienteId(@PathVariable String clienteId);
}
```

**¿Qué hace?**
- El `cuenta-service` pregunta: *"¿Existe el cliente Juan?"*
- El `cliente-service` responde: *"¡Sí! Aquí tienes sus datos"*

---

## 📮 **RabbitMQ - El Cartero del Banco**

### 🐰 **¿Qué es RabbitMQ?**

RabbitMQ es como el **sistema de correo postal** de nuestro banco. Cuando un microservicio quiere enviar un mensaje a otro, no lo hace directamente, sino que se lo da al "cartero" (RabbitMQ).

### 📬 **¿Para qué lo usamos?**

#### **1. Comunicación Asíncrona**
```
Microservicio A: "¡Oye RabbitMQ! Dile a B que Juan depositó $500"
RabbitMQ: "¡Perfecto! Le aviso cuando esté libre"
Microservicio A: *sigue trabajando sin esperar*
```

#### **2. Casos de Uso en nuestro Banco**
- **Notificaciones**: Cuando se crea una cuenta nueva
- **Auditoría**: Registrar todos los movimientos importantes
- **Logs**: Enviar información de errores
- **Sincronización**: Mantener datos consistentes entre servicios

### 🏠 **¿Dónde vive RabbitMQ?**

En nuestro `docker-compose.yml`:

```yaml
rabbitmq:
  image: rabbitmq:3-management-alpine
  container_name: banco_rabbitmq
  environment:
    RABBITMQ_DEFAULT_USER: guest
    RABBITMQ_DEFAULT_PASS: guest
  ports:
    - "5672:5672"    # Puerto para recibir mensajes
    - "15672:15672"  # Puerto para la interfaz web
```

### 🌐 **Interfaz de Administración**

Puedes ver RabbitMQ funcionando en: **http://localhost:15672**
- **Usuario**: `guest`
- **Contraseña**: `guest`

**¿Qué puedes hacer ahí?**
- 📊 Ver cuántos mensajes se están enviando
- 📈 Monitorear el tráfico entre servicios
- 🔍 Ver las colas de mensajes
- ⚙️ Configurar intercambios (exchanges)

### 🔄 **Flujo de Mensajes**

```
Cliente deposita $500
     ↓
[Cuenta Service] procesa el depósito
     ↓
[RabbitMQ] recibe mensaje: "Depósito completado"
     ↓
[Cliente Service] se entera del movimiento
     ↓
[Log Service] registra la transacción
```

---

## 🏦 **¿Qué HACE cada Microservicio?**

### 👨‍👩‍👧‍👦 **MICROSERVICIO DE CLIENTES (Puerto 8081)**

Como la **recepción del banco** - aquí registramos a las personas:

#### **🔧 Funcionalidades:**
- ✅ **Crear cliente**: *"¡Hola Juan! Te damos la bienvenida al banco"*
- ✅ **Ver datos**: *"Juan vive en la calle 123 y tiene 25 años"*
- ✅ **Actualizar datos**: *"Juan se mudó, actualicemos su dirección"*
- ✅ **Eliminar cliente**: *"Juan ya no quiere ser nuestro cliente"*
- ✅ **Buscar por ID**: *"¿Me das los datos del cliente 12345?"*
- ✅ **Filtrar por estado**: *"Muéstrame solo clientes activos"*

#### **📋 Endpoints Principales:**
```http
GET    /clientes              → Listar todos los clientes
POST   /clientes              → Crear cliente nuevo
PUT    /clientes/{id}         → Actualizar cliente
DELETE /clientes/{id}         → Eliminar cliente
GET    /clientes/cliente-id/{clienteId} → Buscar por ID de cliente
```

### 💰 **MICROSERVICIO DE CUENTAS (Puerto 8082)**

Como la **bóveda del banco** - aquí está todo el dinero y movimientos:

#### **🏛️ Gestión de Cuentas:**
- ✅ **Crear cuenta**: *"Juan quiere una cuenta de ahorros con $1000"*
- ✅ **Ver saldo**: *"Juan tiene $1500 en su cuenta"*
- ✅ **Actualizar cuenta**: *"Cambiar de ahorros a corriente"*
- ✅ **Cerrar cuenta**: *"Juan quiere cerrar su cuenta"*

#### **💸 Gestión de Movimientos:**
- ✅ **Depósitos**: `+$500` = *"Juan puso dinero, ahora tiene más"*
- ✅ **Retiros**: `-$200` = *"Juan sacó dinero, ahora tiene menos"*
- ✅ **Validación de saldo**: *"¡No puedes sacar $2000 si solo tienes $1500!"*
- ✅ **Historial completo**: *"Todos los movimientos de Juan"*

#### **📊 Sistema de Reportes:**
- ✅ **Estado de cuenta**: *"¿Qué hizo Juan con su dinero del 1 al 30 de septiembre?"*
- ✅ **Filtros por fecha**: *"Solo movimientos de esta semana"*
- ✅ **Reportes por cliente**: *"Todo lo que hizo Juan"*

#### **📋 Endpoints Principales:**
```http
# Cuentas
GET    /cuentas                    → Listar todas las cuentas
POST   /cuentas                    → Crear cuenta
PUT    /cuentas/{id}              → Actualizar cuenta
DELETE /cuentas/{id}              → Eliminar cuenta
GET    /cuentas/cliente/{clienteId} → Cuentas por cliente

# Movimientos
POST   /movimientos                → Registrar movimiento
GET    /movimientos/cuenta/{numeroCuenta} → Movimientos por cuenta

# Reportes
GET    /reportes?fecha=inicio,fin&cliente=clienteId → Estado de cuenta
```

---

## 🔧 **TECNOLOGÍAS utilizadas**

### 🏗️ **Backend - Spring Boot**
Como los **cimientos de una casa** - la base sobre la que construimos todo:
- **Spring Boot 3.2.0** - Framework principal
- **Java 17** - Lenguaje de programación
- **Spring Data JPA** - Para hablar con la base de datos
- **Spring Web** - Para crear las APIs REST

### 🗄️ **Base de Datos - PostgreSQL**
Como un **archivo gigante organizado** donde guardamos TODO:
- **Datos de clientes** (nombres, direcciones, teléfonos)
- **Cuentas bancarias** (números, saldos, tipos)
- **Movimientos** (depósitos, retiros, fechas)

### 📨 **Mensajería - RabbitMQ**
Como el **cartero del banco** - cuando un microservicio quiere avisar algo a otro:
- **Colas de mensajes** para comunicación asíncrona
- **Intercambios** para rutear mensajes
- **Durabilidad** para no perder mensajes importantes

### 🐳 **Contenerización - Docker**
Como **cajas de mudanza** - empacamos todo nuestro banco para que funcione en cualquier computadora:
- **Dockerfile** para cada microservicio
- **Docker Compose** para orquestar todo el sistema
- **Redes Docker** para que los servicios se comuniquen

### 📚 **Documentación - Swagger/OpenAPI**
Como el **manual de instrucciones**:
- **Documentación interactiva** de todas las APIs
- **Ejemplos de request/response**
- **Interfaz para probar endpoints**

### 🧪 **Testing - JUnit & Mockito**
Como **experimentos de laboratorio** para asegurar que todo funciona:
- **Pruebas unitarias** - Cada pieza por separado
- **Pruebas de integración** - Todo funcionando junto
- **Mocks** - Simulaciones para probar sin afectar datos reales

---

## 🏠 **¿Cómo funciona TODO JUNTO?**

### 🏗️ **Arquitectura General**

Imagínate que nuestro banco es como una **casa con 4 habitaciones conectadas**:

```
🏠 CASA DEL BANCO (docker-compose.yml)
├── 🗄️ Habitación PostgreSQL (Puerto 5432)
│   └── Biblioteca donde guardamos todos los datos
├── 📮 Habitación RabbitMQ (Puerto 15672)
│   └── Oficina de correos para enviar mensajes
├── 👥 Habitación Cliente-Service (Puerto 8081)
│   └── Recepcionista - maneja solo clientes
└── 💰 Habitación Cuenta-Service (Puerto 8082)
    └── Cajero - maneja dinero y cuentas
```

### 🔄 **Ejemplo de Flujo Completo: Juan deposita $500**

**Paso a paso:**

1. **🌐 Tú** envías petición al **Cajero** (cuenta-service:8082)
   ```http
   POST /movimientos
   {
     "numeroCuenta": "001-123456",
     "tipoMovimiento": "DEPOSITO",
     "valor": 500.00
   }
   ```

2. **💰 Cajero** valida que la cuenta existe en la **Biblioteca** (PostgreSQL)

3. **💰 Cajero** usa el **teléfono mágico** (Feign Client) para preguntarle al **Recepcionista**:
   ```java
   ClienteDTO cliente = clienteClient.getClienteByClienteId("JUAN001");
   ```

4. **👥 Recepcionista** busca en la **Biblioteca**: *"¡Sí! Juan existe y está activo"*

5. **💰 Cajero** calcula el nuevo saldo: `$1000 + $500 = $1500`

6. **💰 Cajero** guarda el movimiento en la **Biblioteca**

7. **💰 Cajero** envía mensaje al **Cartero** (RabbitMQ): *"¡Depósito completado!"*

8. **📮 Cartero** distribuye el mensaje a otros servicios interesados

9. **💰 Cajero** responde: *"¡Listo! Juan ahora tiene $1500"*

### 🔐 **Seguridad y Validaciones**

**Validación de Saldo (MovimientoService.java:51):**
```java
if (nuevoSaldo.compareTo(BigDecimal.ZERO) < 0) {
    throw new SaldoInsuficienteException("Saldo no disponible");
}
```

**¿Qué significa?**
- Si Juan intenta retirar $2000 pero solo tiene $1500
- El sistema le dice: *"¡No puedes! No tienes suficiente dinero"*

---

## 🎮 **¿Cómo USAR nuestro Banco?**

### 🚀 **Opción 1: Todo Automático (RECOMENDADO)**

```bash
# 1. Encender todo el banco
make start

# 2. Verificar que está funcionando
make logs

# 3. Hacer pruebas
make test

# 4. Apagar todo cuando termines
make stop
```

### 🛠️ **Opción 2: Manual con Docker**

```bash
# Encender servicios
docker-compose up -d

# Ver qué está corriendo
docker-compose ps

# Ver logs en tiempo real
docker-compose logs -f

# Apagar todo
docker-compose down
```

### 🌐 **¿Dónde jugar/probar?**

#### **📖 Documentación Interactiva (Swagger):**
- **Cliente Service**: http://localhost:8081/swagger-ui/index.html
- **Cuenta Service**: http://localhost:8082/swagger-ui/index.html

#### **🐰 Panel de RabbitMQ:**
- **URL**: http://localhost:15672
- **Usuario/Contraseña**: `guest`/`guest`

#### **🗃️ APIs Directas:**
- **Clientes**: http://localhost:8081/clientes
- **Cuentas**: http://localhost:8082/cuentas
- **Movimientos**: http://localhost:8082/movimientos

### 📮 **Colección de Postman**

Importa el archivo `Registro-Bancario.postman_collection.json` en Postman para tener:
- ✅ Todos los endpoints listos para probar
- ✅ Variables de entorno configuradas
- ✅ Ejemplos de requests
- ✅ Tests automatizados

---

## 🧪 **TESTING - ¿Cómo sabemos que funciona?**

### 🔬 **Tipos de Pruebas**

#### **1. Pruebas Unitarias**
Como probar cada **pieza de LEGO por separado**:
- ✅ `ClienteServiceTest` - ¿El servicio de clientes funciona?
- ✅ `MovimientoServiceTest` - ¿Las validaciones de saldo funcionan?
- ✅ `CuentaServiceTest` - ¿Se crean las cuentas correctamente?

#### **2. Pruebas de Integración**
Como probar que **todas las piezas funcionen juntas**:
- ✅ `ClienteControllerIntegrationTest` - ¿La API completa funciona?
- ✅ `MovimientoControllerIntegrationTest` - ¿Los endpoints responden bien?

### 🏃‍♂️ **Ejecutar Pruebas**

```bash
# Todas las pruebas
make test

# Por servicio individual
cd cliente-service && mvn test
cd cuenta-service && mvn test
```

### 🎯 **CI/CD - Automatización**

**GitHub Actions** ejecuta automáticamente:
- 🔍 Todas las pruebas en cada cambio de código
- 🏗️ Construcción de imágenes Docker
- ✅ Validación de calidad del código
- 📊 Reportes de cobertura

**Estado actual:** ![CI/CD Badge](https://github.com/andresgranizo/microservicios-bancario/actions/workflows/ci.yml/badge.svg)

---

## 📊 **BASE DE DATOS - Dónde vive toda la información**

### 🗃️ **Estructura de Datos**

**El archivo `scripts/BaseDatos.sql` contiene:**

#### **📋 Esquema de Clientes**
```sql
CREATE TABLE cliente (
    id BIGINT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    genero VARCHAR(50),
    edad INTEGER,
    identificacion VARCHAR(20) UNIQUE,
    direccion VARCHAR(500),
    telefono VARCHAR(20),
    cliente_id VARCHAR(50) UNIQUE,
    contrasena VARCHAR(255),
    estado BOOLEAN DEFAULT true
);
```

#### **💰 Esquema de Cuentas**
```sql
CREATE TABLE cuenta (
    id BIGINT PRIMARY KEY,
    numero_cuenta VARCHAR(20) UNIQUE,
    tipo_cuenta VARCHAR(50),
    saldo_inicial DECIMAL(15,2),
    estado BOOLEAN DEFAULT true,
    cliente_id VARCHAR(50) REFERENCES cliente(cliente_id)
);
```

#### **📊 Esquema de Movimientos**
```sql
CREATE TABLE movimiento (
    id BIGINT PRIMARY KEY,
    fecha TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    tipo_movimiento VARCHAR(50),
    valor DECIMAL(15,2),
    saldo DECIMAL(15,2),
    cuenta_id BIGINT REFERENCES cuenta(id)
);
```

### 💾 **Datos de Ejemplo**

El script incluye datos de prueba basados en casos de uso reales:
- 👤 **José Lema** - Cliente con cuenta de ahorros
- 👤 **Marianela Montalvo** - Cliente con cuenta corriente
- 👤 **Juan Osorio** - Cliente con múltiples movimientos

---

## 🎯 **CASOS DE USO Implementados**

### **F1: CRUD Completo**
- ✅ Crear, leer, actualizar y eliminar clientes
- ✅ Crear, leer, actualizar y eliminar cuentas
- ✅ Registrar y consultar movimientos

### **F2: Registro de Movimientos Inteligente**
- ✅ Valores positivos automáticamente = **depósitos**
- ✅ Valores negativos automáticamente = **retiros**
- ✅ Actualización automática del saldo disponible
- ✅ Registro completo con fecha y hora

### **F3: Validación de Saldo Inteligente**
- ✅ Mensaje *"Saldo no disponible"* para movimientos sin saldo suficiente
- ✅ Validación automática antes de procesar retiros
- ✅ Prevención de saldos negativos no autorizados

### **F4: Reportes de Estado de Cuenta**
- ✅ Endpoint: `/reportes?fecha=inicio,fin&cliente=clienteId`
- ✅ Reporte por rango de fechas específico
- ✅ Filtros por cliente individual
- ✅ Formato JSON con detalles completos

### **F5: Pruebas Unitarias Completas**
- ✅ Tests para entidad Cliente con validaciones
- ✅ Tests para servicio de Movimientos con casos edge
- ✅ Cobertura de casos exitosos y manejo de errores

### **F6: Pruebas de Integración End-to-End**
- ✅ Tests completos para todos los controladores
- ✅ Validación de API con datos reales
- ✅ Verificación de flujos completos usuario-sistema

### **F7: Despliegue Docker Completo**
- ✅ Dockerfiles optimizados para cada microservicio
- ✅ Docker Compose con PostgreSQL y RabbitMQ
- ✅ Redes y volúmenes configurados correctamente

---

## 🎊 **RESUMEN FINAL - ¡Para recordar siempre!**

### 🧩 **¿Qué construimos?**

**Un banco digital completo** con:
- 🏦 **2 microservicios independientes** pero que trabajan en equipo
- 💾 **Base de datos robusta** con PostgreSQL
- 📨 **Sistema de mensajería** con RabbitMQ
- 🐳 **Contenerización completa** con Docker
- 📖 **Documentación interactiva** con Swagger
- 🧪 **Testing completo** unitario e integración
- 🚀 **CI/CD automatizado** con GitHub Actions

### 💡 **Conceptos Clave Aprendidos**

✅ **Microservicios** = Cajitas separadas que hacen 1 cosa muy bien
✅ **Patrones de Diseño** = Recetas probadas para cocinar código limpio
✅ **APIs REST** = Teléfonos para que las aplicaciones se comuniquen
✅ **Docker** = Cajas de mudanza para llevar software a cualquier lado
✅ **RabbitMQ** = Sistema postal para mensajes entre servicios
✅ **Base de Datos** = Biblioteca gigante organizada para guardar información
✅ **Tests Automatizados** = Experimentos para garantizar que todo funcione
✅ **CI/CD** = Robot que verifica y despliega código automáticamente

### 🌟 **¿Por qué es Genial esta Arquitectura?**

1. **🔧 Mantenible** - Cada servicio se puede arreglar por separado
2. **📈 Escalable** - Podemos crecer cada servicio según necesidad
3. **🛡️ Robusto** - Si un servicio falla, los otros siguen funcionando
4. **🚀 Rápido** - Desarrollo en paralelo por diferentes equipos
5. **🔄 Flexible** - Fácil agregar nuevos servicios o cambiar tecnologías
6. **🧪 Confiable** - Tests automatizados garantizan calidad
7. **📦 Portable** - Docker hace que funcione en cualquier ambiente

---

## 🎮 **¡A JUGAR CON EL BANCO!**

### 🚀 **Inicio Rápido:**
```bash
make start    # ¡Encender todo!
make logs     # Ver qué pasa
make test     # Verificar que funciona
make stop     # Apagar cuando termines
```

### 🌐 **URLs Importantes:**
- **Swagger Cliente**: http://localhost:8081/swagger-ui/index.html
- **Swagger Cuenta**: http://localhost:8082/swagger-ui/index.html
- **RabbitMQ Management**: http://localhost:15672 (guest/guest)

---

**¡Es como construir una ciudad con LEGO, donde cada pieza tiene su función pero todas trabajan juntas para hacer un banco súper genial!** 🏗️✨

---

*Documento generado automáticamente por Claude Code - Tu asistente de programación favorito* 🤖