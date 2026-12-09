# Modelo de datos — Plataforma de Eventos y Talleres

**Trabajo Práctico Intermedio · Evaluación Bases de Datos: Diseño de Esquema**

---

## Índice

1. [Elección del dominio](#1-elección-del-dominio)
2. [Diagrama del modelo](#2-diagrama-del-modelo)
3. [Justificación de embeber vs. referenciar](#3-justificación-de-embeber-vs-referenciar)
4. [Índices propuestos](#4-índices-propuestos)
5. [Documentos de ejemplo](#5-documentos-de-ejemplo)

---

## 1. Elección del dominio

> **Una plataforma donde los administradores publican eventos y talleres (música, cocina, tecnología, arte) organizados por categoría, y los clientes registrados los consultan y se inscriben.**

| Entidad obligatoria | En este dominio | Colección |
|---|---|---|
| Usuarios | Administradores y clientes de la plataforma | `usuarios` |
| Entidad Principal | El evento o taller que se publica | `eventos` |
| Entidad Referenciada | La categoría del evento | `categorias` |
| *(adicional)* | La inscripción de un cliente a un evento | `inscripciones` |

**Roles** (campo `rol` en `usuarios`):

- `admin`: crea, edita y cancela eventos; administra las categorías; ve los inscriptos.
- `cliente`: ve los eventos publicados, se inscribe y cancela sus inscripciones.

---

## 2. Diagrama del modelo

**Diagrama en dbdiagram.io:** [TP Intermedio – Modelo de datos – Plataforma de Eventos y Talleres](https://dbdiagram.io/d/6b18af8d7fe2b5c7124ec319)

```mermaid
erDiagram
    categorias ||--o{ eventos : "clasifica (1:N)"
    usuarios ||--o{ eventos : "crea - admin (1:N)"
    usuarios ||--o{ inscripciones : "realiza (1:N)"
    eventos ||--o{ inscripciones : "recibe (1:N)"

    usuarios {
        ObjectId _id PK
        String nombre "requerido"
        String apellido "requerido"
        String email UK "requerido, único"
        String password "requerido, hash"
        String rol "enum: admin | cliente"
        String telefono "opcional"
        Boolean activo "default true"
        Date createdAt
        Date updatedAt
    }

    categorias {
        ObjectId _id PK
        String nombre UK "requerido, único"
        String descripcion
        Boolean activa "default true"
        Date createdAt
        Date updatedAt
    }

    eventos {
        ObjectId _id PK
        String titulo "requerido"
        String descripcion "requerido"
        ObjectId categoria FK "ref categorias, requerido"
        ObjectId creadoPor FK "ref usuarios, requerido"
        Date fechaInicio "requerido"
        Date fechaFin "requerido"
        String modalidad "enum: presencial | virtual"
        Object ubicacion "EMBEBIDO: lugar, direccion, ciudad"
        String enlaceVirtual "solo si es virtual"
        Number cupoMaximo "requerido, min 1"
        Number precio "min 0, default 0"
        Array etiquetas "Array de String"
        String estado "enum: borrador | publicado | cancelado | finalizado"
        Date createdAt
        Date updatedAt
    }

    inscripciones {
        ObjectId _id PK
        ObjectId usuario FK "ref usuarios, requerido"
        ObjectId evento FK "ref eventos, requerido"
        String estado "enum: confirmada | cancelada | asistio"
        Date createdAt "fecha de inscripción"
        Date updatedAt
    }
```

### Relaciones

| Relación | Cardinalidad | Cómo se implementa |
|---|---|---|
| Categoría → Evento | **1:N**: una categoría agrupa muchos eventos y cada evento tiene una sola categoría | `eventos.categoria` guarda el `ObjectId` de la categoría |
| Usuario (admin) → Evento | **1:N**: un admin crea muchos eventos | `eventos.creadoPor` guarda el `ObjectId` del usuario |
| Usuario → Inscripción | **1:N**: un cliente puede tener muchas inscripciones | `inscripciones.usuario` |
| Evento → Inscripción | **1:N**: un evento recibe muchas inscripciones | `inscripciones.evento` |
| Usuario ↔ Evento | **N:M** (resultado de las dos anteriores) | La colección `inscripciones` une a cada cliente con cada evento |

### Detalle de campos por colección

#### `usuarios`

| Campo | Tipo | Reglas | Descripción |
|---|---|---|---|
| `_id` | ObjectId | Automático | Identificador generado por MongoDB |
| `nombre` | String | required, trim, minlength 2 | Nombre |
| `apellido` | String | required, trim, minlength 2 | Apellido |
| `email` | String | required, **unique**, lowercase, trim, match formato email | Se usa para iniciar sesión |
| `password` | String | required, minlength 8 | Se guarda **hasheada**, nunca en texto plano |
| `rol` | String | enum `["admin", "cliente"]`, default `"cliente"` | **Diferencia los roles** |
| `telefono` | String | Opcional | String y no Number: puede llevar `+`, guiones o ceros adelante |
| `activo` | Boolean | default `true` | Permite dar de baja sin borrar el documento |
| `createdAt` / `updatedAt` | Date | Automáticos (`timestamps: true`) | Fechas de alta y última modificación |

#### `categorias` *(Entidad Referenciada)*

| Campo | Tipo | Reglas | Descripción |
|---|---|---|---|
| `_id` | ObjectId | Automático | Identificador |
| `nombre` | String | required, **unique**, trim | Ej.: "Música", "Cocina" |
| `descripcion` | String | Opcional | Texto breve para mostrar en el filtro |
| `activa` | Boolean | default `true` | Oculta la categoría sin perder los eventos asociados |
| `createdAt` / `updatedAt` | Date | Automáticos | |

#### `eventos` *(Entidad Principal)*

| Campo | Tipo | Reglas | Descripción |
|---|---|---|---|
| `_id` | ObjectId | Automático | Identificador |
| `titulo` | String | required, trim, minlength 3 | Nombre del evento |
| `descripcion` | String | required | Detalle del evento |
| `categoria` | **ObjectId** | required, `ref: "Categoria"` | **Referencia obligatoria** a `categorias` |
| `creadoPor` | ObjectId | required, `ref: "Usuario"` | Admin que publicó el evento |
| `fechaInicio` | Date | required | Inicio del evento |
| `fechaFin` | Date | required, posterior a `fechaInicio` | Fin del evento |
| `modalidad` | String | enum `["presencial", "virtual"]`, required | |
| `ubicacion` | **Object (embebido)** | Requerido si es presencial | `{ lugar: String, direccion: String, ciudad: String }` |
| `enlaceVirtual` | String | Requerido si es virtual | Link de la videollamada |
| `cupoMaximo` | Number | required, min 1 | Cantidad máxima de inscriptos |
| `precio` | Number | min 0, default 0 | En pesos argentinos; 0 = gratuito |
| `etiquetas` | **Array** de String | default `[]` | Palabras clave para búsquedas |
| `estado` | String | enum `["borrador", "publicado", "cancelado", "finalizado"]`, default `"borrador"` | Solo los `publicado` se muestran a los clientes |
| `createdAt` / `updatedAt` | Date | Automáticos | |

#### `inscripciones`

| Campo | Tipo | Reglas | Descripción |
|---|---|---|---|
| `_id` | ObjectId | Automático | Identificador |
| `usuario` | ObjectId | required, `ref: "Usuario"` | Cliente que se inscribe |
| `evento` | ObjectId | required, `ref: "Evento"` | Evento al que se inscribe |
| `estado` | String | enum `["confirmada", "cancelada", "asistio"]`, default `"confirmada"` | Situación de la inscripción |
| `createdAt` | Date | Automático | Funciona como **fecha de inscripción** |
| `updatedAt` | Date | Automático | Fecha del último cambio de estado |

> **Cupos disponibles:** no se guardan como campo. Se calculan contando las inscripciones `confirmada` del evento y restándolas de `cupoMaximo`. Guardar el número aparte duplicaría un dato que se puede desincronizar.

---

## 3. Justificación de embeber vs. referenciar

### 3.1 Por qué las categorías van en una colección aparte

En cada evento guardo solamente el `ObjectId` de su categoría, en lugar de copiar la categoría completa adentro del evento. Esto es por varias razones.

La primera es que muchos eventos comparten la misma categoría. Si la embebiera, "Cocina" con su descripción quedaría repetida en cada taller de cocina, y esa es justamente la duplicación que conviene evitar.

También pensé en qué pasa cuando hay que cambiar algo. Si el admin decide renombrar "Arte" a "Arte y Diseño", con la referencia alcanza con modificar un único documento de `categorias`, y todos los eventos pasan a mostrar el nombre nuevo. Con la categoría embebida tendría que actualizar evento por evento, y si se escapa uno, la misma categoría aparecería con dos nombres distintos.

Además, las categorías tienen vida propia. El admin las crea antes de cargar los eventos, y la app las necesita para armar el menú de filtros, incluso las que todavía no tienen ningún evento. Si solo existieran dentro de los eventos, una categoría nueva no aparecería en ningún lado hasta que alguien le cargara un evento.

Tener una lista cerrada de categorías también evita errores de tipeo. Si cada evento llevara el nombre escrito a mano, tarde o temprano aparecerían "cocina", "Cocína" y "COCINA" como si fueran tres categorías distintas, y el filtro dejaría de funcionar bien. Por otro lado, filtrar por un `ObjectId` indexado es más rápido y más confiable que comparar textos.


El contra de referenciar es que, para mostrar el nombre de la categoría junto al evento, necesito un `populate("categoria")`, que es una consulta extra. Me parece un costo razonable: la colección de categorías es chica y el `populate` se hace una sola vez para todo el listado, no evento por evento.

### 3.2 Las otras referencias

El campo `creadoPor` de cada evento también es una referencia, en este caso al usuario admin que lo publicó. Los datos de un usuario cambian con el tiempo (puede actualizar su email o darse de baja), así que copiarlos en cada evento sería duplicar información personal que después quedaría desactualizada.

Las inscripciones las separé en su propia colección. La alternativa era guardar dentro de cada evento un array con las referencias a los usuarios inscriptos, pero la descarté por tres motivos:

- Una inscripción tiene datos propios, como su estado y la fecha en que se hizo, que no son ni del usuario ni del evento.
- En un evento con mucho cupo, ese array crecería sin límite y el documento del evento se volvería cada vez más pesado.
- La necesito consultar desde los dos lados: el admin quiere ver quiénes se anotaron a un evento y el cliente quiere ver a qué eventos está anotado. Con una colección propia, las dos consultas son directas y se pueden indexar.

### 3.3 Lo que sí embebí

La ubicación de cada evento (`lugar`, `direccion` y `ciudad`) va embebida como un objeto dentro del evento. Es información que le pertenece a ese evento, es chica, no se usa en ningún otro lado y siempre se muestra junto con él, en la ficha del evento. Separarla en otra colección me obligaría a hacer un `populate` sin ganar nada a cambio. Si en el futuro muchos eventos se hicieran en los mismos lugares (por ejemplo, un centro cultural con varias salas), ahí sí tendría sentido crear una colección `lugares` y referenciarla, pero por ahora creo que no hace falta.

Las etiquetas también van embebidas, como un array de textos ("principiantes", "gratis", "online"). Son palabras sueltas que solo describen a ese evento, no tienen datos propios y se leen siempre junto con él.

---

## 4. Índices propuestos

Estos son los índices que le pondría a la base y para qué sirve cada uno:

| # | Colección | Índice | Tipo | Para qué sirve |
|---|---|---|---|---|
| 1 | `usuarios` | `{ email: 1 }` | **Único** | Impide registrar dos usuarios con el mismo email y acelera la búsqueda del usuario al iniciar sesión. |
| 2 | `categorias` | `{ nombre: 1 }` | **Único** | Evita categorías duplicadas ("Música" dos veces) y acelera la búsqueda por nombre. |
| 3 | `eventos` | `{ categoria: 1 }` | Simple | Acelera el filtro principal de la app: "eventos de la categoría X". |
| 4 | `eventos` | `{ fechaInicio: 1 }` | Simple | Acelera el listado de próximos eventos ordenados por fecha y las búsquedas por rango de fechas. |
| 5 | `eventos` | `{ creadoPor: 1 }` | Simple | Permite al admin listar rápido los eventos que publicó. |
| 6 | `inscripciones` | `{ usuario: 1, evento: 1 }` | **Único compuesto** | Impide que un cliente se inscriba dos veces al mismo evento. Además acelera "mis inscripciones", porque empieza por `usuario`. |
| 7 | `inscripciones` | `{ evento: 1 }` | Simple | Acelera la lista de inscriptos de un evento y el conteo para calcular los cupos disponibles. |

---

## 5. Documentos de ejemplo

Los documentos usan el formato **Extended JSON** (`$oid` para ObjectId y `$date` para Date) para respetar los tipos de cada campo. Los `_id` son fijos para que las referencias entre colecciones coincidan.

**Mapa de IDs** (para seguir las referencias):

| Prefijo del `_id` | Colección |
|---|---|
| `665a…` | usuarios |
| `665b…` | categorias |
| `665c…` | eventos |
| `665d…` | inscripciones |

### 5.1 `usuarios` (4 documentos)

```json
[
  {
    "_id": { "$oid": "665a00000000000000000001" },
    "nombre": "Lucía",
    "apellido": "Fernández",
    "email": "lucia.fernandez@eventos.com",
    "password": "$2b$10$hashDeEjemplo.NoEsUnaClaveReal.Admin0001",
    "rol": "admin",
    "telefono": "+54 11 5555-0001",
    "activo": true,
    "createdAt": { "$date": "2026-10-01T12:00:00Z" },
    "updatedAt": { "$date": "2026-10-01T12:00:00Z" }
  },
  {
    "_id": { "$oid": "665a00000000000000000002" },
    "nombre": "Tomás",
    "apellido": "Herrera",
    "email": "tomas.herrera@mail.com",
    "password": "$2b$10$hashDeEjemplo.NoEsUnaClaveReal.Clie0002",
    "rol": "cliente",
    "telefono": "+54 11 5555-0002",
    "activo": true,
    "createdAt": { "$date": "2026-10-15T14:30:00Z" },
    "updatedAt": { "$date": "2026-10-15T14:30:00Z" }
  },
  {
    "_id": { "$oid": "665a00000000000000000003" },
    "nombre": "Sofía",
    "apellido": "Martínez",
    "email": "sofia.martinez@mail.com",
    "password": "$2b$10$hashDeEjemplo.NoEsUnaClaveReal.Clie0003",
    "rol": "cliente",
    "activo": true,
    "createdAt": { "$date": "2026-10-20T09:15:00Z" },
    "updatedAt": { "$date": "2026-11-02T18:40:00Z" }
  },
  {
    "_id": { "$oid": "665a00000000000000000004" },
    "nombre": "Diego",
    "apellido": "Paz",
    "email": "diego.paz@mail.com",
    "password": "$2b$10$hashDeEjemplo.NoEsUnaClaveReal.Clie0004",
    "rol": "cliente",
    "telefono": "+54 351 555-0004",
    "activo": false,
    "createdAt": { "$date": "2026-11-05T20:00:00Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00Z" }
  }
]
```

### 5.2 `categorias` (4 documentos)

```json
[
  {
    "_id": { "$oid": "665b00000000000000000001" },
    "nombre": "Música",
    "descripcion": "Recitales, jams y clases de instrumentos.",
    "activa": true,
    "createdAt": { "$date": "2026-10-01T12:10:00Z" },
    "updatedAt": { "$date": "2026-10-01T12:10:00Z" }
  },
  {
    "_id": { "$oid": "665b00000000000000000002" },
    "nombre": "Cocina",
    "descripcion": "Talleres de cocina y pastelería para todos los niveles.",
    "activa": true,
    "createdAt": { "$date": "2026-10-01T12:11:00Z" },
    "updatedAt": { "$date": "2026-10-01T12:11:00Z" }
  },
  {
    "_id": { "$oid": "665b00000000000000000003" },
    "nombre": "Tecnología",
    "descripcion": "Charlas y workshops de programación y herramientas digitales.",
    "activa": true,
    "createdAt": { "$date": "2026-10-01T12:12:00Z" },
    "updatedAt": { "$date": "2026-10-01T12:12:00Z" }
  },
  {
    "_id": { "$oid": "665b00000000000000000004" },
    "nombre": "Arte y Diseño",
    "descripcion": "Pintura, ilustración, fotografía y diseño.",
    "activa": true,
    "createdAt": { "$date": "2026-10-01T12:13:00Z" },
    "updatedAt": { "$date": "2026-11-10T16:00:00Z" }
  }
]
```

### 5.3 `eventos` (5 documentos)

```json
[
  {
    "_id": { "$oid": "665c00000000000000000001" },
    "titulo": "Taller de pastas caseras",
    "descripcion": "Aprendé a hacer ñoquis, tallarines y ravioles desde cero. Incluye materiales.",
    "categoria": { "$oid": "665b00000000000000000002" },
    "creadoPor": { "$oid": "665a00000000000000000001" },
    "fechaInicio": { "$date": "2027-03-14T21:00:00Z" },
    "fechaFin": { "$date": "2027-03-15T00:00:00Z" },
    "modalidad": "presencial",
    "ubicacion": {
      "lugar": "Espacio Gourmet",
      "direccion": "Av. Corrientes 1234",
      "ciudad": "Buenos Aires"
    },
    "cupoMaximo": 12,
    "precio": 15000,
    "etiquetas": ["pastas", "principiantes", "materiales incluidos"],
    "estado": "publicado",
    "createdAt": { "$date": "2026-11-01T13:00:00Z" },
    "updatedAt": { "$date": "2026-11-01T13:00:00Z" }
  },
  {
    "_id": { "$oid": "665c00000000000000000002" },
    "titulo": "Introducción a Node.js",
    "descripcion": "Charla online para dar los primeros pasos en backend con JavaScript.",
    "categoria": { "$oid": "665b00000000000000000003" },
    "creadoPor": { "$oid": "665a00000000000000000001" },
    "fechaInicio": { "$date": "2027-02-10T22:00:00Z" },
    "fechaFin": { "$date": "2027-02-10T23:30:00Z" },
    "modalidad": "virtual",
    "enlaceVirtual": "https://meet.example.com/intro-node",
    "cupoMaximo": 50,
    "precio": 0,
    "etiquetas": ["programación", "backend", "gratis"],
    "estado": "publicado",
    "createdAt": { "$date": "2026-11-05T15:00:00Z" },
    "updatedAt": { "$date": "2026-11-05T15:00:00Z" }
  },
  {
    "_id": { "$oid": "665c00000000000000000003" },
    "titulo": "Noche de jazz en vivo",
    "descripcion": "Trío de jazz con repertorio de standards. Entrada general.",
    "categoria": { "$oid": "665b00000000000000000001" },
    "creadoPor": { "$oid": "665a00000000000000000001" },
    "fechaInicio": { "$date": "2027-01-23T23:00:00Z" },
    "fechaFin": { "$date": "2027-01-24T01:30:00Z" },
    "modalidad": "presencial",
    "ubicacion": {
      "lugar": "Centro Cultural del Sur",
      "direccion": "Av. Caseros 1750",
      "ciudad": "Buenos Aires"
    },
    "cupoMaximo": 80,
    "precio": 8000,
    "etiquetas": ["jazz", "en vivo"],
    "estado": "publicado",
    "createdAt": { "$date": "2026-11-12T17:20:00Z" },
    "updatedAt": { "$date": "2026-11-20T11:00:00Z" }
  },
  {
    "_id": { "$oid": "665c00000000000000000004" },
    "titulo": "Acuarela para principiantes",
    "descripcion": "Técnicas básicas de acuarela en cuatro encuentros. No hace falta experiencia.",
    "categoria": { "$oid": "665b00000000000000000004" },
    "creadoPor": { "$oid": "665a00000000000000000001" },
    "fechaInicio": { "$date": "2027-04-05T21:00:00Z" },
    "fechaFin": { "$date": "2027-04-05T23:00:00Z" },
    "modalidad": "presencial",
    "ubicacion": {
      "lugar": "Taller Pincel",
      "direccion": "Bv. San Juan 560",
      "ciudad": "Córdoba"
    },
    "cupoMaximo": 10,
    "precio": 12000,
    "etiquetas": ["acuarela", "principiantes"],
    "estado": "borrador",
    "createdAt": { "$date": "2026-12-02T10:00:00Z" },
    "updatedAt": { "$date": "2026-12-02T10:00:00Z" }
  },
  {
    "_id": { "$oid": "665c00000000000000000005" },
    "titulo": "Panadería de masa madre",
    "descripcion": "Cómo alimentar tu masa madre y hornear un pan de campo.",
    "categoria": { "$oid": "665b00000000000000000002" },
    "creadoPor": { "$oid": "665a00000000000000000001" },
    "fechaInicio": { "$date": "2026-11-28T13:00:00Z" },
    "fechaFin": { "$date": "2026-11-28T17:00:00Z" },
    "modalidad": "presencial",
    "ubicacion": {
      "lugar": "Espacio Gourmet",
      "direccion": "Av. Corrientes 1234",
      "ciudad": "Buenos Aires"
    },
    "cupoMaximo": 8,
    "precio": 18000,
    "etiquetas": ["panadería", "masa madre"],
    "estado": "finalizado",
    "createdAt": { "$date": "2026-10-10T12:00:00Z" },
    "updatedAt": { "$date": "2026-11-29T09:00:00Z" }
  }
]
```

### 5.4 `inscripciones` (5 documentos)

```json
[
  {
    "_id": { "$oid": "665d00000000000000000001" },
    "usuario": { "$oid": "665a00000000000000000002" },
    "evento": { "$oid": "665c00000000000000000001" },
    "estado": "confirmada",
    "createdAt": { "$date": "2026-11-03T19:00:00Z" },
    "updatedAt": { "$date": "2026-11-03T19:00:00Z" }
  },
  {
    "_id": { "$oid": "665d00000000000000000002" },
    "usuario": { "$oid": "665a00000000000000000003" },
    "evento": { "$oid": "665c00000000000000000001" },
    "estado": "confirmada",
    "createdAt": { "$date": "2026-11-04T08:30:00Z" },
    "updatedAt": { "$date": "2026-11-04T08:30:00Z" }
  },
  {
    "_id": { "$oid": "665d00000000000000000003" },
    "usuario": { "$oid": "665a00000000000000000002" },
    "evento": { "$oid": "665c00000000000000000002" },
    "estado": "confirmada",
    "createdAt": { "$date": "2026-11-06T21:10:00Z" },
    "updatedAt": { "$date": "2026-11-06T21:10:00Z" }
  },
  {
    "_id": { "$oid": "665d00000000000000000004" },
    "usuario": { "$oid": "665a00000000000000000004" },
    "evento": { "$oid": "665c00000000000000000003" },
    "estado": "cancelada",
    "createdAt": { "$date": "2026-11-15T22:00:00Z" },
    "updatedAt": { "$date": "2026-11-30T12:00:00Z" }
  },
  {
    "_id": { "$oid": "665d00000000000000000005" },
    "usuario": { "$oid": "665a00000000000000000003" },
    "evento": { "$oid": "665c00000000000000000005" },
    "estado": "asistio",
    "createdAt": { "$date": "2026-10-20T10:00:00Z" },
    "updatedAt": { "$date": "2026-11-28T17:30:00Z" }
  }
]
```

### 5.5 Verificación de consistencia referencial

| Documento | Campo | Apunta a | ¿Existe? |
|---|---|---|---|
| Evento `…c01` "Taller de pastas" | `categoria` | `…b02` Cocina | ✅ |
| Evento `…c02` "Intro a Node.js" | `categoria` | `…b03` Tecnología | ✅ |
| Evento `…c03` "Noche de jazz" | `categoria` | `…b01` Música | ✅ |
| Evento `…c04` "Acuarela" | `categoria` | `…b04` Arte y Diseño | ✅ |
| Evento `…c05` "Masa madre" | `categoria` | `…b02` Cocina | ✅ |
| Todos los eventos | `creadoPor` | `…a01` Lucía Fernández (`admin`) | ✅ |
| Inscripción `…d01` | `usuario` / `evento` | `…a02` Tomás → `…c01` Pastas | ✅ |
| Inscripción `…d02` | `usuario` / `evento` | `…a03` Sofía → `…c01` Pastas | ✅ |
| Inscripción `…d03` | `usuario` / `evento` | `…a02` Tomás → `…c02` Node.js | ✅ |
| Inscripción `…d04` | `usuario` / `evento` | `…a04` Diego → `…c03` Jazz | ✅ |
| Inscripción `…d05` | `usuario` / `evento` | `…a03` Sofía → `…c05` Masa madre | ✅ |

Además, los datos de ejemplo muestran los casos del modelo:

- La categoría **Cocina** tiene dos eventos, que es la relación **1:N**.
- El evento **"Taller de pastas"** tiene dos inscriptos y **Tomás** está inscripto a dos eventos: es la relación **N:M** a través de `inscripciones`.
- Hay un evento **virtual** sin `ubicacion` y con `enlaceVirtual`; los presenciales tienen la `ubicacion` embebida.
- Ningún par usuario + evento se repite, lo que respeta el índice único compuesto.
