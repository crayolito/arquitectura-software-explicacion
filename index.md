# Arquitectura de Software - Guía Completa

> MVC | Arquitectura Hexagonal | DDD | Clean Architecture

---

## 1. MVC (Model View Controller)

### Analogía del Restaurante

Para entender MVC, imagina un restaurante:

| Componente              | Rol en el Restaurante         | Función en Software                                |
| ----------------------- | ----------------------------- | -------------------------------------------------- |
| **Model** (Chef)        | Prepara la comida             | Maneja los datos y reglas de negocio. Solo cocina. |
| **Controller** (Mesero) | Toma pedidos y coordina       | Maneja la lógica. Solo atiende.                    |
| **View** (Mesa Bonita)  | Presenta la comida al cliente | Maneja la pantalla. Solo presenta.                 |

### Ejemplo Práctico: Sistema de Login

#### model.js

- Contiene la conexión a la base de datos para obtener los datos
- Puede autenticar y validar que los datos cumplan el formato
- Es como el regente: revisa a detalle si los datos son aptos

#### view.js

- Se comunica con el HTML mediante ID a los elementos
- Consulta si existe o no un elemento
- Envía mensajes al usuario
- Limpia campos, cambia colores, maneja visualización
- Base: hacer conexión a esos elementos HTML

#### controller.js

- Crea las referencias para iniciar el trabajo con View y Model
- Obtiene información del formulario
- Limpia los datos
- Realiza validación básica (si el formato es correcto)
- Si falla → llama a View para mostrar mensaje al usuario
- Si pasa las validaciones → procede a hacer autenticación con Model
- Al devolver respuesta (a veces es un objeto), procede a hacer otras tareas o mostrar cosas

### Problemas del MVC Tradicional

**Problema 1: Múltiples bases de datos**
Si tienes 10 modelos y en cada modelo está una base de datos diferente (pueden ser 4 distintas), imagina cambiar la nomenclatura en cada uno. ¡Nada que ver! Se pueden aplicar patrones de diseño para estos casos.

**Problema 2: Testing es una Pesadilla**

- Necesitas la base de datos corriendo
- Insertar datos de prueba
- Limpiar datos después del test

**Problema 3: Múltiples fuentes de datos**
¿Qué pasa si tenemos:

- Base de Datos (MySQL)
- Métricas (Redis Cache)
- Notificaciones (API Externa)

¿Cómo testeamos esto? Los controllers se vuelven nada mantenibles.

### Estructura de Carpetas MVC

```
proyecto_mvc/
│
├── models/
│   ├── user.js              ← Conexión DB + lógica de datos
│   ├── product.js
│   └── order.js
│
├── views/
│   ├── user/
│   │   ├── login.html
│   │   ├── register.html
│   │   └── profile.html
│   ├── product/
│   │   ├── list.html
│   │   └── detail.html
│   └── partials/
│       ├── header.html
│       └── footer.html
│
├── controllers/
│   ├── userController.js    ← Coordina Model + View
│   ├── productController.js
│   └── orderController.js
│
├── routes/
│   └── index.js             ← Define rutas
│
├── public/
│   ├── css/
│   ├── js/
│   └── images/
│
├── config/
│   └── database.js
│
└── app.js                   ← Punto de entrada
```

---

## 2. Arquitectura Hexagonal

_Creada por Alistair Cockburn. El nombre es referencial, puede tener más lados: 4, 8, 20._

### Características Principales

- Permite múltiples entradas (web, API, mobile, test)
- Permite múltiples salidas (MySQL, MongoDB, email, cache)
- El centro (core) está protegido
- Cada lado puede tener diferentes adaptadores

### Las 4 Capas

#### Capa 1: DOMINIO (El Centro - Lo más importante)

Aquí va la lógica de negocio PURA:

- Reglas de negocio
- Validación
- El mismo objeto (Usuario → Entities)
- Se puede hacer las reglas de negocio en la Entity
- Lo que puede hacer tu app (USE CASES)
- Validación de negocio: `IniciarSesiónCasoUso`
- Lo que devuelve el servidor: `IniciarSesionResultado`

> **CLAVE:** No conoce Flutter, no conoce HTTP, no conoce APIs, no conoce base de datos. Solo reglas de negocio.

#### Capa 2: PUERTOS (Interfaces/Contratos)

Contratos que definen QUÉ se puede hacer, pero NO cómo.

