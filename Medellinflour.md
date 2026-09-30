<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌄 Sistema de reservas de tours — The Medellin Flavor</h1>
<p>Sistema web para centralizar la gestión de tours, salidas programadas, guías, vehículos, reservas y reseñas de la agencia de tours privados <strong>The Medellin Flavor</strong>.</p>
<blockquote>
<p>Proyecto académico desarrollado en conjunto con una agencia real de Medellín, Antioquia.</p>
</blockquote>
<hr>
<h2>📑 Tabla de contenidos</h2>
<ol>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-informaci%C3%B3n-del-proyecto">Información del proyecto</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-descripci%C3%B3n-del-problema">Descripción del problema</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-objetivos">Objetivos</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-alcance">Alcance</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#%EF%B8%8F-tecnolog%C3%ADas">Tecnologías</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-roles-y-permisos">Roles y permisos</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-m%C3%B3dulos-del-sistema">Módulos del sistema</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#%EF%B8%8F-modelo-de-datos">Modelo de datos</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-reglas-de-negocio">Reglas de negocio</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-ciclo-de-vida-de-una-reserva">Ciclo de vida de una reserva</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-estructura-del-repositorio">Estructura del repositorio</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-instalaci%C3%B3n-y-ejecuci%C3%B3n">Instalación y ejecución</a></li>
<li><a href="https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-equipo">Equipo</a></li>
</ol>
<hr>
<h2>📌 Información del proyecto</h2>
<p><strong>The Medellin Flavor</strong> es una agencia real de tours privados ubicada en Medellín, Antioquia. Ofrece experiencias guiadas por:</p>

Destino | Tipo de experiencia
-- | --
Medellín | Recorridos urbanos y culturales
Guatapé | Excursión de día completo
Fincas de café | Tour agroturístico
Fincas de cacao | Tour agroturístico


<p><strong>Institución:</strong> <em>Nombre de la universidad</em>
<strong>Curso:</strong> <em>Nombre del curso</em>
<strong>Docente:</strong> <em>Nombre del docente</em></p>
<hr>
&lt;p align="center"&gt;Proyecto académico — The Medellin Flavor · Medellín, Colombia 🇨🇴&lt;/p&gt;</body></html><!--EndFragment-->
</body>
</html># 🌄 Sistema de reservas de tours — The Medellin Flavor

Sistema web para centralizar la gestión de tours, salidas programadas, guías, vehículos, reservas y reseñas de la agencia de tours privados **The Medellin Flavor**.

> Proyecto académico desarrollado en conjunto con una agencia real de Medellín, Antioquia.

---

## 📑 Tabla de contenidos

