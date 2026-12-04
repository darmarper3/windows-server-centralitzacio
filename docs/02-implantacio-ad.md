# FASE 2 · Identitats: qui pot entrar i qui pot accedir? - Tasca (ASIX ThinkLab)

| Datos de Configuración | Detalle |
| :--- | :--- |
| **Alumno** | Darío Martiáñez Pérez |
| **Número de PC** | PC-26 |
| **Red Interna (LAN)** | `192.168.26.0/24` |
| **Módulos** | ISO / FDM |

---

## 1. Introducción y Objetivos de la Fase 2

El presente documento recoge la implantación práctica, configuración y verificación de los servicios de directorio y centralización de identidades correspondientes a la **Fase 2** del proyecto del departamento de informática, adaptado al puesto de trabajo **PC-26**.

Siguiendo los criterios de evaluación de los módulos de **ISO** e **FDM**, esta fase aborda la transformación del primer servidor operativo en controlador de dominio (**DC01**), la implementación de Active Directory Domain Services (AD DS) y el servicio de nombres DNS, la construcción estructurada de Unidades Organizativas (OUs), la aplicación de políticas estrictas de seguridad (contraseñas y bloqueo), la unión de clientes Windows 11, y la verificación mediante análisis de tiquets Kerberos y grupos de seguridad efectivos.

---

## 2. Construcción y Promoción del Controlador de Dominio (DC01)

Para centralizar el control de accesos y la gestión de identidades de la organización, se ha configurado el servidor **DC01** con dirección IP estática `192.168.26.6`, instalando y promocionando los roles de servicios de dominio de Active Directory bajo el nombre de dominio raíz **`dario.local`**.

### A. Evidencias del Despliegue e Infraestructura Base
- **Proceso de promoción del servidor a Controlador de Domini (`DC01`):**
  > ![Promoción DC01](../evidencias/02/t2-promocion_dc01.png)

---

## 3. Arquitectura y Estructura Organizativa (OUs y Cuentas Ficticias)

Para cumplir con los requisitos de segmentación departamental requeridos por la organización, se ha desplegado una jerarquía limpia y estructurada bajo la unidad organizativa contenedora principal **`OU_Corporacion`**. Dicha estructura incluye cinco departamentos operativos (`Direccion`, `Administracion`, `Comercial`, `Produccion` y `SAT`), divididos internamente en subcontenedores específicos (`OU_Usuarios` y `OU_Equips`), junto con sus correspondientes grupos de seguridad globales (`GG_`) y cuentas de usuario asociadas.