**Puerto de Salida** (para obtener datos externos):

```dart
abstract class AuthRepository {
  Future<User> login(String email, String password);
  Future<void> logout();
  Future<User> getCurrentUser();
}
```

**Puerto de Salida** (para guardar datos locales):

```dart
abstract class TokenStorage {
  Future<void> saveToken(String token);
  Future<String?> getToken();
  Future<void> clearToken();
}
```

**Puerto de Entrada** (para recibir comandos de UI):

```dart
abstract class LoginController {
  Future<void> handleLogin(String email, String password);
  Stream<LoginState> get stateStream;
}
```

> **CLAVE:** Son clases abstract o interfaces. Definen QUÉ se puede hacer, NO definen CÓMO se hace. Conectan el dominio con el mundo exterior.

#### Capa 3: ADAPTADORES (Implementaciones)

Implementaciones específicas de los puertos.

**Adaptador HTTP para API REST:**

```dart
class HttpAuthRepository implements AuthRepository {
  final http.Client client;
  final String baseUrl;

  HttpAuthRepository(this.client, this.baseUrl);

  @override
  Future<User> login(String email, String password) async {
    final response = await client.post(
      Uri.parse('$baseUrl/auth/login'),
      headers: {'Content-Type': 'application/json'},
      body: json.encode({'email': email, 'password': password})
    );

    if (response.statusCode == 200) {
      final data = json.decode(response.body);
      return User(
        id: data['id'],
        name: data['name'],
        email: data['email'],
        token: data['token']
      );
    }
    throw Exception('Login failed: ${response.statusCode}');
  }

  @override
  Future<void> logout() async {
    // Implementación HTTP para logout
  }

  @override
  Future<User> getCurrentUser() async {
    // Implementación HTTP para obtener usuario actual
  }
}
```

**Adaptador GraphQL (INTERCAMBIABLE):**

```dart
class GraphQLAuthRepository implements AuthRepository {
  final GraphQLClient client;

  GraphQLAuthRepository(this.client);

  @override
  Future<User> login(String email, String password) async {
    final result = await client.mutate(
      MutationOptions(
        document: gql('''
          mutation Login(\$email: String!, \$password: String!) {
            login(email: \$email, password: \$password) {
              id name email token
            }
          }
        '''),
        variables: {'email': email, 'password': password}
      )
    );

    if (result.hasException) {
      throw Exception(result.exception.toString());
    }

    final userData = result.data!['login'];
    return User(
      id: userData['id'],
      name: userData['name'],
      email: userData['email'],
      token: userData['token']
    );
  }

  @override
  Future<void> logout() async {
    // Implementación GraphQL para logout
  }

  @override
  Future<User> getCurrentUser() async {
    // Implementación GraphQL para obtener usuario actual
  }
}
```

**Adaptador SharedPreferences para almacenamiento local:**

```dart
class SharedPrefsTokenStorage implements TokenStorage {
  static const String _tokenKey = 'auth_token';

  @override
  Future<void> saveToken(String token) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString(_tokenKey, token);
  }

  @override
  Future<String?> getToken() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getString(_tokenKey);
  }

  @override
  Future<void> clearToken() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.remove(_tokenKey);
  }
}
```

**Adaptador SecureStorage (INTERCAMBIABLE):**

```dart
class SecureTokenStorage implements TokenStorage {
  final FlutterSecureStorage _storage = const FlutterSecureStorage();
  static const String _tokenKey = 'secure_auth_token';

  @override
  Future<void> saveToken(String token) async {
    await _storage.write(key: _tokenKey, value: token);
  }

  @override
  Future<String?> getToken() async {
    return await _storage.read(key: _tokenKey);
  }

  @override
  Future<void> clearToken() async {
    await _storage.delete(key: _tokenKey);
  }
}
```

> **CLAVE:** Implementaciones ESPECÍFICAS de los puertos. Aquí está el código HTTP, GraphQL, SharedPreferences, etc. Son INTERCAMBIABLES sin afectar el dominio.

#### Capa 4: UI/INFRAESTRUCTURA (Lo Externo)

Widgets de Flutter, configuraciones, frameworks externos.

