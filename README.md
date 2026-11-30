
<div align="center">

<img src="02_01_Vista_isometrica.png" width="520" alt="Diseño isométrico de MEKO">

# M E K O
### INTERACTIVE ROBOT · TACTILE SENSING

**Un toque. Una reacción. Una conexión.**

Un prototipo de robótica interactiva que explora nuevas formas de comunicación entre humanos y máquinas mediante sensores táctiles, expresión visual y retroalimentación sonora.

<br>

![Project](https://img.shields.io/badge/PROJECT-ROBOTICS-8B5CF6?style=for-the-badge)
![HRI](https://img.shields.io/badge/FOCUS-HUMAN--ROBOT%20INTERACTION-06B6D4?style=for-the-badge)
![Expo](https://img.shields.io/badge/EXPO-IBERO%202026-EC4899?style=for-the-badge)
![License](https://img.shields.io/badge/LICENSE-MIT-22C55E?style=for-the-badge)

<br>

[ DESCRIPCIÓN ](#-sobre-meko) ·
[ FUNCIONAMIENTO ](#-cómo-funciona) ·
[ DISEÑO ](#-diseño-y-fabricación) ·
[ DOCUMENTACIÓN ](#-documentación) ·
[ EQUIPO ](#-equipo)

</div>

---

<div align="center">

## 01 / PROJECT OVERVIEW

### No es solamente un robot. Es una experiencia de interacción.

</div>

## 🟣 Sobre MEKO

**MEKO** es un prototipo de robot interactivo con sensores táctiles, desarrollado para explorar el potencial de la interacción humano-robot (*Human-Robot Interaction — HRI*).

El proyecto parte de una idea sencilla: transformar el contacto físico en una experiencia de comunicación entre una persona y un dispositivo robótico.

Mediante la detección del tacto, MEKO busca generar respuestas expresivas que combinan elementos visuales y auditivos, creando una interacción más cercana, dinámica e intuitiva.

Su diseño integra una estructura física fabricada mediante impresión 3D y corte láser, junto con una propuesta electrónica enfocada en la detección de estímulos y la expresión de estados de ánimo.

> **OUR VISION**
>
> Explorar cómo la tecnología puede ir más allá de ejecutar instrucciones y convertirse en un medio de interacción, expresión y acompañamiento.

---

## 🎯 02 / THE PROBLEM

### ¿Qué buscamos resolver?

La interacción con muchos dispositivos tecnológicos se limita a comandos, botones y respuestas funcionales.

MEKO explora una alternativa: una interacción más intuitiva basada en el contacto físico y en respuestas expresivas.

El proyecto aborda la falta de experiencias lúdicas de interacción y acompañamiento emocional accesibles mediante prototipos robóticos que respondan al tacto humano.

### 👥 Usuarios objetivo

- Público general.
- Niños interesados en experiencias tecnológicas.
- Entusiastas de la robótica educativa.
- Personas interesadas en nuevas formas de interacción humano-robot.

### 💡 Objetivo del proyecto

Diseñar y desarrollar un prototipo robótico capaz de reconocer el contacto humano y comunicar diferentes estados de ánimo mediante estímulos visuales y auditivos.

---

## ⚡ 03 / HOW IT WORKS

### SENSE. PROCESS. RESPOND.

La propuesta de interacción de MEKO se basa en tres etapas principales:

<div align="center">

| 01 · SENSE | 02 · PROCESS | 03 · RESPOND |
|:---:|:---:|:---:|
| Detectar el contacto humano | Interpretar la interacción | Comunicar una respuesta |
| 👆 | ⚙️ | 🤖 |

</div>

### Sistema de interacción

| Elemento | Función |
|:---|:---|
| Sensor táctil | Detectar el contacto físico. |
| Pantalla OLED | Representar los ojos y expresiones del robot. |
| LEDs | Complementar visualmente los cambios de estado. |
| Zumbador | Generar respuestas sonoras. |

### Diagrama conceptual

```mermaid
flowchart TD
    A([PERSONA]) --> B[Contacto físico]
    B --> C[Sensor táctil]
    C --> D[Interpretación de interacción]
    D --> E[Respuesta de MEKO]

    E --> F[Pantalla OLED]
    E --> G[Luces LED]
    E --> H[Zumbador]

    F --> I((Experiencia interactiva))
    G --> I
    H --> I

    style A fill:#8B5CF6,color:#fff,stroke:#8B5CF6
    style E fill:#06B6D4,color:#001018,stroke:#06B6D4
    style I fill:#8B5CF6,color:#fff,stroke:#8B5CF6
```

*El diagrama representa el comportamiento conceptual propuesto para el prototipo.*

---

## 🧠 04 / DESIGN & ENGINEERING

### Diseño pensado para integrar tecnología y experiencia

La estructura de MEKO fue concebida para alojar sus componentes electrónicos y dar forma a una interfaz física con la que las personas puedan interactuar.

El desarrollo contempla dos procesos principales de fabricación:

<div align="center">

### FABRICACIÓN DIGITAL

</div>

| Proceso | Aplicación |
|:---|:---|
| 🖨️ Impresión 3D | Fabricación del cuerpo y la cabeza. |
| ✂️ Corte láser | Fabricación de la caja de la base. |

### Galería de diseño

<div align="center">

**01 — VISTA ISOMÉTRICA**

<img src="02_01_Vista_isometrica.png" width="85%" alt="Vista isométrica del diseño MEKO">

*Diseño general del prototipo.*

<br><br>

**02 — VISTA EXPLOSIONADA**

<img src="02_05_Vista_explosionada.png" width="85%" alt="Vista explosionada del diseño MEKO">

*Distribución y composición de las piezas del diseño.*

<br><br>

**03 — EVIDENCIA DEL DESARROLLO**

<img src="Captura%20de%20pantalla%202026-11-24%20081121.png" width="85%" alt="Evidencia del desarrollo de MEKO">

*Registro visual del proyecto.*

</div>

---

## 🚀 05 / PROJECT FEATURES

### ¿Qué hace especial a MEKO?

- **Tactile Interaction:** detección del contacto humano mediante sensores táctiles.
- **Digital Expressions:** representación de expresiones mediante una pantalla OLED.
- **Visual Feedback:** uso de LEDs para complementar los estados del robot.
- **Sound Feedback:** respuestas auditivas mediante un zumbador.
- **Digital Manufacturing:** integración de impresión 3D y corte láser.
- **Human-Robot Interaction:** exploración de experiencias de interacción más intuitivas.

---

## 🏗️ 06 / DEVELOPMENT SCOPE

### Nivel de desarrollo

<details>
<summary><strong>Diseño mecánico y fabricación</strong></summary>

Desarrollo de la estructura física del robot mediante herramientas de fabricación digital, considerando el cuerpo, la cabeza y la base.

</details>

<details>
<summary><strong>Interacción electrónica</strong></summary>

Propuesta de integración de sensores táctiles, pantalla OLED, LEDs y zumbador para generar respuestas ante el contacto humano.

</details>

<details>
<summary><strong>Experiencia de usuario</strong></summary>

Diseño de una interacción sencilla, intuitiva y accesible para los usuarios objetivo.

</details>

---

## 📚 07 / DOCUMENTATION

### Documentación del proyecto

Los siguientes recursos forman parte de la documentación académica y técnica de MEKO.

| Recurso | Descripción |
|:---|:---|
| 📄 [Póster del proyecto](MEKO_Poster_60x90_cm.pdf) | Presentación visual del proyecto. |
| 📘 [Resumen del proyecto](MEKO_Resumen_Expo_IBERO_2026_Corregido-v3.pages) | Documento de presentación y descripción. |
| 📐 [Diseño isométrico](02_01_Vista_isometrica.png) | Vista general de la estructura. |
| 🧩 [Diseño explosionado](02_05_Vista_explosionada.png) | Representación de las piezas. |
| ⚖️ [Licencia](LICENSE) | Condiciones de uso del repositorio. |

---

## 🎓 08 / PROJECT INFORMATION

<div align="center">

| CATEGORY | INFORMATION |
|:---|:---|
| **Project name** | MEKO |
| **Project type** | Interactive Robotics |
| **Main focus** | Human-Robot Interaction (HRI) |
| **Academic event** | Expo IBERO · Autumn 2026 |
| **Course** | Proyecto de Ingeniería I |
| **Development level** | Hard Mode |
| **Manufacturing** | 3D Printing & Laser Cutting |

</div>

---

## 👩‍💻 09 / THE TEAM

### Behind MEKO

Este proyecto es resultado del trabajo colaborativo de un equipo de estudiantes interesados en la ingeniería, la tecnología y el desarrollo de soluciones interactivas.

<div align="center">

| DEVELOPMENT TEAM |
|:---:|
| **Daniela Toríz García** |
| **Abril Pérez Martínez** |
| **Andrés Mejia Gutiérrez** |

*Proyecto académico · Expo IBERO Otoño 2026*

</div>

---

## 🤖 10 / USE OF ARTIFICIAL INTELLIGENCE

### Transparencia y herramientas de apoyo

Durante el desarrollo de la documentación se utilizó ChatGPT como herramienta de apoyo para:

- Estructurar la redacción inicial del README.
- Organizar y mejorar la presentación de la documentación.
- Validar la sintaxis y el formato del archivo Markdown.

La conceptualización, el desarrollo y las decisiones del proyecto corresponden al equipo de trabajo.

---

## 📜 11 / LICENSE

Este repositorio se encuentra publicado bajo la **Licencia MIT**.

Consulta el archivo [LICENSE](LICENSE) para conocer los términos y condiciones correspondientes.

---

<div align="center">

<br>

# M E K O

### SENSE THE TOUCH. EXPRESS THE CONNECTION.

**A different way to experience human-robot interaction.**

<br>

![Robotics](https://img.shields.io/badge/MADE_WITH-CREATIVITY-8B5CF6?style=flat-square)
![Engineering](https://img.shields.io/badge/POWERED_BY-ENGINEERING-06B6D4?style=flat-square)
![Innovation](https://img.shields.io/badge/DRIVEN_BY-INNOVATION-EC4899?style=flat-square)

<br>

*Expo IBERO · Otoño 2026*

</div>
