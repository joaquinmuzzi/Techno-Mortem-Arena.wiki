# Techno Mortem Arena — Wiki

Documentación del Proyecto Final de **Programación sobre Redes / Desarrollo de Sistemas**
Escuela Técnica N° 35 D.E. 18 "Ing. Eduardo Latzina" — Automotores / Computación — Ciclo lectivo 2026.

**Techno Mortem Arena** es un videojuego 2D de duelos de esgrima 1 contra 1, con multijugador en red
local, desarrollado en Java con libGDX.

## Páginas

- **[Propuesta del Proyecto](Propuesta-del-Proyecto)** — documento formal y vivo de la propuesta:
  introducción, objetivo, alcance, descripción de las mecánicas, aportes y tecnologías.

## Integrantes

| Integrante | GitHub |
|---|---|
| Felipe Igarzábal | [@felipeig2](https://github.com/felipeig2) |
| Mateo Juarez | [@juarezmateo](https://github.com/juarezmateo) |
| Joaquín Muzzi | [@joaquinmuzzi](https://github.com/joaquinmuzzi) |
| Santino Portaluppi | [@santinop145](https://github.com/santinop145) |
| Kevin Yavi | [@kevinyavi](https://github.com/kevinyavi) |

## Enlaces

- Código fuente: <https://github.com/joaquinmuzzi/psr-duelo-libgdx>
- Instrucciones de compilación y ejecución:
  [README.md](https://github.com/joaquinmuzzi/psr-duelo-libgdx/blob/main/README.md)
- Registro de cambios:
  [CHANGELOG.md](https://github.com/joaquinmuzzi/psr-duelo-libgdx/blob/main/CHANGELOG.md)

# Propuesta del Proyecto: Techno Mortem Arena

> **Documento vivo.** Esta página es la versión oficial y vigente de la propuesta del videojuego.
> Toda modificación o agregado a la idea original —previa consulta y aprobación del profesor— se
> refleja acá. El historial completo de cambios está disponible en la pestaña *Page History*.

**Escuela Técnica N° 35 D.E. 18 "Ing. Eduardo Latzina"** — Automotores / Computación
**Materia:** Programación sobre Redes / Desarrollo de Sistemas
**Trabajo:** Proyecto Final
**Ciclo lectivo:** 2026

**Integrantes:** Felipe Igarzábal, Mateo Juarez, Joaquín Muzzi, Santino Portaluppi, Kevin Yavi

---

## Tabla de contenidos

1. [Introducción](#1-introducción)
2. [Objetivo](#2-objetivo)
3. [Alcance](#3-alcance)
4. [Descripción de la propuesta](#4-descripción-de-la-propuesta)
5. [Aportes](#5-aportes)
6. [Arte conceptual](#6-arte-conceptual)
7. [Tecnologías y herramientas](#7-tecnologías-y-herramientas)

---

## 1. Introducción

Este proyecto consiste en el desarrollo de un videojuego en 2D inspirado en las mecánicas de combate
de *Nidhogg*, adaptado y simplificado para enfocarse principalmente en el duelo a muerte directo entre
dos jugadores. El desarrollo base se realizará utilizando **Java**, la librería **libGDX** y el
entorno de desarrollo **Eclipse IDE**. Posteriormente, se implementará conectividad mediante redes
para permitir partidas multijugador entre múltiples dispositivos.

## 2. Objetivo

El objetivo principal del trabajo final es diseñar, programar e implementar un videojuego multijugador
2D en red que replique y optimice las mecánicas de esgrima y combate rápido. Se busca lograr un flujo
de juego dinámico, intuitivo y balanceado, garantizando una comunicación fluida cliente-servidor a
través de la red local para dos jugadores.

## 3. Alcance

El programa abarca los siguientes aspectos y funcionalidades:

- **Mecánicas de combate 2D:** manejo de espada en tres posiciones (cadera, pecho, cabeza), sistema de
  estocadas, bloqueos, desarmes, lanzamiento de espada y combate cuerpo a cuerpo (puños y patadas
  aéreas).
- **Sistema de movilidad:** desplazamiento lateral rápido, saltos y rodados para esquivar ataques.
- **Condiciones de victoria y estructura de partida:** enfrentamientos al mejor de 5 rondas. Tiempo
  límite de 1 minuto por ronda. Mecánica de "muerte súbita / duelo forzado" en el centro de la arena
  al agotarse el tiempo.
- **Entornos de juego (arenas):** múltiples mapas de espacio cerrado y delimitado (planos, con
  plataformas y con mecánicas variadas). Elección de mapa fijo o aleatorio por ronda por parte del
  anfitrión.
- **Conexión en red (multijugador):** creación de partidas (host) con nombre y contraseña opcional,
  búsqueda y unirse a partidas locales (cliente) mediante validación de contraseña.
- **Menú y personalización:** menú principal con ajustes de audio/controles y personalización visual
  básica del personaje (cambio de color de plantilla y accesorios).

## 4. Descripción de la propuesta

Para abordar el desarrollo del tema propuesto se seguirán las siguientes pautas técnicas y
metodológicas.

### 4.1. Mecánicas de juego y combate

- **Posicionamiento de espada:** el jugador puede ubicar la espada a tres alturas (cadera, pecho y
  cabeza). Las estocadas directas a la misma altura son bloqueadas; a alturas distintas, causan un
  impacto letal.
- **Desarme:** posicionar la espada en un nivel inferior e interceptar la hoja del oponente permite
  desarmarlo al desplazar la espada hacia arriba.
- **Lanzamiento y cuerpo a cuerpo:** el jugador puede arrojar su espada como ataque a distancia
  esquivable. Sin espada, entra en modo cuerpo a cuerpo (golpes y patadas para derribar/posicionarse
  sin infligir daño letal).
- **Movilidad:** desplazamiento ágil de lado a lado, saltos y rodado (reduce la caja de colisión y
  aumenta la velocidad sin otorgar invulnerabilidad total).

### 4.2. Arenas y modos de juego

A diferencia de la estructura de avance lineal de *Nidhogg*, los escenarios serán arenas cerradas al
estilo de juegos de pelea tradicionales. Se implementará una selección de mapas configurables desde el
menú de host (mapa fijo o mapa aleatorio que cambia cada ronda).

### 4.3. Arquitectura de red y menús

- **Host:** permite nombrar la sala, definir contraseña y seleccionar la modalidad de mapas.
- **Cliente:** escanea partidas en la red local, solicita la contraseña en caso de ser requerida
  mediante una ventana pop-up y establece la conexión directa.
- **Personalización:** sistema visual simple para adaptar el color y accesorios del personaje.

## 5. Aportes

- **Rediseño y simplificación del flujo de combate:** se enfoca el juego de esgrima táctica en arenas
  cerradas orientadas al combate puro y partidas rápidas (3 a 5 minutos) en lugar de la mecánica de
  avance territorial.
- **Mecánica innovadora de muerte súbita:** sistema de desempate automático que fuerza el combate
  cuerpo a cuerpo al centro de la arena tras finalizar el tiempo reglamentario.
- **Implementación educativa de networking en Java/libGDX:** creación de una arquitectura multijugador
  sólida para sincronización de física y estados en red local dentro del marco académico.

## 6. Arte conceptual

Al momento de esta pre-entrega **no se produjo arte conceptual definitivo**. El apartado visual está
planificado para etapas posteriores del desarrollo, e incluirá:

- Diseño de los sprites del personaje y sus estados de animación (guardia en tres alturas, estocada,
  bloqueo, desarme, lanzamiento, salto y rodado).
- Diseño de las arenas: fondo, plataformas y elementos con mecánicas propias.
- Paleta de colores y accesorios intercambiables para la personalización del personaje.

Esta sección se actualizará en esta misma página a medida que se produzca material gráfico.

## 7. Tecnologías y herramientas

| Área | Herramienta |
|---|---|
| Lenguaje | Java |
| Framework de videojuegos | libGDX 1.14.2 |
| Generador del proyecto | gdx-liftoff 1.14.2.1 (plantilla *Classic*) |
| Build system | Gradle 9.6.1 (mediante Gradle Wrapper) |
| IDE | Eclipse IDE |
| Plataforma objetivo | Escritorio (backend LWJGL3) |
| Red | Sockets de Java sobre red local (LAN), arquitectura cliente–servidor |
| Control de versiones | Git + GitHub |

### Estructura del repositorio

- `core/` — lógica del juego compartida por todas las plataformas.
- `lwjgl3/` — plataforma de escritorio (LWJGL3), con la clase lanzadora `Lwjgl3Launcher`.
- `assets/` — recursos del juego (imágenes, sonidos, fuentes).

---

Repositorio del proyecto: <https://github.com/joaquinmuzzi/psr-duelo-libgdx>