```dart
// Widget de Flutter - SOLO UI
class LoginPage extends StatefulWidget {
  final LoginController loginController;

  const LoginPage({Key? key, required this.loginController}) : super(key: key);

  @override
  _LoginPageState createState() => _LoginPageState();
}

class _LoginPageState extends State<LoginPage> {
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Scaffold();
  }

  void _handleLogin() {
    // Solo llama al controller - SIN lógica de negocio
    widget.loginController.handleLogin(
      _emailController.text,
      _passwordController.text,
    );
  }

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }
}
```

> **CLAVE:** Solo es UI (Widgets, Navegación, Formularios). NO lógica de negocio, solo llama a controllers. Es Flutter específico (Scaffolds, TextFields, etc).

### Estructura de Carpetas Hexagonal

```
proyecto_hexagonal/
│
├── lib/
│   │
│   ├── domain/                      ← CAPA 1: El Centro
│   │   ├── entities/
│   │   │   ├── user.dart
│   │   │   └── product.dart
│   │   ├── use_cases/
│   │   │   ├── login_use_case.dart
│   │   │   ├── logout_use_case.dart
│   │   │   └── get_products_use_case.dart
│   │   └── value_objects/
│   │       ├── email.dart
│   │       └── password.dart
│   │
│   ├── ports/                       ← CAPA 2: Interfaces
│   │   ├── input/                   ← Puertos de entrada
│   │   │   ├── auth_controller.dart
│   │   │   └── product_controller.dart
│   │   └── output/                  ← Puertos de salida
│   │       ├── auth_repository.dart
│   │       ├── product_repository.dart
│   │       └── token_storage.dart
│   │
│   ├── adapters/                    ← CAPA 3: Implementaciones
│   │   ├── input/                   ← Adaptadores de entrada
│   │   │   └── auth_controller_impl.dart
│   │   └── output/                  ← Adaptadores de salida
│   │       ├── http_auth_repository.dart
│   │       ├── graphql_auth_repository.dart
│   │       ├── shared_prefs_token_storage.dart
│   │       └── secure_token_storage.dart
│   │
│   ├── infrastructure/              ← CAPA 4: Lo Externo
│   │   ├── ui/
│   │   │   ├── pages/
│   │   │   │   ├── login_page.dart
│   │   │   │   └── home_page.dart
│   │   │   └── widgets/
│   │   │       └── custom_button.dart
│   │   ├── config/
│   │   │   └── api_config.dart
│   │   └── di/
│   │       └── injection_container.dart
│   │
│   └── main.dart                    ← Conecta todo
│
└── test/
    ├── domain/
    ├── adapters/
    └── mocks/
```

---

## 3. Domain Driven Design (DDD)

### Conceptos Fundamentales

| Concepto            | ¿Qué es?                         | Ejemplo                        |
| ------------------- | -------------------------------- | ------------------------------ |
| Lenguaje Ubicuo     | Mismo vocabulario código/negocio | "Repartidor" no "User"         |
| Entidad             | Tiene ID único                   | Cliente, Pedido, Cuenta        |
| Objeto de Valor     | Solo datos, sin ID               | Dirección, Dinero, Coordenadas |
| Agregado            | Grupo con un jefe (raíz)         | Pedido → Artículos             |
| Repositorio         | Guarda/busca agregados           | RepositorioPedidos             |
| Servicio de Dominio | Lógica de varias entidades       | ServicioTransferencias         |

### Ejemplo de Capas

| Capa             | Componentes                                 |
| ---------------- | ------------------------------------------- |
| Objetos de Valor | Dinero, Dirección, ArtículoPedido           |
| Entidades        | Cliente, Repartidor                         |
| Agregados        | Pedido (raíz) + ArtículoPedido              |
| Repositorios     | RepoClientes, RepoRepartidores, RepoPedidos |
| Servicios        | ServicioCreacionPedidos                     |

### Bounded Context (Contextos Delimitados)

En Amazon o Mercado Libre un **PRODUCTO** es un problema grande porque hay muchas áreas (Catálogo, Inventario, Envío y Pagos). Cada área lo ve de distinta forma con características diferentes. Si ponemos todo en una entidad se puede volver inmantenible (A NIVEL DE EMPRESA POR ÁREAS).

La idea es simple: **EVENTOS DE DOMINIO**

| Concepto          | Qué es                                  |
| ----------------- | --------------------------------------- |
| Bounded Context   | Área del negocio con su propio lenguaje |
| Evento de Dominio | Anuncio de algo que ya pasó             |
| Publicador        | El contexto que genera el evento        |
| Suscriptor        | El contexto que escucha y reacciona     |

