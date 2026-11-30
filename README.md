
<div align="center">

# ✦ M E K O ✦

### INTERACTIVE ROBOTICS · TACTILE SENSING · HUMAN-ROBOT INTERACTION

<h3>UN TOQUE. UNA REACCIÓN. UNA CONEXIÓN.</h3>

**Redefiniendo la interacción entre humanos y tecnología.**

Un prototipo de robótica interactiva diseñado para explorar nuevas formas de comunicación mediante el contacto físico, la expresión visual y la retroalimentación auditiva.

<br>

![Robotics](https://img.shields.io/badge/ROBOTICS-INTERACTIVE-8B5CF6?style=for-the-badge)
![Technology](https://img.shields.io/badge/TECHNOLOGY-TACTILE%20SENSING-06B6D4?style=for-the-badge)
![HRI](https://img.shields.io/badge/FOCUS-HUMAN--ROBOT%20INTERACTION-EC4899?style=for-the-badge)
![Expo](https://img.shields.io/badge/EXPO-IBERO%202026-22C55E?style=for-the-badge)

<br>

[ ACERCA DEL PROYECTO ](#-01--introducción) ·
[ OBJETIVOS ](#-02--objetivos-del-proyecto) ·
[ FUNCIONAMIENTO ](#-04--arquitectura-de-interacción) ·
[ DISEÑO ](#-06--diseño-y-fabricación) ·
[ DOCUMENTACIÓN ](#-10--documentación-del-proyecto)

<br>

---

### ENGINEERING · CREATIVITY · INTERACTION

</div>

# 01 / INTRODUCCIÓN

## ¿Qué es MEKO?

**MEKO** es un proyecto de robótica interactiva que busca explorar nuevas posibilidades de interacción entre las personas y los dispositivos tecnológicos a través del contacto físico.

El proyecto consiste en el desarrollo de un prototipo robótico capaz de detectar estímulos táctiles y generar respuestas mediante diferentes recursos de expresión, como animaciones en una pantalla OLED, señales luminosas y estímulos sonoros.

La propuesta parte de una idea fundamental: la tecnología no tiene que limitarse a recibir instrucciones y ejecutar acciones; también puede ofrecer experiencias de interacción más intuitivas, dinámicas y expresivas.

A partir de esta idea, MEKO integra elementos de diseño mecánico, fabricación digital, electrónica y programación para desarrollar una experiencia en la que el contacto humano se convierte en el punto de partida de una respuesta del sistema.

Más allá de su funcionamiento electrónico, MEKO representa una exploración de la interacción humano-robot (*Human-Robot Interaction*, HRI), un campo que estudia las formas en que las personas y los sistemas robóticos pueden comunicarse, colaborar e interactuar.

> **OUR CONCEPT**
>
> Transformar un estímulo físico en una experiencia interactiva, combinando ingeniería, tecnología y expresión.

---

# 02 / OBJETIVOS DEL PROYECTO

## Objetivo general

Diseñar y desarrollar un prototipo de robot interactivo que permita explorar nuevas formas de interacción humano-robot mediante la detección del contacto físico y la generación de respuestas visuales y auditivas.

## Objetivos específicos

- Implementar un sistema de detección táctil que permita identificar el contacto de una persona con el prototipo.
- Integrar una pantalla OLED para representar expresiones visuales mediante elementos gráficos.
- Incorporar señales luminosas mediante LEDs para complementar las respuestas del robot.
- Utilizar un zumbador como medio de retroalimentación sonora.
- Diseñar una estructura física que permita integrar y proteger los componentes electrónicos.
- Aplicar procesos de fabricación digital para materializar el diseño del prototipo.
- Explorar la relación entre la interacción física, la comunicación tecnológica y la experiencia del usuario.

## Propósito

MEKO busca demostrar cómo la integración de diferentes disciplinas de la ingeniería puede dar lugar a un sistema interactivo que vaya más allá de una respuesta funcional convencional.

Su propósito es desarrollar una experiencia tecnológica en la que las personas puedan establecer una interacción sencilla y directa con un dispositivo robótico.

---

# 03 / PROBLEMÁTICA Y JUSTIFICACIÓN

## ¿Por qué desarrollar MEKO?

Gran parte de la interacción cotidiana con los dispositivos tecnológicos ocurre mediante botones, pantallas táctiles, comandos o instrucciones previamente establecidas.

Aunque estos mecanismos son funcionales, también existe la posibilidad de explorar interfaces que permitan una interacción más intuitiva mediante estímulos físicos y respuestas expresivas.

En este contexto, MEKO surge como una propuesta experimental que busca integrar el contacto humano con diferentes mecanismos de respuesta tecnológica.

El proyecto explora cómo elementos relativamente sencillos, como sensores táctiles, pantallas, luces y sonidos, pueden combinarse para crear una experiencia de interacción más dinámica.

## Justificación

El desarrollo de MEKO permite aplicar conocimientos de distintas áreas de la ingeniería, especialmente:

- **Electrónica:** integración de sensores y dispositivos de salida.
- **Programación:** procesamiento de entradas y generación de respuestas.
- **Diseño mecánico:** desarrollo de una estructura física funcional.
- **Fabricación digital:** materialización de piezas mediante tecnologías de manufactura.
- **Interacción humano-robot:** diseño de una experiencia centrada en la relación entre el usuario y el sistema.

De esta manera, el proyecto funciona como una oportunidad para experimentar con la integración de hardware, software y diseño en un mismo prototipo.

## Usuarios objetivo

La experiencia de MEKO está orientada principalmente a:

- Público interesado en la tecnología y la innovación.
- Niños y jóvenes interesados en la robótica.
- Personas interesadas en experiencias tecnológicas interactivas.
- Entornos educativos y demostrativos.
- Entusiastas del diseño y desarrollo de prototipos robóticos.

---

# 04 / ARQUITECTURA DE INTERACCIÓN

## ¿Cómo funciona MEKO?

El principio de funcionamiento de MEKO se basa en la relación entre una entrada física, el procesamiento de dicha entrada y la generación de una respuesta perceptible para el usuario.

El sistema contempla tres etapas fundamentales:

### 01 — SENSING / DETECCIÓN

El proceso comienza cuando una persona establece contacto físico con alguna de las superficies habilitadas para la interacción.

Los sensores táctiles permiten identificar este estímulo y transmitir la información correspondiente al sistema electrónico.

### 02 — PROCESSING / PROCESAMIENTO

Una vez detectada la interacción, el sistema procesa la información recibida para determinar la respuesta correspondiente.

Esta etapa representa la conexión entre los estímulos físicos y el comportamiento programado del robot.

### 03 — FEEDBACK / RESPUESTA

Finalmente, MEKO comunica su respuesta mediante diferentes elementos:

- Expresiones visuales en la pantalla OLED.
- Señales luminosas mediante LEDs.
- Respuestas auditivas mediante un zumbador.

La combinación de estos recursos permite representar diferentes estados de interacción.

## Diagrama general del sistema

```mermaid
flowchart TD
    A([USUARIO]) --> B[Contacto físico]
    B --> C[Detección táctil]
    C --> D[Procesamiento electrónico]
    D --> E[Generación de respuesta]

    E --> F[Pantalla OLED]
    E --> G[Indicadores LED]
    E --> H[Zumbador]

    F --> I([EXPERIENCIA INTERACTIVA])
    G --> I
    H --> I

    style A fill:#8B5CF6,color:#fff,stroke:#8B5CF6
    style D fill:#06B6D4,color:#001018,stroke:#06B6D4
    style I fill:#8B5CF6,color:#fff,stroke:#8B5CF6
```

*Representación conceptual del flujo de interacción del prototipo.*

---

# 05 / COMPONENTES Y TECNOLOGÍAS

## Integración tecnológica

MEKO contempla la integración de diferentes elementos electrónicos y físicos para construir un sistema capaz de detectar estímulos y generar respuestas.

| COMPONENTE | FUNCIÓN DENTRO DEL PROYECTO |
|:---|:---|
| Sensores táctiles | Detección del contacto físico. |
| Pantalla OLED | Representación de ojos y expresiones digitales. |
| LEDs | Retroalimentación visual. |
| Zumbador | Retroalimentación auditiva. |
| Estructura impresa en 3D | Soporte físico del prototipo. |
| Base fabricada mediante corte láser | Integración de la estructura inferior. |

### Sistemas principales

**INPUT — Sistema de entrada**

Encargado de recibir los estímulos físicos generados por la interacción del usuario.

**PROCESSING — Sistema de procesamiento**

Encargado de interpretar las entradas y gestionar las respuestas del prototipo.

**OUTPUT — Sistema de salida**

Encargado de comunicar las respuestas mediante estímulos visuales y auditivos.

> La arquitectura presentada describe la función de los elementos contemplados en el proyecto; no constituye un diagrama eléctrico de conexiones.

---

# 06 / DISEÑO Y FABRICACIÓN

## Diseño mecánico

El diseño físico de MEKO constituye una parte fundamental del proyecto, ya que representa la interfaz mediante la cual el usuario establece contacto con el sistema electrónico.

La estructura contempla una configuración compuesta por cuerpo, cabeza y base, considerando la distribución de los elementos necesarios para la interacción.

El diseño busca integrar funcionalidad y presentación visual, manteniendo una estructura que permita alojar los componentes electrónicos y facilitar la experiencia de uso.

## Procesos de fabricación digital

Para materializar el diseño del prototipo se consideran diferentes procesos de fabricación:

### Impresión 3D

Se utiliza para la fabricación del cuerpo y la cabeza del robot.

Este proceso permite desarrollar geometrías personalizadas y adaptar las dimensiones de las piezas a las necesidades del diseño.

### Corte láser

Se contempla para la fabricación de la caja de la base.

Permite obtener piezas mediante cortes precisos y desarrollar una estructura destinada a integrar los elementos del proyecto.

## Galería de diseño

### 01 — Vista isométrica

![Vista isométrica de MEKO](02_01_Vista_isometrica.png)

*Representación general del diseño tridimensional del prototipo.*

### 02 — Vista explosionada

![Vista explosionada de MEKO](02_05_Vista_explosionada.png)

*Distribución de los elementos que conforman la estructura del robot.*

---

# 07 / EXPERIENCIA DE USUARIO

## Una interacción basada en el contacto

Uno de los elementos centrales de MEKO es la experiencia que se busca generar durante la interacción con el usuario.

A diferencia de una interfaz convencional basada exclusivamente en comandos, el prototipo propone utilizar el contacto físico como punto de partida para generar respuestas perceptibles.

La experiencia se apoya en tres mecanismos complementarios:

### VISUAL FEEDBACK

La pantalla OLED permite representar expresiones mediante elementos gráficos, principalmente ojos digitales, que funcionan como parte de la identidad visual del robot.

### LIGHT FEEDBACK

Los LEDs complementan la comunicación visual del sistema mediante señales luminosas.

### AUDIO FEEDBACK

El zumbador incorpora una dimensión auditiva a la experiencia, permitiendo complementar las respuestas del prototipo.

## Diseño centrado en la interacción

La propuesta considera los siguientes principios:

- **Intuitividad:** permitir que el usuario comprenda la interacción mediante acciones físicas sencillas.
- **Expresividad:** utilizar diferentes medios de respuesta para comunicar estados.
- **Accesibilidad:** explorar una experiencia que no dependa exclusivamente de instrucciones escritas.
- **Interactividad:** generar una relación dinámica entre el usuario y el dispositivo.

---

# 08 / ALCANCE Y DESARROLLO DEL PROTOTIPO

## Desarrollo multidisciplinario

MEKO integra diferentes áreas de conocimiento que trabajan en conjunto para construir una solución tecnológica.

| ÁREA | APLICACIÓN |
|:---|:---|
| Diseño CAD | Modelado de la estructura física. |
| Manufactura digital | Impresión 3D y corte láser. |
| Electrónica | Integración de sensores y dispositivos de salida. |
| Programación | Gestión de entradas y respuestas. |
| Diseño de interacción | Desarrollo de la experiencia del usuario. |

## Alcance del proyecto

El alcance contempla el desarrollo de un prototipo funcional de interacción táctil y expresiva, así como el diseño de su estructura física y la documentación de sus características principales.

El proyecto también representa una base para futuras mejoras y ampliaciones relacionadas con la interacción humano-robot.

## Posibles líneas de evolución

Como oportunidades de desarrollo futuro se identifican:

- Ampliación de los patrones de interacción.
- Incorporación de nuevas expresiones visuales.
- Desarrollo de respuestas más variadas.
- Integración de sensores adicionales.
- Optimización de la estructura física.
- Exploración de nuevas formas de comunicación entre el robot y el usuario.

Estas posibilidades representan líneas de trabajo futuras y no características que se consideren implementadas actualmente.

---

# 09 / IDENTIDAD DEL PROYECTO

## MEKO — More than technology

MEKO representa una exploración de las posibilidades que surgen cuando la ingeniería se combina con el diseño y la experiencia humana.

Su identidad se construye alrededor de tres conceptos:

**TECHNOLOGY**

La integración de componentes electrónicos, sensores y sistemas de respuesta.

**INTERACTION**

La relación entre el usuario y el prototipo mediante el contacto físico.

**EXPRESSION**

La utilización de elementos visuales y auditivos como medios de comunicación.

La combinación de estos conceptos define la esencia del proyecto: desarrollar una experiencia tecnológica que pueda percibirse, explorarse e interpretarse mediante la interacción.

---

# 10 / DOCUMENTACIÓN DEL PROYECTO

## Recursos y archivos

Este repositorio contiene material relacionado con el desarrollo, diseño y presentación de MEKO.

| ARCHIVO | DESCRIPCIÓN |
|:---|:---|
| `02_01_Vista_isometrica.png` | Representación isométrica del diseño. |
| `02_05_Vista_explosionada.png` | Representación explosionada de la estructura. |
| `MEKO_Poster_60x90_cm.pdf` | Póster de presentación del proyecto. |
| `MEKO_Resumen_Expo_IBERO_2026_Corregido-v3.pages` | Documento de resumen del proyecto. |
| `LICENSE` | Archivo de licencia del repositorio. |

### Estructura del repositorio

```text
MEKO-Robot-interactivo-con-sensores-tactiles/
│
├── licencias_expo/
│
├── 02_01_Vista_isometrica.png
├── 02_05_Vista_explosionada.png
│
├── MEKO_Poster_60x90_cm.pdf
├── MEKO_Resumen_Expo_IBERO_2026_Corregido-v3.pages
│
├── LICENSE
└── README.md
```

*La estructura corresponde a los recursos de documentación y diseño contemplados en el repositorio.*

---

# 11 / CONTEXTO ACADÉMICO

## Expo IBERO · Otoño 2026

MEKO forma parte de un proyecto académico desarrollado en el contexto de la materia **Proyecto de Ingeniería I**, con el propósito de aplicar conocimientos de ingeniería al diseño y desarrollo de un prototipo tecnológico.

El proyecto permite integrar diferentes etapas del proceso de ingeniería:

1. Identificación de una problemática.
2. Definición de una propuesta de solución.
3. Diseño conceptual y mecánico.
4. Selección e integración de componentes.
5. Desarrollo del prototipo.
6. Documentación y presentación del proyecto.

### Información general

| CATEGORÍA | INFORMACIÓN |
|:---|:---|
| Nombre | MEKO |
| Tipo | Robot interactivo |
| Área | Robótica |
| Enfoque | Interacción humano-robot |
| Evento | Expo IBERO · Otoño 2026 |
| Asignatura | Proyecto de Ingeniería I |
| Nivel de complejidad | Hard Mode |

---

# 12 / EQUIPO DE DESARROLLO

## The people behind MEKO

Detrás de MEKO existe un equipo de estudiantes que comparte el interés por la ingeniería, la innovación y el desarrollo de soluciones tecnológicas.

El proyecto es resultado de un proceso colaborativo que integra investigación, diseño, desarrollo y documentación.

### TEAM MEMBERS

| INTEGRANTE |
|:---|
| Daniela Toríz García |
| Abril Pérez Martínez |
| Andrés Mejía Gutiérrez |

**Proyecto académico desarrollado para Expo IBERO · Otoño 2026.**

---

# 13 / USO DE HERRAMIENTAS DE INTELIGENCIA ARTIFICIAL

## AI-Assisted Documentation

Como parte del proceso de documentación se utilizaron herramientas de inteligencia artificial como apoyo para:

- Organización y estructuración de la documentación.
- Revisión de redacción y claridad de los contenidos.
- Apoyo en la elaboración del archivo README.
- Consulta y resolución de dudas relacionadas con la presentación técnica del proyecto.

La conceptualización, las decisiones de diseño y el desarrollo del proyecto corresponden al equipo de trabajo.

---

# 14 / LICENCIA Y USO

Este repositorio incluye un archivo `LICENSE` que establece las condiciones aplicables al uso, modificación y distribución del material publicado.

Para conocer los términos específicos, consulta el archivo [LICENSE](LICENSE).

---

<div align="center">

<br>

# ✦ M E K O ✦

### SENSE THE TOUCH. EXPRESS THE CONNECTION.

**Engineering meets interaction.**

<br>

Un proyecto que explora nuevas formas de conectar a las personas con la tecnología.

<br>

![Robotics](https://img.shields.io/badge/BUILT_WITH-CREATIVITY-8B5CF6?style=flat-square)
![Engineering](https://img.shields.io/badge/DRIVEN_BY-ENGINEERING-06B6D4?style=flat-square)
![Innovation](https://img.shields.io/badge/INSPIRED_BY-INNOVATION-EC4899?style=flat-square)

<br>

**MEKO · EXPO IBERO 2026**

</div>
