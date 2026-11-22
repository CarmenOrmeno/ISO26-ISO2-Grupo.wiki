<div align="center">

# 🏥 Radiodiagnóstico SESCAM

**Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica**
<br>Ingeniería del Software II · UCLM · curso 2026/27

[![CI](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/actions/workflows/maven.yml/badge.svg?branch=develop)](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/actions/workflows/maven.yml)
[![Versión](https://img.shields.io/github/v/release/CarmenOrmeno/ISO26-ISO2-Grupo?include_prereleases&label=versi%C3%B3n&color=1d76db)](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/releases)
![Java 17](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-multim%C3%B3dulo-C71A36?logo=apachemaven&logoColor=white)
![JUnit 6](https://img.shields.io/badge/JUnit-6.1.3-25A162?logo=junit5&logoColor=white)
![Cobertura](https://img.shields.io/badge/cobertura-%E2%89%A5%2075%25-success)
![MySQL 8](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Git Flow](https://img.shields.io/badge/ramas-Git%20Flow-F05032?logo=git&logoColor=white)

</div>

---

> 📖 Esta wiki es la **guía de lectura** del proyecto: desde aquí se llega a todos los artefactos.
> Las páginas se escriben en [`docs/wiki/`](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/tree/develop/docs/wiki) y se publican aquí automáticamente
> en cada cambio de `develop`.

## 🧭 Por dónde empezar

| | Página | Qué contiene |
|:---:|---|---|
| 👥 | [Equipo y roles](Equipo-y-roles) | Quién es quién, quién coordina y quién aprueba qué |
| 📝 | [Actas de reuniones](Actas-de-reuniones) | Una por reunión, con decisiones y compromisos → issues |
| 🎯 | [Requisitos y casos de uso](Requisitos-y-casos-de-uso) | RF, actores, diagramas y especificación de cada CU |
| 📅 | [Planificación](Planificacion) | Fases, iteraciones, esfuerzo RADIT, costes, fechas y versiones |
| 🏛️ | [Arquitectura](Arquitectura) | Módulos, capas, paquetes e interfaces (contratos) |
| 🔀 | [Plan de gestión de configuración](Plan-de-gestion-de-configuracion) | Git Flow, versiones, responsables, CI |
| 🛡️ | [Plan de calidad](Plan-de-calidad) | Características ISO 25010 priorizadas y cómo se controlan |
| 🧪 | [Plan de pruebas](Plan-de-pruebas) | Diseño de casos de prueba y resultados de Surefire y JaCoCo |
| 📘 | [Manual de usuario y de despliegue](Manual-de-usuario) | Instalación, MySQL, uso de la ventana, perfiles, recorrido guiado y problemas frecuentes |
| ⚖️ | [Decisiones](Decisiones) | Registro de decisiones del proyecto (D-001 … D-020) |
| 🪞 | [Autoevaluación y experiencia](Autoevaluacion-y-experiencia) | Una por persona (obligatoria) |

## 🚦 Estado del proyecto

| Versión | Fecha | Contenido | Estado |
|---|---|---|:---:|
| 🏷️ [v0.1.0](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/releases/tag/v0.1.0) | 08/11 | Línea base de la arquitectura: CU01–CU06 | ✅ |
| 🏷️ [v0.2.0](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/releases/tag/v0.2.0) | 22/11 | Flujo clínico y avisos al paciente: servidor de CU07–CU12, CU14, CU16 | ✅ |
| 🏷️ [v1.0.0](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/releases/tag/v1.0.0) | 22/11 | Producto completo: CU13, CU15, CU17–CU22, cliente JavaFX y persistencia MySQL | ✅ |
| 🏷️ [v1.0.1](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/releases/tag/v1.0.1) | 22/11 | Transición: pruebas de integración, manual de usuario y de despliegue, encapsulación del dominio | ✅ |

### Casos de uso

| Fase | CU | Servidor | Cliente |
|---|---|:---:|:---:|
| 🧱 Elaboración | [CU01](CU01) · [CU02](CU02) · [CU05](CU05) · [CU06](CU06) | ✅ | ✅ |
| 🧱 Elaboración | [CU03](CU03) · [CU04](CU04) | ✅ | ✅ |
| 🔨 Construcción | [CU07](CU07) · [CU08](CU08) · [CU09](CU09) · [CU10](CU10) · [CU11](CU11) · [CU12](CU12) · [CU13](CU13) · [CU14](CU14) · [CU15](CU15) · [CU16](CU16) · [CU17](CU17) · [CU18](CU18) · [CU19](CU19) · [CU20](CU20) · [CU21](CU21) · [CU22](CU22) | ✅ | ✅ |

✅ terminado · 🚧 en curso · ⏳ pendiente — el detalle de cada CU está en su
[issue](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/issues?q=label%3A%22caso+de+uso%22) y en el
[tablero](https://github.com/users/CarmenOrmeno/projects/1).

## 🔗 Trazabilidad

```mermaid
flowchart LR
    A["📝 Acta"] --> D["⚖️ Decisión<br/>DECISIONS.md"]
    D --> I["🎯 Issue CUxx<br/>plantilla «Caso de uso»"]
    I --> S["🖥️ Sub-issue servidor"]
    I --> C["💻 Sub-issue cliente"]
    S --> RS["🌿 feature/CUxx-servidor"] --> PS["🔀 PR «Closes #n»"]
    C --> RC["🌿 feature/CUxx-cliente"] --> PC["🔀 PR «Closes #m»"]
    PS --> DEV["develop"]
    PC --> DEV
    DEV --> REL["🏷️ release/X.Y.Z → main"]
```

Cada CU tiene su especificación en [docs/casos-de-uso/](https://github.com/CarmenOrmeno/ISO26-ISO2-Grupo/tree/develop/docs/casos-de-uso) y sus ramas `feature/CUxx-…`,
que no se borran al fusionar. En *Insights → Network* se ve la historia de las ramas.

## 🚀 Probarlo en 1 minuto

```bash
mvn verify                 # compila y pasa las pruebas (las de MySQL, si hay RADIO_DB_TEST_URL)
java -jar cliente/target/cliente-*.jar
```

Usuarios de demostración: `paciente1`, `medico1`, `admision1`, `admin1` · contraseña `demo`.