```
CONTEXTO A                     CONTEXTO B
     │                              │
     │  ──► publicar(evento) ──►    │
     │         │                    │
     │         └──► escuchar ──►    │
     │                              │
   (no se conocen directamente)
```

### Relaciones entre Contextos

| Situación               | Relación            | ¿Por qué?               |
| ----------------------- | ------------------- | ----------------------- |
| PEDIDOS ↔ RESTAURANTE   | Cliente-Proveedor   | Son equipos internos    |
| PEDIDOS ↔ REPARTO       | Cliente-Proveedor   | Son equipos internos    |
| REPARTO ↔ Google Maps   | Capa Anticorrupción | Externo y crítico       |
| NOTIFICACIONES ↔ Twilio | Capa Anticorrupción | Externo y crítico       |
| PEDIDOS ↔ API clima     | Conformista         | Externo pero no crítico |

### Truco para recordar

| Pregunta                          | Respuesta           |
| --------------------------------- | ------------------- |
| ¿Es interno y pueden hablar?      | Cliente-Proveedor   |
| ¿Es externo y te adaptas directo? | Conformista         |
| ¿Es externo y usas un traductor?  | Capa Anticorrupción |

### ¿Cuándo es "crítico"?

Usa **Capa Anticorrupción** si:

- El externo puede cambiar sin avisarte
- Tu sistema depende mucho de él
- Quieres poder cambiar de proveedor fácilmente

### Resumen de lo aprendido

| Tema                | Concepto clave                     |
| ------------------- | ---------------------------------- |
| Bounded Context     | Cada área tiene su propio lenguaje |
| Eventos de Dominio  | Comunicación desacoplada           |
| Context Mapping     | Mapa de relaciones entre contextos |
| Cliente-Proveedor   | Equipos internos que colaboran     |
| Conformista         | Te adaptas a un externo            |
| Capa Anticorrupción | Traductor que te protege           |

### Estructura de Carpetas DDD con Bounded Contexts

```
delivery_system/
│
├── shared/                     ← Código compartido entre contextos
│   ├── eventos/
│   │   └── publicador.py       ← El publicador de eventos
│   └── base/
│       └── evento_dominio.py   ← Clase base de eventos
│
├── contextos/                  ← Cada bounded context separado
│   │
│   ├── pedidos/                ══ CONTEXTO: PEDIDOS ══
│   │   ├── dominio/
│   │   │   ├── entidades/
│   │   │   │   └── pedido.py
│   │   │   ├── valores/
│   │   │   │   └── direccion.py
│   │   │   └── eventos/
│   │   │       ├── pedido_creado.py
│   │   │       └── pedido_cancelado.py
│   │   ├── aplicacion/
│   │   │   └── servicio_pedidos.py
│   │   └── infraestructura/
│   │       └── repositorio_pedidos_postgres.py
│   │
│   ├── restaurante/            ══ CONTEXTO: RESTAURANTE ══
│   │   ├── dominio/
│   │   │   ├── entidades/
│   │   │   │   └── orden_cocina.py
│   │   │   └── eventos/
│   │   │       ├── orden_recibida.py
│   │   │       └── orden_preparada.py
│   │   ├── aplicacion/
│   │   │   └── servicio_cocina.py
│   │   └── infraestructura/
│   │       └── repositorio_ordenes.py
│   │
│   ├── reparto/                ══ CONTEXTO: REPARTO ══
│   │   ├── dominio/
│   │   │   ├── entidades/
│   │   │   │   └── repartidor.py
│   │   │   └── eventos/
│   │   │       ├── repartidor_asignado.py
│   │   │       └── orden_entregada.py
│   │   ├── aplicacion/
│   │   │   └── servicio_reparto.py
│   │   └── infraestructura/
│   │       └── repositorio_repartidores.py
│   │
│   └── pagos/                  ══ CONTEXTO: PAGOS ══
│       ├── dominio/
│       │   └── eventos/
│       │       └── pago_procesado.py
│       ├── aplicacion/
│       │   └── servicio_pagos.py
│       └── infraestructura/
│           └── adaptador_mercadopago.py   ← ACL aquí
│
└── main.py                     ← Conecta todo
```

### Lo importante de la estructura

**1. Cada contexto es independiente:**

```
contextos/
    ├── pedidos/       ← Equipo A trabaja aquí
    ├── restaurante/   ← Equipo B trabaja aquí
    ├── reparto/       ← Equipo C trabaja aquí
    └── pagos/         ← Equipo D trabaja aquí
```

