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
* **Nombre DNS del futuro dominio:** `dario.local` (Se implementará en el Lliurament 2)
* **Nombre NetBIOS:** `DARIO`
* **Direccionamiento de red LAN:** `192.168.26.0/24` (Puerta de enlace: `192.168.26.1`)
* **Ámbito DHCP para clientes:** Rango de direcciones de la `192.168.26.50` a la `192.168.26.250` (`/24`)
* **Ubicación:** Sede central en Alcoi

### B. Estructura de Unidades Organizativas (OUs) y Departamentos
Basado en los **cinco departamentos oficiales de la empresa** (*Dirección, Administración, Comercial, Producción y SAT*), se diseña la jerarquía lógica de OUs preparada para el siguiente lliurament:

```text
dario.local
└── OU_Corporacion
    ├── OU_Direccion (OU_Usuarios_Direccion / OU_Equips_Direccion)
    ├── OU_Administracion (OU_Usuarios_Admin / OU_Equips_Admin)
    ├── OU_Comercial (OU_Usuarios_Comercial / OU_Equips_Comercial)
    ├── OU_Produccion (OU_Usuarios_Produccion / OU_Equips_Produccion)
    ├── OU_SAT (OU_Usuarios_SAT / OU_Equips_SAT)
    └── OU_Servidores
```

### C. Topología de Máquinas Virtuales
| Hostname / VM (VirtualBox) | Sistema Operativo | Dirección IP | Gateway / DNS | Estado Actual en Lliurament 1 |
| :--- | :--- | :--- | :--- | :--- |
| **win-srvv** (Servidor) | Windows Server 2025 | `192.168.26.6/24` (Estática) | GW: `192.168.26.1`<br>DNS: `127.0.0.1` | Servidor auditado, con IP configurada, **sin roles de AD DS ni DNS instalados todavía**. |
| **win-cli** (Cliente) | Windows 11 Pro | `192.168.26.50 - 250` (Dinámica DHCP) | GW: `192.168.26.1`<br>DNS: `192.168.26.6` y `8.8.8.8` | Cliente de pruebas operativo en la red local. |

---

## 3. Pruebas de Conectividad y Resolución de Nombres

Previo a la instalación de roles, se comprueba que la infraestructura de red básica responde correctamente:
1. Configuración IP estática en `win-srvv` (`192.168.26.6`) y recepción de IP por DHCP en `win-cli` (dentro del rango `192.168.26.50 - 250`).
2. **Prueba de comunicación (`ping`):** Envío de paquetes ICMP entre el cliente (`win-cli`) y el servidor (`192.168.26.6`) para validar la conectividad a nivel de red.
3. **Resolución de nombres (`nslookup google.es`):** Ejecución del comando `nslookup google.es` tanto en el servidor como en el cliente para verificar que la pila de red y el tráfico de resolución de nombres externo funcionan correctamente a través del DNS asignado actualmente.

- **Evidencias de Configuración IP (`ipconfig /all`):**
  > ![IPConfig Servidor](../evidencias/01/t1-ipconfig_winsrvv.png)
  > ![IPConfig Cliente](../evidencias/01/t1-ipconfig_wincli.png)

- **Evidencias de Conectividad y Resolución:**
  > ![Ping Comunicacion](../evidencias/01/t1-ping_comunicacion.png)
  > ![Nslookup Resolución](../evidencias/01/t1-nslookup_resolucion.png)

*Nota técnica:* «Para comprobar la futura integración, se configuró provisionalmente el cliente apuntando a la IP del servidor (`192.168.26.6`), verificando que la pila de red del sistema responde correctamente a las peticiones de resolución antes de levantar el rol definitivo de AD DS en el siguiente lliurament».

---

## 4. Plan de Contingencia y Punto de Retorno

Al tratarse de la fase final del Lliurament 1, y **antes de pasar al Lliurament 2 (donde se instalará AD DS y se modificarán parámetros críticos del sistema)**, se debe asegurar un punto de retorno:

### A. Creación del Checkpoint (Instantánea)
Se accede al gestor de VirtualBox y se genera una instantánea de la máquina virtual `win-srvv` en su estado limpio actual (`Lliurament1_Estat_Limpio`).

- **Evidencia del Checkpoint en VirtualBox:**
  > ![Checkpoint VirtualBox](../evidencias/01/t1-checkpoint_virtualbox.png)

### B. Protocolo de Recuperación
En caso de que en el próximo lliurament falle la promoción o la configuración del dominio, se aplicará la restauración de este Checkpoint para devolver la máquina virtual de manera instantánea a su estado limpio actual sin pérdida de tiempo.

---

## 5. Conclusiones

El entorno se encuentra auditado, con la red `192.168.26.0/24` plenamente operativa entre `win-srvv` (`192.168.26.6`) y `win-cli`, la estructura lógica diseñada sobre el papel para los cinco departamentos de Alcoi bajo el futuro dominio `dario.local`, y el punto de retorno preparado en VirtualBox, quedando todo listo para iniciar en cuanto se requiera el Lliurament 2.