1. [[Información del proyecto](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-informaci%C3%B3n-del-proyecto)](#-información-del-proyecto)
2. [[Descripción del problema](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-descripci%C3%B3n-del-problema)](#-descripción-del-problema)
3. [[Objetivos](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-objetivos)](#-objetivos)
4. [[Alcance](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-alcance)](#-alcance)
5. [[Tecnologías](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#%EF%B8%8F-tecnolog%C3%ADas)](#️-tecnologías)
6. [[Roles y permisos](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-roles-y-permisos)](#-roles-y-permisos)
7. [[Módulos del sistema](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-m%C3%B3dulos-del-sistema)](#-módulos-del-sistema)
8. [[Modelo de datos](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#%EF%B8%8F-modelo-de-datos)](#️-modelo-de-datos)
9. [[Reglas de negocio](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-reglas-de-negocio)](#-reglas-de-negocio)
10. [[Ciclo de vida de una reserva](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-ciclo-de-vida-de-una-reserva)](#-ciclo-de-vida-de-una-reserva)
11. [[Estructura del repositorio](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-estructura-del-repositorio)](#-estructura-del-repositorio)
12. [[Instalación y ejecución](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-instalaci%C3%B3n-y-ejecuci%C3%B3n)](#-instalación-y-ejecución)
13. [[Equipo](https://claude.ai/chat/d94a4502-8f5a-4dff-bb90-bd62e5ad07d6#-equipo)](#-equipo)

---

## 📌 Información del proyecto

**The Medellin Flavor** es una agencia real de tours privados ubicada en Medellín, Antioquia. Ofrece experiencias guiadas por:

| Destino | Tipo de experiencia |
|---------|---------------------|
| Medellín | Recorridos urbanos y culturales |
| Guatapé | Excursión de día completo |
| Fincas de café | Tour agroturístico |
| Fincas de cacao | Tour agroturístico |

La agencia cuenta con:

- **Guías bilingües** (español / inglés).
- **Vehículos propios**: camionetas para grupos pequeños y buses para grupos grandes, según la cantidad de personas.

---

## ❗ Descripción del problema

Actualmente, The Medellin Flavor gestiona sus tours, reservas, guías y vehículos de forma **manual** (mensajes, hojas de cálculo y WhatsApp). Esto genera los siguientes problemas:

| # | Problema | Consecuencia |
|---|----------|--------------|
| 1 | Difícil control del cupo disponible de cada salida programada. | Riesgo de sobreventa o de salidas con cupos sin aprovechar. |
| 2 | No hay registro centralizado del guía y vehículo asignado a cada tour. | Choques de horario, dobles asignaciones y poca visibilidad operativa. |
| 3 | No existe trazabilidad del historial de estados de una reserva. | No se sabe cuándo ni quién confirmó, canceló o completó una reserva. |
| 4 | Las reseñas no están vinculadas a una reserva real. | No se puede verificar que la reseña provenga de un cliente que sí tomó el tour. |

Por lo tanto, se requiere un **sistema web** que centralice la gestión de tours, guías, vehículos, reservas y reseñas de la agencia.

---

## 🎯 Objetivos

### Objetivo general

Desarrollar un sistema web de reservas de tours para la agencia The Medellin Flavor, que permita gestionar el catálogo de tours, las salidas programadas, los guías, los vehículos y las reservas de los clientes.

### Objetivos específicos

1. **Base de datos:** diseñar y construir una base de datos relacional en MySQL que modele correctamente el negocio de la agencia (tours, destinos, idiomas, guías, vehículos, salidas programadas, reservas y reseñas).
2. **Backend:** desarrollar el backend del sistema en .NET Core, exponiendo la lógica de negocio necesaria para gestionar tours, reservas y usuarios.
3. **Experiencia del cliente:** permitir a los clientes consultar el catálogo de tours disponibles, realizar reservas y dejar reseñas de su experiencia.
4. **Administración:** permitir a los administradores gestionar el catálogo de tours, asignar guías y vehículos a cada salida y responder las reseñas de los clientes.
5. **Trazabilidad:** registrar el historial de cambios de estado de cada reserva para tener control completo del proceso.

---

## 📦 Alcance

### Incluido

- ✅ Gestión de usuarios con roles (Cliente, Guía y Administrador).
- ✅ Catálogo de tours, categorías y destinos (un tour puede incluir varias paradas).
- ✅ Gestión de guías y de los idiomas que hablan.
- ✅ Gestión de vehículos (camioneta o bus, según la capacidad requerida).
- ✅ Programación de salidas de tours con control de cupos disponibles.
- ✅ Reservas de clientes sobre una salida específica, con historial de cambios de estado.
- ✅ Reseñas de clientes asociadas a una reserva real, con respuesta del administrador.
- ✅ Precios de los tours en dólares (**USD**) y pesos colombianos (**COP**).

### Fuera de alcance

- ❌ Módulo de pagos en línea.
- ❌ Facturación electrónica.

---

## 🛠️ Tecnologías

| Capa | Tecnología |
|------|------------|
| Base de datos | MySQL |
| Backend | .NET Core |
| Prototipo / Frontend | HTML, CSS y .NET |
| Control de versiones | Git + GitHub |

---

## 👥 Roles y permisos

| Rol | Descripción | Puede hacer |
|-----|-------------|-------------|
| **Visitante** | Usuario no registrado. | Ver el catálogo de tours y destinos. Para reservar debe registrarse. |
| **Cliente** | Turista registrado. | Consultar tours, reservar una salida, ver y cancelar sus reservas, dejar reseñas de tours completados. |
| **Guía** | Guía de la agencia. | Consultar las salidas que tiene asignadas y la lista de reservas de cada una. |
| **Administrador** | Personal de la agencia. | Gestionar tours, destinos, categorías, guías y vehículos; programar salidas; asignar guía y vehículo; cambiar estados de reservas; responder reseñas. |

---

## 🧩 Módulos del sistema

### 1. Usuarios y autenticación
Registro, inicio de sesión y asignación de roles.

### 2. Catálogo de tours
- Tours con nombre, descripción, duración, categoría y precio (USD / COP).
- Categorías de tours (por ejemplo: urbano, naturaleza, agroturismo).
- Destinos o paradas, con orden dentro del recorrido.

### 3. Guías
- Datos del guía.
- Idiomas que habla (español, inglés, etc.).

### 4. Vehículos
- Tipo de vehículo (camioneta o bus).
- Placa y capacidad de pasajeros.

### 5. Salidas programadas
- Tour, fecha y hora de salida.
- Guía y vehículo asignados.
- Cupo total y cupo disponible.

### 6. Reservas
- Reserva de un cliente sobre una salida específica.
- Número de personas.
- Estado actual e historial de cambios de estado.

### 7. Reseñas
- Calificación y comentario del cliente.
- Vinculada a una reserva completada.
- Respuesta del administrador.

---

## 🗄️ Modelo de datos

Entidades principales de la base de datos:

| Entidad | Descripción |
|---------|-------------|
| `Usuario` | Personas que usan el sistema (clientes, guías y administradores). |
| `Rol` | Rol que tiene cada usuario en el sistema. |
| `Categoria` | Clasificación de los tours. |
| `Tour` | Tour que ofrece la agencia, con su precio en USD y COP. |
| `Destino` | Lugar o parada que puede formar parte de un tour. |
| `TourDestino` | Relación entre tours y destinos, con el orden de cada parada. |
| `Idioma` | Idiomas disponibles para los tours. |
| `Guia` | Información de los guías de la agencia. |
| `GuiaIdioma` | Relación entre guías e idiomas que hablan. |
| `Vehiculo` | Vehículos de la agencia, con tipo y capacidad. |
| `SalidaProgramada` | Fecha concreta en que se realiza un tour, con guía y vehículo asignados. |
| `Reserva` | Reserva de un cliente sobre una salida programada. |
| `HistorialEstadoReserva` | Registro de cada cambio de estado de una reserva. |
| `Resena` | Calificación y comentario del cliente sobre una reserva, con respuesta del administrador. |

### Relaciones clave

```
Categoria 1 ── N Tour
Tour N ── N Destino           (a través de TourDestino)
Guia N ── N Idioma            (a través de GuiaIdioma)
Tour 1 ── N SalidaProgramada
Guia 1 ── N SalidaProgramada
Vehiculo 1 ── N SalidaProgramada
SalidaProgramada 1 ── N Reserva
Usuario (Cliente) 1 ── N Reserva
Reserva 1 ── N HistorialEstadoReserva
Reserva 1 ── 0..1 Resena
```

> 📎 El diagrama entidad-relación completo se encuentra en la carpeta `docs/`.

---

## 📏 Reglas de negocio

1. El cupo de una salida no puede superar la capacidad del vehículo asignado.
2. Solo se puede reservar una salida que tenga cupo disponible suficiente para el número de personas.
3. Al confirmar una reserva se descuenta el cupo disponible; al cancelarla, el cupo se libera.
4. Un guía no puede estar asignado a dos salidas en el mismo horario.
5. Un vehículo no puede estar asignado a dos salidas en el mismo horario.
6. Cada cambio de estado de una reserva queda registrado con su fecha.
7. Un cliente solo puede dejar una reseña sobre una reserva **completada**, y solo una por reserva.
8. Cada tour maneja su precio en USD y en COP.

---

## 🔄 Ciclo de vida de una reserva

```
            ┌──────────────┐
            │  PENDIENTE   │
            └──────┬───────┘
          confirmar│      │cancelar
                   ▼      ▼
         ┌──────────────┐  ┌──────────────┐
         │  CONFIRMADA  │─▶│  CANCELADA   │
         └──────┬───────┘  └──────────────┘
    tour realizado│
                  ▼
         ┌──────────────┐
         │  COMPLETADA  │ ──▶ habilita la reseña
         └──────────────┘
```

| Estado | Significado |
|--------|-------------|
| **Pendiente** | El cliente creó la reserva y está a la espera de confirmación. |
| **Confirmada** | La agencia aprobó la reserva y el cupo queda apartado. |
| **Cancelada** | La reserva fue anulada por el cliente o por la agencia. |
| **Completada** | El tour se realizó; el cliente ya puede dejar su reseña. |

---

## 📁 Estructura del repositorio

```
📦 medellin-flavor-reservas
 ┣ 📂 database        # Scripts SQL (creación de tablas, datos de prueba)
 ┣ 📂 docs            # Diagramas (ER, casos de uso) y documentación
 ┣ 📂 prototype       # Prototipo en HTML y CSS
 ┣ 📂 src             # Código fuente del backend en .NET Core
 ┗ 📜 README.md
```

> Ajustar según la estructura real del proyecto.

---

## 🚀 Instalación y ejecución

### Requisitos previos

- [[.NET SDK](https://dotnet.microsoft.com/download)](https://dotnet.microsoft.com/download)
- [[MySQL Server](https://dev.mysql.com/downloads/)](https://dev.mysql.com/downloads/)
- Git

### Pasos

1. **Clonar el repositorio**
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd medellin-flavor-reservas
   ```

2. **Crear la base de datos**
   ```bash
   mysql -u root -p < database/script.sql
   ```

3. **Configurar la conexión** en `appsettings.json`:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=localhost;Database=medellin_flavor;User=root;Password=TU_CONTRASEÑA;"
   }
   ```

4. **Ejecutar el backend**
   ```bash
   cd src
   dotnet restore
   dotnet run
   ```

---

## 👨‍💻 Equipo

| Integrante | Rol en el proyecto |
|------------|--------------------|
| Nombre 1 | — |
| Nombre 2 | — |
| Nombre 3 | — |

**Institución:** _Nombre de la universidad_
**Curso:** _Nombre del curso_
**Docente:** _Nombre del docente_

---

<p align="center">Proyecto académico — The Medellin Flavor · Medellín, Colombia 🇨🇴</p>