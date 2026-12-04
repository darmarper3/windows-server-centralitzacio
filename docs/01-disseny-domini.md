# 3. Diseño de Dominio, Conectividad y Plan de Retorno - Lliurament 1

## 1. Compatibilidad e Integración de Equipos Cliente

### A. Entorno Windows 11 (`win-cli`)
* Las ediciones **Windows 11 Pro, Enterprise y Education** admiten la unión nativa a un dominio Active Directory.
* La edición **Windows 11 Home** no permite la unión tradicional a dominios, por lo que requerirá el acceso a recursos mediante credenciales SMB directas, VPN o la actualización de su licencia a Pro.

### B. Integración de Sistemas GNU/Linux (`deb-cli`) y macOS
Se han estudiado los mecanismos de integración para una red heterogénea:
* **GNU/Linux (Debian):** Uso de `realmd` y `SSSD` (o Winbind) para la autenticación contra AD y el acceso a recursos SMB.
* **macOS:** Enlace mediante *Directory Utility* y conexión a recursos compartidos a través del *Finder* (`smb://`).
* *Nota sobre GPO:* Ninguno de los dos sistemas soporta GPO nativas de Windows; la gestión centralizada en estos equipos debe delegarse en herramientas como Ansible o soluciones MDM.

---

## 2. Diseño de la Arquitectura Corporativa

### A. Parámetros Generales del Dominio y Red
* **Nombre DNS del futuro dominio:** `dario.local` (Implementado en la fase de directorio activo)
* **Nombre NetBIOS:** `DARIO`
* **Direccionamiento de red LAN:** `192.168.26.0/24` (Puerta de enlace: `192.168.26.1`)
* **Ámbito DHCP para clientes:** Rango de direcciones de la `192.168.26.50` a la `192.168.26.250` (`/24`)
* **Ubicación:** Sede central en Alcoi

### B. Estructura de Unidades Organizativas (OUs) y Departamentos
Basado en los **cinco departamentos oficiales de la empresa** (*Dirección, Administración, Comercial, Producción y SAT*), se diseña la jerarquía lógica de OUs implementada en el directorio activo:

* `dario.local`
  * `OU_Corporacion`
    * `OU_Direccion` (Usuarios y Equipos de Dirección)
    * `OU_Administracion` (Usuarios y Equipos de Administración)
    * `OU_Comercial` (Usuarios y Equipos de Comercial)
    * `OU_Produccion` (Usuarios y Equipos de Producción)
    * `OU_SAT` (Usuarios y Equipos de SAT)
    * `OU_Servidores`

### C. Topología de Máquinas Virtuales
| Hostname / VM (VirtualBox) | Sistema Operativo | Dirección IP | Gateway / DNS | Estado / Evolución Técnica |
| :--- | :--- | :--- | :--- | :--- |
| **win-srvv (DC01)** (Servidor) | Windows Server 2025 | `192.168.26.6/24` (Estática) | GW: `192.168.26.1`<br>DNS: `127.0.0.1` | Servidor auditado inicialmente bajo la denominación operativa genérica `win-srvv` (según las directrices de la guía inicial publicada el primer día) y adaptado posteriormente a la nomenclatura oficial **`DC01`** tras la actualización del enunciado del profesor, asumiendo el rol de Controlador de Dominio principal con AD DS y DNS integrados. |
| **win-cli** (Cliente) | Windows 11 Pro | `192.168.26.50 - 250` (Dinámica DHCP) | GW: `192.168.26.1`<br>DNS: `192.168.26.6` y `8.8.8.8` | Cliente de pruebas integrado en el dominio corporativo. |

> **Nota de Evolución del Diseño y Control de Cambios:** Durante la fase inicial de auditoría y planificación de red del primer día, la máquina virtual operaba bajo el identificador genérico `win-srvv` en cumplimiento con las especificaciones preliminares del enunciado. Tras la publicación de la actualización definitiva por parte del departamento en la jornada siguiente, se procedió a estandarizar el hostname a **`DC01`** para el despliegue del directorio activo. Esta evolución demuestra la flexibilidad del diseño, manteniendo intacta la infraestructura de red, la segmentación y el direccionamiento IP (`192.168.26.6`) planificados desde el origen.

---

## 3. Pruebas de Conectividad y Resolución de Nombres

Previo a la instalación de roles, se comprueba que la infraestructura de red básica responde correctamente:
1. Configuración IP estática en el servidor (`192.168.26.6`) y recepción de IP por DHCP en `win-cli` (dentro del rango `192.168.26.50 - 250`).
2. **Prueba de comunicación (`ping`):** Envío de paquetes ICMP bidireccionales entre el servidor y el cliente para validar la conectividad de red.
3. **Resolución de nombres (`nslookup google.es`):** Comprobación del tráfico de resolución de nombres externo.

- **Evidencias de Configuración IP (`ipconfig /all`):**
  > ![IPConfig Servidor](../evidencias/01/t1-ipconfig_winsrvv.png)
  > ![IPConfig Cliente](../evidencias/01/t1-ipconfig_wincli.png)

- **Evidencias de Conectividad (Ping):**
  > ![Ping Servidor](../evidencias/01/t1-ping_winsrvv.png)
  > ![Ping Cliente](../evidencias/01/t1-ping_wincli.png)

- **Evidencias de Resolución de Nombres (Nslookup):**
  > ![Nslookup Servidor](../evidencias/01/t1-nslookup_winsrvv.png)
  > ![Nslookup Cliente](../evidencias/01/t1-nslookup_wincli.png)

*Nota técnica:* «Para comprobar la futura integración, se configuró provisionalmente el cliente apuntando a la IP del servidor (`192.168.26.6`), verificando que la pila de red del sistema responde correctamente a las peticiones de resolución antes de levantar el rol definitivo de AD DS».

---

## 4. Plan de Contingencia y Punto de Retorno

Al tratarse de la fase final de diseño, y **antes de pasar a la promoción del directorio activo (donde se modifican parámetros críticos del sistema)**, se aseguró un punto de retorno:

### A. Creación del Checkpoint (Instantánea)
Se accede al gestor de VirtualBox y se genera una instantánea de la máquina virtual en su estado limpio previo a la promoción (`Estat_Limpio`).

- **Evidencia del Checkpoint en VirtualBox:**
  > ![Checkpoint VirtualBox](../evidencias/01/t1-checkpoint_virtualbox.png)

### B. Protocolo de Recuperación
En caso de que en la promoción fallara la configuración del dominio, se aplicaría la restauración de este Checkpoint para devolver la máquina virtual de manera instantánea a su estado limpio inicial sin pérdida de tiempo.

---

## 5. Conclusiones

El entorno se encuentra auditado, con la red `192.168.26.0/24` plenamente operativa entre el servidor (`192.168.26.6`, inicialmente identificado como `win-srvv` y evolucionado a `DC01`) y el cliente `win-cli`, la estructura lógica diseñada para los cinco departamentos de Alcoi bajo el dominio `dario.local`, y el punto de retorno preparado en VirtualBox, dando paso a la correcta implantación del servicio de directorio.