No se pisan entre sí.

**2. Dentro de cada contexto hay capas:**

```
pedidos/
    ├── dominio/          ← Reglas de negocio
    ├── aplicacion/       ← Casos de uso
    └── infraestructura/  ← Base de datos, APIs externas
```

Es como Hexagonal pero dentro de cada contexto.

**3. La Capa Anticorrupción va en infraestructura:**

```
pagos/
    └── infraestructura/
        └── adaptador_mercadopago.py   ← Traductor aquí
```

### ¿Cómo se conectan los contextos?

En `main.py`:

```python
# 1. Crear publicador central
publicador = PublicadorEventos()

# 2. Crear contextos
ctx_pedidos = ContextoPedidos(publicador)
ctx_restaurante = ContextoRestaurante(publicador)
ctx_reparto = ContextoReparto(publicador)

# 3. Suscribir eventos
publicador.suscribir(PagoProcesado, ctx_restaurante.cuando_pago_procesado)
publicador.suscribir(OrdenPreparada, ctx_reparto.cuando_orden_preparada)
publicador.suscribir(OrdenPreparada, ctx_pedidos.cuando_orden_preparada)
```

### Diagrama visual

```
┌──────────────────────────────────────────────────────────┐
│                        main.py                           │
│                    (conecta todo)                        │
└─────────────────────────┬────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │ PEDIDOS  │    │RESTAURAN.│    │ REPARTO  │
    ├──────────┤    ├──────────┤    ├──────────┤
    │ dominio  │    │ dominio  │    │ dominio  │
    │ aplicac. │    │ aplicac. │    │ aplicac. │
    │ infra.   │    │ infra.   │    │ infra.   │
    └──────────┘    └──────────┘    └──────────┘
          │               │               │
          └───────────────┼───────────────┘
                          ▼
               ┌────────────────────┐
               │  PUBLICADOR        │
               │  (eventos entre    │
               │   contextos)       │
               └────────────────────┘
```

---

## 4. Clean Architecture

_La arquitectura del TIO BOB (Robert C. Martin)_

**Principio fundamental:** Las reglas de negocio NO deben depender de NADA externo.

### Analogía del Hospital

En el **CENTRO** está el **CONOCIMIENTO MÉDICO**:

- Cómo diagnosticar enfermedades
- Qué tratamientos funcionan
- Protocolos de emergencia

Este conocimiento **NO CAMBIA** si:

- Cambias el sistema de citas (de papel a computadora)
- Cambias el edificio
- Cambias los uniformes
- Cambias el sistema de facturación

**Los DOCTORES (reglas de negocio) saben medicina SIN IMPORTAR qué herramientas usen.**

### Diagrama de Círculos

```
┌─────────────────────────────────────────────────┐
│           FRAMEWORKS & DRIVERS                   │
│  (Web, UI, DB, Dispositivos externos)           │
│    ┌─────────────────────────────────────┐      │
│    │      INTERFACE ADAPTERS              │      │
│    │  (Controllers, Gateways, Presenters) │      │
│    │    ┌─────────────────────────┐      │      │
│    │    │     USE CASES           │      │      │
│    │    │  (Reglas de aplicación) │      │      │
│    │    │    ┌─────────────┐      │      │      │
│    │    │    │  ENTITIES   │      │      │      │
│    │    │    │  (Reglas de │      │      │      │
│    │    │    │   negocio)  │      │      │      │
│    │    │    └─────────────┘      │      │      │
│    │    └─────────────────────────┘      │      │
│    └─────────────────────────────────────┘      │
└─────────────────────────────────────────────────┘

LA REGLA DE DEPENDENCIA:
─────────────────────────
Las flechas SIEMPRE apuntan hacia ADENTRO
Lo de afuera conoce lo de adentro
Lo de adentro NO conoce lo de afuera
```

### Los 4 Círculos

| Círculo     | Nombre               | Contiene                |
| ----------- | -------------------- | ----------------------- |
| 1 (Centro)  | Entities             | Reglas de negocio puras |
| 2           | Use Cases            | Acciones + Interfaces   |
| 3           | Interface Adapters   | Controllers, Presenters |
| 4 (Externo) | Frameworks & Drivers | DB, Web, APIs externas  |

