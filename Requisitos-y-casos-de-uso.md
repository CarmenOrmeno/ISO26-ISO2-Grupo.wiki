# 🎯 Requisitos y casos de uso

[🏠 Inicio](Home)

> Actores, requisitos funcionales (1 RF = 1 CU), priorización por fases y diagramas de casos de uso.

---

## 🧑‍⚕️ 1. Actores

| Actor | Tipo | Descripción |
|---|---|---|
| Paciente | Humano | Usuario básico: citas, notificaciones, historial, incidencias y encuestas |
| Médico | Humano | **Hereda del Paciente** (D-005). Solicita pruebas, seguimientos, informes, estadísticas |
| Administrativo | Humano | Personal de admisión: pacientes, citas, agendas, listas de espera, informes operativos |
| Administrador | Humano | Configuración, roles y permisos, auditoría, integración, estadísticas globales |
| Aplicación cliente | Sistema | Actor del diagrama del servidor: invoca las interfaces `api` |
| SSO, HCE, Admisión, RIS/PACS | Sistema externo | Simulados con interfaces (D-009) |
| Temporizador | Sistema | Dispara recordatorios y genera citas de seguimiento |

## 📋 2. Requisitos funcionales (1 RF : 1 CU, D-004)

| RF | Descripción | Actor | CU |
|---|---|---|---|
| RF01 | Consultar y gestionar sus citas: confirmar, solicitar cambio o cancelar | Paciente | CU07 |
| RF02 | Recibir notificaciones y recordatorios de citas, preparación e informes disponibles | Paciente | CU12 |
| RF03 | Consultar el historial de pruebas realizadas | Paciente | CU13 |
| RF04 | Comunicar incidencias y responder encuestas de satisfacción | Paciente | CU15 |
| RF05 | Consultar información de pruebas de seguimiento y revisiones periódicas | Paciente | CU16 |
| RF06 | Solicitar una prueba con indicación clínica, justificación y prioridad | Médico | CU04 |
| RF07 | Prescribir pruebas de seguimiento periódicas que generan nuevas solicitudes | Médico | CU10 |
| RF08 | Consultar el estado de sus solicitudes y las agendas disponibles | Médico | CU14 |
| RF09 | Crear informes y consultar informes e imágenes de sus pacientes | Médico | CU09 |
| RF10 | Registrar la realización de la prueba y sus incidencias | Médico | CU08 |
| RF11 | Consultar estadísticas de sus solicitudes (espera, recursos, adherencia) | Médico | CU20 |
| RF12 | Alta, modificación y baja de pacientes | Administrativo | CU02 |
| RF13 | Gestionar citas: asignar, reprogramar y cancelar | Administrativo | CU06 |
| RF14 | Gestionar las agendas de cada día (sala/equipo y médico) | Administrativo | CU05 |
| RF15 | Gestionar listas de espera, prioridades y huecos de agenda | Administrativo | CU11 |
| RF16 | Generar informes operativos: ocupación, tiempos de espera, cancelaciones | Administrativo | CU21 |
| RF17 | Configurar parámetros: tipos de prueba, horarios, políticas de citación | Administrador | CU03 |
| RF18 | Gestionar roles y permisos | Administrador | CU17 |
| RF19 | Auditar actividades y accesos a datos clínicos | Administrador | CU18 |
| RF20 | Integrar con SSO, HCE, admisión y RIS/PACS | Administrador | CU19 |
| RF21 | Generar estadísticas globales y reportes de uso | Administrador | CU22 |
| RF22 | Iniciar y cerrar sesión (SSO corporativo) — **añadido** (D-004) | Todos | CU01 |

## 🥇 3. Casos de uso priorizados y asignados a fases

Criterio de prioridad: primero los CU que crean las **entidades centrales y los adaptadores** (línea base
de la arquitectura), después los que dependen de ellos, y al final consultas y estadísticas.

