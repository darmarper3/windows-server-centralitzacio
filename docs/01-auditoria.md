# 2. Auditoría del Servidor y Análisis de Roles - Lliurament 1

## 1. Auditoría del Servidor Actual y Licenciamiento

### A. Comparativa de Ediciones: Standard vs. Datacenter
Para determinar la idoneidad del servidor de cara al futuro despliegue corporativo, se contrastan las dos ediciones principales de Windows Server 2025:

| Característica | Windows Server 2025 Standard | Windows Server 2025 Datacenter |
| :--- | :--- | :--- |
| **Perfil de uso** | Entornos físicos o con baja densidad de virtualización. | Centros de datos altamente virtualizados y nube privada. |
| **Derechos de virtualización** | Hasta **2 máquinas virtuales (OSE)** o contenedores Hyper-V por licencia (licenciando todos los núcleos físicos del host). | **Máquinas virtuales ilimitadas** y contenedores Hyper-V (con el licenciamiento de núcleos físicos adecuado). |
| **Storage Spaces Direct (S2D)** | No incluido. | Incluido (almacenamiento definido por software). |
| **Réplica de almacenamiento** | Limitada (1 asociación y 1 grupo de recursos de hasta 2 TB). | Ilimitada. |
| **Redes definidas por software (SDN)** | No incluido. | Incluido. |
| **Máquinas virtuales blindadas** | No incluido. | Incluido. |

### B. Diagnóstico del Sistema Instalado (Sin Instalación de Roles)
Mediante la ejecución de consultas de diagnóstico mediante PowerShell en la máquina virtual `win-srvv`, se identifican los parámetros actuales del sistema operativo:
* **Edición real detectada:** Microsoft Windows Server 2025 Standard Evaluation Server.
* **Modalidad de instalación:** Desktop Experience (con GUI).
* **Estado de licenciamiento:** Versión de evaluación activada (sujeta al parque de licencias por núcleo físico).

- **Evidencia del diagnóstico mediante PowerShell y estado de licencia:**
  > ![Diagnóstico PowerShell](../evidencias/01/t1-diagnostico_powershell.png)

---

## 2. Análisis Teórico de Roles y Servicios a Desplegar

Aunque en este Lliurament 1 **no se instalan roles**, se relacionan y explican conceptualmente los servicios que se implementarán en fases posteriores:
* **AD DS (Active Directory Domain Services):** Servicio de directorio para la gestión centralizada de identidades, usuarios, equipos y permisos.
* **DNS (Domain Name System):** Sistema de resolución de nombres, requisito indispensable para el correcto funcionamiento del dominio.
* **DHCP (Dynamic Host Configuration Protocol):** Asignación dinámica de parámetros IP en la red.
* **GPO (Group Policy Objects):** Políticas de grupo para aplicar configuraciones y restricciones centralizadas.
* **SMB (Server Message Block):** Protocolo de compartición de archivos en red local.
* **Hyper-V:** Hipervisor nativo de Microsoft que permite crear y gestionar máquinas virtuales para aislar servicios críticos.
* **Windows LAPS:** Solución para la gestión y rotación segura de contraseñas de administrador local.
* **Herramientas de administración y copias:** Uso de RSAT, WinRM y Windows Server Backup para la supervisión y protección del sistema.

---

## 3. Estudio de Ampliación: Optimización de Recursos (Apte+)

### A. Comparativa Técnica: Desktop Experience vs. Server Core
Para la selección del modo de instalación óptimo en los servidores corporativos de la empresa, se evalúan dos modalidades disponibles en Windows Server 2025:
* **Desktop Experience (Interfaz Gráfica / GUI):**
  * *Ventajas:* Curva de aprendizaje más baja, familiaridad con el entorno de escritorio de Windows, administración local intuitiva mediante el *Administrador del servidor* y herramientas visuales directas.
  * *Inconvenientes:* Mayor consumo de memoria RAM y potencia de CPU dedicado a renderizar el entorno gráfico; mayor espacio en disco necesario; superficie de ataque más amplia y mayor frecuencia de reinicios obligatorios debido a parches mensuales.
* **Server Core (Sin Entorno Gráfico):**
  * *Ventajas:* **Optimización extrema de recursos** (toda la potencia del hardware se destina exclusivamente a los servicios de red y directorio); **superficie de ataque drásticamente reducida** al eliminar componentes innecesarios; menor cantidad de actualizaciones críticas y reinicios.
  * *Inconvenientes:* Requiere gestión remota obligatoria mediante herramientas como PowerShell, Windows Admin Center o el paquete de administración remota RSAT desde un puesto técnico.

### B. Cálculo de Recursos y Dimensionamiento de Hardware
Para dimensionar correctamente la infraestructura de virtualización de la empresa bajo ambas modalidades, se estima el siguiente consumo de recursos:
* **Escenario A — Con Desktop Experience (Entorno Gráfico):**
  * *Servidor Principal (`win-srvv` / DC01):* 2 vCPU | 4 GB de RAM | 60 GB de almacenamiento.
  * *Servidor Secundario / Archivos:* 2 vCPU | 4 GB de RAM | 120 GB de almacenamiento.
  * **Total de recursos estimados:** **4 vCPU, 8 GB de RAM y 180 GB de disco** dedicados exclusivamente al sistema operativo de los servidores.
* **Escenario B — Con Server Core (Optimizado para el entorno corporativo):**
  * *Servidor Principal (`win-srvv` / DC01):* 2 vCPU | 2 GB de RAM | 40 GB de almacenamiento.
  * *Servidor Secundario / Archivos:* 2 vCPU | 2 GB de RAM | 100 GB de almacenamiento.
  * **Total de recursos estimados:** **4 vCPU, 4 GB de RAM y 140 GB de disco**.

> **Conclusión de la ampliación:** El uso de **Server Core** aporta un ahorro directo del 50% en memoria RAM, liberando recursos valiosos en el hipervisor para ejecutar más máquinas virtuales o mejorar el rendimiento general de los clientes de la red corporativa.