### Círculo 1: ENTITIES (El Centro - Lo más importante)

Son las **REGLAS DE NEGOCIO** más fundamentales de tu empresa. Existirían aunque NO hubiera computadoras.

**Ejemplo Hospital:**

- Un Paciente tiene historial médico
- Un Diagnóstico requiere síntomas
- Un Tratamiento tiene dosis máximas

**Ejemplo E-commerce:**

- Un Pedido no puede tener precio negativo
- Un Producto tiene stock mínimo
- Un Descuento no puede superar el 100%

### Círculo 2: USE CASES (Casos de Uso)

Son las **ACCIONES ESPECÍFICAS** que tu aplicación permite hacer. Orquestan las Entities.

**Ejemplo Hospital:**

- "Registrar nuevo paciente"
- "Agendar cita con especialista"
- "Generar receta médica"

**Ejemplo E-commerce:**

- "Agregar producto al carrito"
- "Procesar pago"
- "Aplicar cupón de descuento"

### Círculo 3: INTERFACE ADAPTERS (Adaptadores)

**TRADUCEN** datos entre los Use Cases y el mundo exterior.

- **Controller:** Recibe HTTP, lo convierte a datos del Use Case
- **Presenter:** Toma resultado del Use Case, lo convierte a JSON/HTML
- **Gateway:** Convierte Entity a formato de base de datos

### Círculo 4: FRAMEWORKS & DRIVERS (Lo más externo)

Todo lo **EXTERNO y REEMPLAZABLE:**

- Base de datos (MySQL, MongoDB)
- Framework web (Express, Django)
- UI (React, Angular)
- APIs externas

### LA REGLA DE DEPENDENCIA

Esta es la regla más importante de Clean Architecture:

> **"El código solo puede DEPENDER de cosas que están MÁS ADENTRO, nunca más afuera"**

```
4 → 3 → 2 → 1    ✅ Correcto

1 → 2 → 3 → 4    ❌ PROHIBIDO
```

### Analogía: El Presidente de una Empresa

```
┌─────────────────┐
│   PRESIDENTE    │  ← Toma decisiones importantes
│   (Entity)      │     NO sabe qué software usa la empresa
└────────┬────────┘
         │
┌────────▼────────┐
│    GERENTES     │  ← Ejecutan estrategias
│   (Use Cases)   │     Conocen al presidente, NO al técnico de IT
└────────┬────────┘
         │
┌────────▼────────┐
│   SECRETARIAS   │  ← Traducen y comunican
│   (Adapters)    │     Conocen gerentes, hablan con externos
└────────┬────────┘
         │
┌────────▼────────┐
│  PROVEEDORES    │  ← Servicios externos
│  (Frameworks)   │     Conocen cómo contactar la empresa
└─────────────────┘
```

El **PRESIDENTE** no sabe (ni le importa) si usan:

- Gmail o Outlook
- Windows o Mac
- MySQL o MongoDB

Él solo sabe las **REGLAS DEL NEGOCIO**.

### Inversión de Dependencias

**¿Qué pasa si Entity necesita guardar un PEDIDO?** ¿Cómo sabe qué base de datos usar?

En lugar de que Entity **LLAME** a MySQL... Entity define **QUÉ necesita** (una interfaz) y MySQL **IMPLEMENTA** esa interfaz.

```
┌─────────────────────────────────────────────────┐
│  CÍRCULO 2 (Use Case)                           │
│                                                 │
│  interface RepositorioPedidos {                 │
│      guardar(pedido)                            │
│      buscarPorId(id)                            │
│  }                                              │
│                                                 │
│  // Use Case USA la interfaz, no MySQL          │
└─────────────────────────────────────────────────┘
              ▲
              │ implementa
              │
┌─────────────────────────────────────────────────┐
│  CÍRCULO 4 (Framework)                          │
│                                                 │
│  class MySQLRepositorioPedidos                  │
│      implements RepositorioPedidos {            │
│                                                 │
│      guardar(pedido) {                          │
│          mysql.execute("INSERT...")             │
│      }                                          │
│  }                                              │
└─────────────────────────────────────────────────┘
```

### Resumen de los 4 Círculos

| Círculo | Nombre     | Contiene                |
| ------- | ---------- | ----------------------- |
| 1       | Entities   | Reglas de negocio puras |
| 2       | Use Cases  | Acciones + Interfaces   |
| 3       | Adapters   | Controllers, Presenters |
| 4       | Frameworks | DB, Web, APIs externas  |

