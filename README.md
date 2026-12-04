# N&K Scoring

### Software Development | Sports Technology | Real-Time Systems

![Version](https://img.shields.io/badge/Scoring-v4.9.2-blue)
![Controller](https://img.shields.io/badge/Controller-v5.2.6-blue)
![License Manager](https://img.shields.io/badge/License_Manager-v1.2.0-red)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Status](https://img.shields.io/badge/Status-Active-success)
![License](https://img.shields.io/badge/License-Proprietary-red)

## Acerca del proyecto

N&K Scoring es un ecosistema de software especializado en la digitalización, puntuación y gestión de competiciones de taekwondo.

El sistema integra aplicaciones de escritorio, comunicación en tiempo real, dispositivos físicos, gestión de torneos, administración de licencias y distribución de software.

Su desarrollo combina ingeniería de software con conocimientos prácticos del entorno deportivo, ofreciendo una solución tecnológica especializada para competiciones.

![N&K Scoring](Imagenes/01-combate-principal.png)

## Ecosistema de aplicaciones

| Aplicación | Versión | Funcionalidad |
|---|---|---|
| N&K Scoring | 4.9.2 | Puntuación y gestión de combates |
| Taekwondo Controller | 5.2.6 | Integración y configuración de controles físicos |
| NK License Manager | 1.2.0 | Administración de licencias de software |

## 1. N&K Scoring

Sistema central para la operación y puntuación de combates de taekwondo.

### Funcionalidades

- Marcador digital en tiempo real.
- Administración de asaltos y cronómetros.
- Registro de puntuaciones por técnica.
- Gestión de penalizaciones Gam-Jeom.
- Corrección manual de puntuaciones.
- Control de tiempos médicos.
- Visualización independiente mediante HDMI.
- Conexión de múltiples árbitros.
- Acceso a revisión de combates mediante Replay.
- Determinación del ganador.

### Combate en progreso

![Combate en progreso](Imagenes/02-combate-en-progreso.png)

### Estadísticas por asalto

Desglose de puntuaciones según técnicas ejecutadas, penalizaciones y asaltos ganados.

![Estadísticas](Imagenes/06-resumen-round.png)

### Resultado final

Presentación del ganador y resultado del combate.

![Resultado final](Imagenes/07-resultado-final.png)

## 2. Tournament Manager

Módulo para la organización de competiciones deportivas mediante llaves de eliminación.

### Funcionalidades

- Organización de combates.
- Gestión de participantes.
- Rondas preliminares, semifinales y finales.
- Avance de competidores según resultados.
- Inicio de combates desde las llaves.
- Determinación del campeón.

![Tournament Manager](Imagenes/03-tournament-manager.png)

## 3. Taekwondo Controller

Aplicación complementaria para conectar dispositivos físicos y transmitir las puntuaciones de los árbitros al servidor central.

### Funcionalidades

- Compatibilidad con controles DualSense.
- Conexión mediante Bluetooth.
- Comunicación mediante HID.
- Comunicación en tiempo real con Socket.IO.
- Configuración de hasta cuatro puestos de arbitraje.
- Detección de controles conectados.
- Monitoreo del estado de batería.
- Diagnóstico de conexiones.
- Acceso desde dispositivos móviles mediante QR.
- Configuración personalizada de botones.

### Panel de control

![Controller](Imagenes/04-controller-inicio.png)

### Configuración de dispositivos

![Configuración](Imagenes/05-controller-configuracion.png)

## 4. NK License Manager

Aplicación administrativa para gestionar las licencias y la distribución comercial del software.

### Funcionalidades

- Autenticación de administradores.
- Creación de licencias.
- Administración de planes.
- Control de fechas de vencimiento.
- Suspensión de licencias.
- Renovación de suscripciones.
- Administración de equipos autorizados.
- Historial de licencias.
- Configuración de períodos de funcionamiento sin conexión.

![License Manager](Imagenes/08-panel-licencias.png)

## Tecnologías utilizadas

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

| Tecnología | Implementación |
|---|---|
| JavaScript | Lógica de aplicación |
| Node.js | Entorno de ejecución y servidor |
| Socket.IO | Comunicación en tiempo real |
| HID | Integración con dispositivos físicos |
| Bluetooth | Conectividad inalámbrica |
| SQL | Gestión de datos |
| PowerShell | Automatización de procesos |
| Inno Setup | Creación de instaladores |
| Git y GitHub | Control de versiones |

## Arquitectura general

```mermaid
flowchart TD
    A[Controles físicos DualSense] --> B[Taekwondo Controller]
    C[Dispositivos móviles] --> D[Servidor central]
    B -->|Socket.IO| D
    D --> E[Consola central]
    D --> F[Marcador HDMI]
    D <--> G[Tournament Manager]
    E --> H[Resultados y estadísticas]
    E --> I[Replay]
    J[NK License Manager] -. Licenciamiento .-> K[N&K Scoring]
```

## Desarrollo e ingeniería de software

El proyecto comprende diferentes áreas del ciclo de desarrollo de software:

- Diseño de arquitectura cliente-servidor.
- Desarrollo de interfaces de usuario.
- Integración de hardware y software.
- Comunicación mediante eventos en tiempo real.
- Administración de datos.
- Automatización de procesos.
- Pruebas funcionales y diagnóstico.
- Control de versiones.
- Generación de instaladores para Windows.
- Implementación de un sistema de licenciamiento.
- Mantenimiento y actualización de aplicaciones.

## Instalación y distribución

El ecosistema dispone de instaladores independientes para Windows:

| Instalador | Versión |
|---|---|
| NK Scoring Setup | 4.9.2 |
| Taekwondo Controller Setup | 5.2.6 |
| NK License Manager Setup | 1.2.0 |

## Estado del proyecto

El proyecto se encuentra en desarrollo y mejora continua, con versiones independientes para sus diferentes aplicaciones.

## Propiedad intelectual

N&K Scoring es un proyecto de software propietario.

Este repositorio público tiene fines exclusivamente informativos, demostrativos y profesionales.

El código fuente, los instaladores privados y los componentes internos del sistema se mantienen bajo acceso restringido.

No se autoriza la reproducción, modificación o distribución del software sin autorización de sus titulares.

## Desarrollo

**Nohan & Kiki**

## Co-Founders

- [Mariangel Rodríguez](https://github.com/mariangelrodriguez09)
  — Co-Founder & Software Developer

Costa Rica

2026 - Todos los derechos reservados.

---

### N&K Scoring
**Tecnología aplicada al deporte.**