| Prioridad | CU | Nombre | Fase | Complejidad | Especificación |
|---|---|---|---|---|---|
| 1 | CU01 | Iniciar sesión | Elaboración | Media | [CU01](CU01) |
| 2 | CU02 | Gestionar pacientes | Elaboración | Media | [CU02](CU02) |
| 3 | CU03 | Configurar catálogo y parámetros | Elaboración | Media | [CU03](CU03) |
| 4 | CU04 | Solicitar prueba | Elaboración | Alta | [CU04](CU04) |
| 5 | CU05 | Gestionar agendas | Elaboración | Alta | [CU05](CU05) |
| 6 | CU06 | Gestionar citas | Elaboración | Alta | [CU06](CU06) |
| 7 | CU07 | Gestionar mis citas | Construcción | Media | [CU07](CU07) |
| 8 | CU08 | Registrar realización e incidencias | Construcción | Media | [CU08](CU08) |
| 9 | CU09 | Gestionar informes e imágenes | Construcción | Alta | [CU09](CU09) |
| 10 | CU10 | Prescribir seguimiento | Construcción | Alta | [CU10](CU10) |
| 11 | CU11 | Gestionar listas de espera | Construcción | Media | [CU11](CU11) |
| 12 | CU12 | Notificar y recordar | Construcción | Media | [CU12](CU12) |
| 13 | CU13 | Consultar historial | Construcción | Baja | [CU13](CU13) |
| 14 | CU14 | Consultar estado de solicitudes y agendas | Construcción | Baja | [CU14](CU14) |
| 15 | CU15 | Comunicar incidencias y encuestas | Construcción | Baja | [CU15](CU15) |
| 16 | CU16 | Consultar seguimientos | Construcción | Baja | [CU16](CU16) |
| 17 | CU17 | Gestionar roles y permisos | Construcción | Media | [CU17](CU17) |
| 18 | CU18 | Auditar accesos | Construcción | Media | [CU18](CU18) |
| 19 | CU19 | Integrar sistemas hospitalarios | Construcción | Alta | [CU19](CU19) |
| 20 | CU20 | Consultar estadísticas del médico | Construcción | Media | [CU20](CU20) |
| 21 | CU21 | Generar informes operativos | Construcción | Media | [CU21](CU21) |
| 22 | CU22 | Generar estadísticas globales | Construcción | Baja | [CU22](CU22) |

### 🧺 Agrupación en iteraciones de Construcción (D-016)

| Iteración | CU | Criterio de agrupación |
|---|---|---|
| It7 | CU07, CU12 | Citas del paciente y los avisos que generan |
| It8 | CU08, CU09 | Realización de la prueba y su informe |
| It9 | CU10, CU16 | Seguimientos: prescribirlos y consultarlos |
| It10 | CU11, CU14 | Esperas, prioridades y consultas sobre solicitudes y agendas |
| It11 | CU13, CU15 | Portal del paciente: historial, incidencias y encuestas |
| It12 | CU17, CU18, CU19 | Administración: permisos, auditoría e integración |
| It13 | CU20, CU21, CU22 | Estadísticas e informes |

## 🖼️ 4. Diagrama general de casos de uso (cliente)

```mermaid
flowchart LR
    PAC(["🧑 Paciente"])
    MED(["🩺 Médico"])
    ADM(["🗂️ Administrativo"])
    ADMIN(["🛠️ Administrador"])
    MED -. hereda de .-> PAC
    subgraph SIS["🏥 Radiodiagnóstico SESCAM"]
        CU01(["CU01 Iniciar sesión"])
        CU07(["CU07 Gestionar mis citas"])
        CU12(["CU12 Notificar y recordar"])
        CU13(["CU13 Consultar historial"])
        CU15(["CU15 Incidencias y encuestas"])
        CU16(["CU16 Consultar seguimientos"])
        CU04(["CU04 Solicitar prueba"])
        CU10(["CU10 Prescribir seguimiento"])
        CU14(["CU14 Estado de solicitudes y agendas"])
        CU09(["CU09 Informes e imágenes"])
        CU08(["CU08 Registrar realización"])
        CU20(["CU20 Estadísticas del médico"])
        CU02(["CU02 Gestionar pacientes"])
        CU06(["CU06 Gestionar citas"])
        CU05(["CU05 Gestionar agendas"])
        CU11(["CU11 Listas de espera"])
        CU21(["CU21 Informes operativos"])
        CU03(["CU03 Configurar catálogo"])
        CU17(["CU17 Roles y permisos"])
        CU18(["CU18 Auditar accesos"])
        CU19(["CU19 Integrar sistemas"])
        CU22(["CU22 Estadísticas globales"])
    end
    PAC --- CU01 & CU07 & CU12 & CU13 & CU15 & CU16
    MED --- CU04 & CU10 & CU14 & CU09 & CU08 & CU20
    ADM --- CU01 & CU02 & CU06 & CU05 & CU11 & CU21
    ADMIN --- CU01 & CU03 & CU17 & CU18 & CU19 & CU22
```

## 🖥️ 5. Diagrama del servidor (actores de tipo sistema)

```mermaid
flowchart LR
    APP(["💻 Aplicación cliente"])
    TMP(["⏰ Temporizador"])
    subgraph SRV["🖥️ Servidor"]
        API(["Operaciones de la API"])
        A(["Autenticar"])
        S(["Sincronizar paciente"])
        I(["Almacenar / recuperar imágenes"])
        R(["Enviar recordatorios"])
        G(["Generar citas de seguimiento"])
    end
    SSO(["🔐 SSO"])
    HCE(["📁 HCE"])
    ADMS(["🗂️ Admisión"])
    PACS(["🩻 RIS/PACS"])
    APP --- API
    APP --- A
    A --- SSO
    S --- HCE
    S --- ADMS
    I --- PACS
    TMP --- R
    TMP --- G
```

---

[🏠 Inicio](Home) · [⬆️ Arriba](#)