### La Regla de Oro

```
┌─────────────────────────────────────────┐
│                                         │
│   DEPENDENCIAS → SIEMPRE HACIA ADENTRO  │
│                                         │
│   4 → 3 → 2 → 1    ✅                   │
│   1 → 2 → 3 → 4    ❌ PROHIBIDO         │
│                                         │
└─────────────────────────────────────────┘
```

### Beneficios de Clean Architecture

1. **TESTEABLE:** Puedes probar Use Cases con repositorios falsos (mocks)

2. **INDEPENDIENTE DE FRAMEWORKS:** Cambiar Express → Fastify no afecta tu negocio

3. **INDEPENDIENTE DE BASE DE DATOS:** Cambiar MySQL → MongoDB solo cambia Círculo 4

4. **INDEPENDIENTE DE UI:** Mismo negocio para Web, Mobile, CLI

### Estructura de Carpetas Clean Architecture

```
src/
├── entities/              ← Círculo 1
│   └── Pedido.ts
│
├── use-cases/             ← Círculo 2
│   ├── CrearPedido.ts
│   ├── CancelarPedido.ts
│   └── interfaces/
│       └── PedidoRepository.ts
│
├── adapters/              ← Círculo 3
│   ├── controllers/
│   │   └── PedidoController.ts
│   └── presenters/
│       └── PedidoPresenter.ts
│
├── frameworks/            ← Círculo 4
│   ├── database/
│   │   ├── MySQLPedidoRepository.ts
│   │   └── MongoPedidoRepository.ts
│   └── web/
│       └── ExpressServer.ts
│
└── main.ts                ← Conecta todo
```

---

## 5. Comparación: Clean Architecture vs Hexagonal

| Concepto       | Hexagonal             | Clean Architecture               |
| -------------- | --------------------- | -------------------------------- |
| Centro         | Domain                | Entities                         |
| Acciones       | Ports (interfaces)    | Use Cases                        |
| Traducciones   | Adapters              | Interface Adapters               |
| Externos       | Infrastructure        | Frameworks/Drivers               |
| Idea principal | Puertos y Adaptadores | Círculos con dependencia interna |

**EN ESENCIA: ¡Son casi lo mismo!** Ambas protegen el negocio de lo externo.

---

## 6. Guía de Decisión

### ¿Cuándo usar cada patrón?

| Patrón                 | USA CUANDO...                                    | EJEMPLO REAL                                                  | NO USES CUANDO...                    |
| ---------------------- | ------------------------------------------------ | ------------------------------------------------------------- | ------------------------------------ |
| **MVC / MVP / MVVM**   | • Usuario ve pantallas                           | ✅ Página de login                                            | • Solo tienes API REST sin pantallas |
|                        | • Hay formularios                                | ✅ Dashboard con gráficos                                     | • Es un script que corre en terminal |
|                        | • Click, escribir, navegar                       | ✅ Carrito de compras                                         | • Microservicio backend              |
|                        |                                                  | ✅ App mobile de tareas                                       |                                      |
| **HEXAGONAL**          | • Hoy usas MySQL, mañana quizás PostgreSQL       | ✅ App que hoy usa MySQL pero podría usar MongoDB             | • Proyecto menor a 2 meses           |
|                        | • Conectas con APIs externas que podrían cambiar | ✅ Sistema que consume Stripe y podría cambiar a PayPal       | • Prototipo para validar una idea    |
|                        | • Misma lógica para web, mobile y CLI            | ✅ Backend para web + mobile                                  | • CRUD simple                        |
|                        |                                                  |                                                               | • Nunca cambiarás de DB              |
| **DDD**                | • Experto dice "depende de varios factores"      | ✅ "Préstamo se aprueba si score > 700 Y ingresos > 3x cuota" | • Solo guardas y muestras datos      |
|                        | • Vocabulario específico del negocio             | ✅ "Descuento depende de cliente, temporada y cantidad"       | • No hay reglas complejas            |
|                        | • Reglas cambian según contexto                  |                                                               | • Blog o landing page                |
|                        |                                                  |                                                               | • Proyecto menor a 3 meses           |
|                        |                                                  |                                                               | • Equipo de 1-2 personas             |
| **CLEAN ARCHITECTURE** | • Sistema vivirá +3 años                         | ✅ Sistema bancario                                           | • Startup validando idea             |
|                        | • Equipo de 5+ developers                        | ✅ ERP empresarial                                            | • MVP en 2 semanas                   |
|                        | • Tests son críticos                             | ✅ Sistema hospitalario                                       | • Proyecto con 1-2 personas          |
|                        | • Tecnologías podrían cambiar                    | ✅ E-commerce grande                                          | • Prototipo desechable               |