### A. Comprobación Jerárquica en Active Directory (`dsa.msc`)
- **Visualización del árbol corporativo y sub-OUs departamentales:**
  > ![Estructura d'OUs en DC01](../evidencias/02/t2-estructura_ous_dc01.png)

### B. Resumen de Cuentas y Estructura de Grupos Globales
| Departamento | Contenedor / OU | Grupo de Seguridad Global | Usuario Ficticio (UPN) |
| :--- | :--- | :--- | :--- |
| **Dirección** | `OU=OU_Direccion,OU=OU_Corporacion` | `GG_Direccion` | `u.dir01@dario.local` |
| **Administración** | `OU=OU_Administracion,OU=OU_Corporacion` | `GG_Administracion` | `u.adm01@dario.local` |
| **Comercial** | `OU=OU_Comercial,OU=OU_Corporacion` | `GG_Comercial` | `u.com01@dario.local` |
| **Producción** | `OU=OU_Produccion,OU=OU_Corporacion` | `GG_Produccion` | `u.prd01@dario.local` |
| **SAT** | `OU=OU_SAT,OU=OU_Corporacion` | `GG_SAT` | `u.sat01@dario.local` |

---

## 4. Configuración de Políticas de Seguridad y Directivas de Grupo (`GPMC`)

Mediante la herramienta de administración de directivas de grupo (*Default Domain Policy*), se han configurado los parámetros de seguridad que regulan la robustez de las credenciales de acceso y la mitigación de ataques de fuerza bruta.

### A. Parámetros Técnicos Aplicados
* **Directiva de Contrasenyes:** Requisitos de complejidad habilitados (exigiendo combinación de mayúsculas, minúsculas, números y caracteres especiales, compatibles con claves de laboratorio como `Batoi@1234`) y una longitud mínima de 8 caracteres.
* **Directiva de Bloqueo de Comptes:** Umbral fijado exactamente en **4 intentos fallidos** de inicio de sesión, con una duración del bloqueo y un tiempo de restablecimiento de contadores fijados en **15 minutos**.

### B. Evidencias de Configuración de Políticas
- **Editor de administración de directivas de grupo (`gpmc.msc`):**
  > ![Polítiques de contrasenyes i bloqueig](../evidencias/02/t2-politicas_dc01.png)

---

## 5. Verificación de Registros DNS Internos y Resolución

Se ha verificado el correcto funcionamiento del servicio de nombres integrado en Active Directory, comprobando la existencia de los registros de zona directa (`dario.local`), el subdirectorio de servicios de directorio (`_msdcs.dario.local`) y los registros de servicio SRV (`_ldap._tcp`, `_kerberos._tcp`) que garantizan la localización del controlador y el centro de distribución de claves (KDC). Asimismo, se ha validado la correcta resolución de nombres desde los clientes de la red LAN.

### A. Evidencias de Verificación DNS
- **Administrador de DNS en DC01 y pruebas de resolución:**
  > ![Registros DNS en DC01](../evidencias/02/t2-registros_dns_dc01.png)

---

## 6. Integración de Clientes y Pruebas de Inicio de Sessió (Positivo y Negativo)

Se han unido dos equipos con Windows 11 (`win-cli` y `win-cli2`) al dominio corporativo `dario.local`. Se ha validado el inicio de sesión correcto con credenciales corporativas (*positive test*) y se ha ejecutado la prueba negativa de seguridad superando el umbral de intentos erróneos configurado en las directivas.

### A. Evidencias de Acceso y Bloqueo
- **Inicio de sesión positivo en los terminales cliente (`win-cli` y `win-cli2`):**
  > ![Inici de sessió correcte en clients](../evidencias/02/t2-login_usuarios_wincli.png)

- **Prueba negativa (Bloqueo de cuenta tras superar 4 intentos fallidos):**
  > ![Missatge de compte bloquejat](../evidencias/02/t2-bloqueo_cuenta_wincli.png)
  > ![Bloqueig addicional en client](../evidencias/02/t2-bloqueo_cuenta_wincli2.png)

---

## 7. Análisis de Autenticación (Kerberos) y Autorización (Grupos)

Para evidenciar la diferencia conceptual entre **autenticar-se** (demostrar la identidad de forma criptográfica ante el KDC) y **tindre autorització** (poseer los permisos necesarios sobre los recursos gracias a la pertenencia a un grupo), se han ejecutado herramientas de diagnóstico en el equipo cliente.

### A. Interpretación Técnica de las Herramientas
* **`klist`**: Muestra los tiquets de concesión de tiquets (`TGT`) y tiquets de servicio activos emitidos por el controlador de dominio a favor del usuario autenticado, confirmando la validez del protocolo Kerberos.
* **`whoami /groups`**: Muestra de forma detallada los identificadores de seguridad (SIDs) y la pertenencia efectiva del usuario a los grupos globales de seguridad de la organización (como `GG_Administracion`), demostrando que es dicha pertenencia la que otorga la autorización de acceso a los recursos compartidos.

### B. Evidencia de Diagnóstico
- **Salida de comandos `klist` y `whoami /groups` en entorno cliente:**
  > ![Consulta de tickets Kerberos i grups efectius](../evidencias/02/t2-kerberos_grupos_wincli.png)

---

## 8. Conclusiones Técnicas de la Fase 2

La implantación y verificación de la **Fase 2** en el puesto **PC-26** ha permitido consolidar un modelo centralizado de identidades bajo Active Directory sobre Windows Server 2025. La automatización mediante scripts de PowerShell para la generación de la estructura de OUs, unida a la rigurosa configuración de directivas de seguridad de contraseñas y bloqueo, garantiza un entorno robusto, trazable y totalmente adaptado a los estándares corporativos exigidos en los módulos de **ISO** e **FDM**.
