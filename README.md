# PRÀCTICA FORMATIVA · INDIVIDUAL FORTALESA DIGITAL Dominis, accessos i seguretat

| Datos de Configuración | Detalle |
| :--- | :--- |
| **Alumno** | Darío Martiáñez Pérez |
| **Curso** | 1º ASIX |
| **Centro** | CIPFP Batoi |
| **Módulos** | Implantación de Sistemas Operativos (ISO) / Fundamentos de Hardware (FH) |
| **PC en el Aula** | PC-26 |
| **Red utilizada** | `192.168.26.0/24` |

---

## Descripción del Proyecto

Este repositorio contiene la documentación técnica y las evidencias de configuración del entorno de pruebas individualizado para la centralización de servicios de directorio, gestión de identidades, políticas de seguridad, integración de clientes y replicación bajo la arquitectura de Windows Server del proyecto departamental.

---

## Índice de Documentación (`docs/`)

A continuación se enlazan los informes técnicos detallados correspondientes a cada fase del proyecto almacenados en la carpeta `docs/`:

- **[01 - Justificación del Proyecto](docs/01-justificacio.md):** Objetivos, alcance de la infraestructura y justificación del diseño lógico y físico de la red corporativa.
- **[01 - Auditoría y Análisis Previo](docs/01-auditoria.md):** Auditoría de recursos hardware, capacidades del puesto PC-26 y verificación de requisitos previos del sistema operativo.
- **[01 - Diseño de Dominio](docs/01-disseny-domini.md):** Planificación del espacio de nombres (`dario.local`), jerarquía de Unidades Organizativas (OUs), estructura de grupos globales (`GG_`) y planificación del direccionamiento IP.
- **[02 - Implantación de Active Directory](docs/02-implantacio-ad.md):** *Despliegue del controlador de dominio primario (`DC01`), instalación de AD DS y DNS, automatización mediante scripts de PowerShell, configuración de políticas de seguridad (contraseñas y bloqueo), unión de clientes Windows 11, verificación de registros internos y validación mediante autenticación Kerberos y control de autorización.*
- **[03 - Replicación DC02](docs/03-dc02-replicacio.md):** Despliegue del controlador de dominio secundario (`DC02`), configuración de la replicación multimaestro de Active Directory y tolerancia a fallos del servicio DNS.
- **[04 - Informe Final](docs/04-informe-final.md):** Conclusiones globales, resumen de incidencias resueltas y verificación integral del sistema centralizado.

---

## Organización del Repositorio

- `docs/`: Ficheros en Markdown con la documentación técnica detallada de cada fase.
- `tecnologias/`: Descripciones y fichas técnicas de las tecnologías implementadas.
- `scripts/powershell/`: Automatizaciones de despliegue de OUs, usuarios y configuraciones de dominio.
- `diagramas/`: Esquemas de red y arquitectura lógica del directorio activo.
- `evidencias/`: Capturas de pantalla geolocalizadas y nomencladas rigurosamente para cada fase (`01/`, `02/`, `03/`, `04/`).
