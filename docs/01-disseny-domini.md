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