### Tabla de Combinaciones

| Combinación       | ¿Se puede?    | Cuándo hacerlo                                            |
| ----------------- | ------------- | --------------------------------------------------------- |
| MVC + Hexagonal   | ✅            | App web con múltiples DB/APIs                             |
| Hexagonal + DDD   | ✅ (COMÚN)    | Dominio complejo + flexibilidad técnica. MUY RECOMENDADO. |
| Clean + DDD       | ✅ (COMÚN)    | Proyectos enterprise grandes. Entities = DDD Entities     |
| Hexagonal + Clean | ⚠️ REDUNDANTE | Son casi iguales. Elige UNO. No combines ambos.           |
| MVC + DDD         | ✅            | App web con dominio complejo                              |
| Los 4 juntos      | ❌            | Sobreingeniería. Muy complejo.                            |

### Decisión Rápida por Tipo de Proyecto

| Tipo de Proyecto               | USA ESTO                       |
| ------------------------------ | ------------------------------ |
| Landing page / Blog            | MVC simple                     |
| CRUD simple (todo list, notas) | MVC                            |
| API REST pequeña               | MVC o Hexagonal ligero         |
| E-commerce mediano             | Hexagonal + DDD básico         |
| Sistema bancario               | Clean/Hexagonal + DDD completo |
| ERP / Sistema hospitalario     | Clean/Hexagonal + DDD completo |
| Startup validando idea         | MVC simple (velocidad primero) |
| Microservicio pequeño          | Hexagonal ligero               |
| Aplicación mobile              | MVVM + Hexagonal               |

### Preguntas para Decidir

**PREGUNTA 1: ¿Tiene interfaz de usuario?**

```
│
├─ SÍ → Necesitas MVC/MVP/MVVM
│       │
│       └─ ¿Web? → MVC
│          ¿Mobile? → MVVM o MVP
│          ¿Desktop? → MVVM
│
└─ NO (solo API/backend) → No necesitas MVC
```

**PREGUNTA 2: ¿Podrías cambiar de tecnología?**

```
│
├─ SÍ ("quizás cambiemos de DB") → Hexagonal o Clean
│
└─ NO ("siempre será MySQL y Express") → MVC basta
```

**PREGUNTA 3: ¿El negocio tiene reglas complejas?**

```
│
├─ SÍ ("depende de muchos factores") → DDD
│   │
│   └─ ¿Hay múltiples equipos/dominios? → DDD + Bounded Contexts
│
└─ NO ("solo guarda y muestra datos") → No necesitas DDD
```

**PREGUNTA 4: ¿Cuánto durará el proyecto?**

```
│
├─ Menos de 6 meses → MVC simple
│
├─ 6 meses - 2 años → Hexagonal
│
└─ Más de 2 años → Clean/Hexagonal + DDD
```

### Errores Comunes a Evitar

|                                                       |                                                               |
| ----------------------------------------------------- | ------------------------------------------------------------- |
| ❌ ERROR: Usar DDD para un CRUD simple                | ✅ BIEN: DDD solo cuando hay reglas de negocio complejas      |
| ❌ ERROR: Clean Architecture para un MVP de startup   | ✅ BIEN: MVP rápido con MVC, refactorizar después             |
| ❌ ERROR: Hexagonal + Clean juntos (son casi iguales) | ✅ BIEN: Elige UNO de los dos                                 |
| ❌ ERROR: Aplicar TODO "por si acaso"                 | ✅ BIEN: Empezar simple, agregar complejidad cuando necesites |

---

## Regla de Oro Final

> **"La mejor arquitectura es la MÁS SIMPLE que resuelve tu problema ACTUAL"**
>
> Siempre puedes refactorizar después.
> No puedes recuperar tiempo perdido en sobreingeniería.

---

## Para el Futuro

- **CQRS (Command Query Responsibility Segregation):** Separar lecturas de escrituras
- **Event Sourcing:** Guardar eventos en lugar de estado
- **Microservicios:** Dividir la aplicación en servicios independientes
