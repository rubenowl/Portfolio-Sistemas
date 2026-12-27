# Active Directory, DNS y DHCP con Windows Server 2025

> **Práctica en laboratorio propio.** Monté desde cero un controlador de dominio para una oficina: Active Directory, DNS y DHCP en Windows Server, un equipo Windows 11 unido al dominio y el SIEM vigilando el servidor. Las capturas son reales de mi laboratorio.

| Campo | Valor |
|---|---|
| **Servidor** | `DC01`, Windows Server 2025 Datacenter (evaluación) |
| **Dominio** | `empresa.local` (NetBIOS `EMPRESA`), nivel funcional Windows Server 2025 |
| **Roles** | Servicios de dominio de Active Directory, DNS, DHCP |
| **Cliente** | `PC-ANTONIO` (Windows 11 Enterprise) |
| **Red** | FortiGate como firewall perimetral; Wazuh como SIEM |
| **Herramientas** | Administrador del servidor, Usuarios y equipos de Active Directory, consola DHCP, PowerShell, VMware Workstation |

---

## 1. Objetivo

Reproducir la base de la infraestructura de una oficina con Windows: un servidor central donde se gestionan todos los usuarios, equipos y grupos, que además da a cada equipo su IP y resuelve los nombres de la red. Y, como en una empresa real, que el SIEM vigile el controlador de dominio, el equipo más crítico de la red.

## 2. Topología

```
                    Internet
                       │
              [ FortiGate FGT-LAB ] ── Wazuh (10.10.10.10)
                       │ 192.168.10.1
           ┌───────────┴────────────┐
      DC01 (192.168.10.10)      PC-ANTONIO (192.168.10.100)
      AD + DNS + DHCP           unido a empresa.local
```

| Equipo | IP | Función |
|---|---|---|
| FortiGate | `192.168.10.1` | Puerta de enlace y firewall |
| `DC01` | `192.168.10.10` (fija) | Controlador de dominio, DNS y DHCP |
| `PC-ANTONIO` | `192.168.10.100` (por DHCP) | Equipo de un empleado |
| Wazuh | `10.10.10.10` | SIEM, con agentes en `DC01` y `PC-ANTONIO` |

## 3. Preparación del servidor

Instalé Windows Server 2025 en VMware y configuré el nombre `DC01`, la zona horaria y una **IP fija**: un servidor nunca debe tomar su IP por DHCP, porque los equipos tienen que encontrarlo siempre en la misma dirección.

**Primer error: instalé la edición sin entorno gráfico.** Elegí sin querer la versión **Server Core**, que solo tiene línea de comandos y la herramienta SConfig.

![Server Core con SConfig](server-core-sconfig.png)

Desde Windows Server 2016 no se puede pasar de Server Core a la versión con escritorio, así que reinstalé eligiendo **Experiencia de escritorio**. Server Core se usa mucho en producción, porque ocupa menos y expone menos servicios; lo dejo para un laboratorio posterior.

## 4. Problemas de red y cómo los resolví

### El servidor no llegaba al firewall

Con la IP bien configurada, el ping al FortiGate respondía *"Host de destino inaccesible"* desde la propia IP del servidor, y la tabla ARP solo tenía entradas estáticas: el servidor preguntaba por la red quién tenía la `192.168.10.1` y nadie contestaba.

![Tabla ARP sin ninguna entrada dinámica](arp-vacia.png)

| Comprobación | Resultado |
|---|---|
| Configuración IP del servidor | Correcta |
| `Get-NetAdapter` | Tarjeta en estado *Up* |
| PC-ANTONIO, en la misma red, hace ping al FortiGate | Sí: el firewall y el segmento funcionan |
| Identificador del segmento de red en los `.vmx` de las dos máquinas | El mismo |

El problema estaba en la "capa del cable": la **tarjeta de red de la máquina virtual estaba desconectada en VMware**. La conecté desde la barra de estado de VMware y el ping empezó a responder.

![Ping al FortiGate antes y después de conectar la tarjeta](ping-fortigate.png)

**Lección:** en ese momento hice tres cambios seguidos (conectar la tarjeta, reiniciar y arrancar el FortiGate), así que no puedo asegurar al 100 % cuál lo resolvió. En un problema real hay que cambiar **una cosa cada vez** y probar entre medias.

### Sin resolución de nombres

El servidor llegaba al firewall, pero no a `google.com`. En los logs del FortiGate no aparecía ningún tráfico de `DC01`: no llegaba a salir nada, porque no conseguía traducir el nombre a una IP.

![Forward Traffic del FortiGate: solo tráfico de PC-ANTONIO](forward-traffic-sin-dc01.png)

**Causa:** le había puesto como DNS el FortiGate, que en este laboratorio no da servicio DNS a la red interna. **Solución:** copié el DNS de un equipo que funcionaba (PC-ANTONIO usaba `10.10.10.2`, la puerta de enlace de la red NAT de VMware).

## 5. Creación del dominio

Instalé el rol **Servicios de dominio de Active Directory** y promoví el servidor a controlador de dominio de un **bosque nuevo**, `empresa.local`, con DNS integrado.

![Get-ADDomain: dominio empresa.local](get-addomain.png)

Tras la promoción, el servidor pasó a usarse **a sí mismo** como DNS (`127.0.0.1` y `::1`). Para lo que no pertenece al dominio, como `google.com`, el asistente configuró un **reenviador** hacia el DNS que tenía antes.

![DNS del servidor tras la promoción](dns-tras-promocion.png)

![Salida a internet desde el controlador de dominio](ping-google.png)

Sobre el nombre: en las empresas se recomienda usar un subdominio del dominio público (por ejemplo, `ad.empresa.es`). El sufijo `.local` es habitual en pymes y suficiente para un laboratorio aislado.

## 6. Organización: unidades organizativas, usuarios y grupos

Creé una estructura propia, en lugar de dejar los objetos en los contenedores por defecto (`Users` y `Computers`), porque a los contenedores no se les pueden aplicar directivas de grupo:

```
empresa.local
└── EMPRESA
    ├── Usuarios
    │   ├── Administracion
    │   ├── Almacen
    │   └── Informatica
    ├── Equipos
    └── Grupos
```

![Estructura de unidades organizativas](estructura-ou.png)

| Decisión | Motivo |
|---|---|
| Usuarios con el formato `nombre.apellido` | Convención fácil de recordar y de automatizar |
| Un grupo global de seguridad por departamento: `GG_Administracion`, `GG_Almacen`, `GG_Informatica` | Los permisos se dan a grupos, no a usuarios sueltos: si alguien cambia de departamento, solo se le cambia de grupo |
| Usuarios con la opción **debe cambiar la contraseña en el siguiente inicio de sesión** | Como en un alta real: el administrador no conoce la contraseña definitiva |
| Cuenta de administrador **separada**, `admin.ruben`, en *Admins. del dominio* | La cuenta normal se usa para el día a día. Si la roban, el atacante no tiene el control del dominio |

## 7. Unión de PC-ANTONIO al dominio

Para unirse al dominio, un equipo pregunta a su DNS dónde está el controlador de dominio. Por eso, primero cambié en el servidor DHCP del FortiGate el **DNS que se reparte** a los equipos, para que apuntara a `DC01`. Después uní PC-ANTONIO a `empresa.local` con la cuenta de administrador e inicié sesión con un usuario del dominio:

![whoami: empresa\antonio.garcia](whoami-dominio.png)

Por último, moví el equipo del contenedor `Computers` a la OU `Equipos`, para poder aplicarle directivas:

![Equipo en la OU Equipos](equipo-en-ou-equipos.png)

Tras unirlo, el grupo *Admins. del dominio* pasa a ser administrador local del equipo: así los técnicos administran todos los equipos sin conocer la contraseña local de cada uno.

## 8. DHCP en Windows Server

Pasé el reparto de direcciones del FortiGate al servidor, para gestionar desde un solo sitio la IP, la puerta de enlace, el DNS y el dominio de cada equipo.

### Error 20070 al autorizar el servidor DHCP

Active Directory exige **autorizar** cada servidor DHCP antes de que reparta direcciones, para que nadie pueda conectar un DHCP falso en la red. La autorización falló con el error **20070**: *"El servicio DHCP no puede establecer contacto con Active Directory"*.

![Error 20070 en la autorización](error-20070.png)

**Diagnóstico:** el DNS resolvía correctamente el servidor, así que el problema no era de comunicación:

![Resolve-DnsName: DC01 resuelve a 192.168.10.10](resolve-dnsname.png)

**Causa:** para autorizar un servidor DHCP hay que pertenecer a **Administradores de empresas**, y la cuenta con la que lo intenté no estaba en ese grupo. No era la cuenta `Administrador` integrada del servidor: su SID termina en **1000**, mientras que la cuenta `Administrador` integrada siempre termina en **500**, y es esta la que pasa a *Administradores de empresas* al crear el bosque.

**Solución:** repetí la autorización con la cuenta `EMPRESA\Administrador`.

![Configuración de DHCP completada](dhcp-configuracion-completada.png)

**Lección:** el mensaje de error no siempre describe la causa real. Hablaba de no poder contactar con Active Directory, pero el problema eran los permisos.

### Ámbito y cambio de servidor DHCP

| Parámetro | Valor |
|---|---|
| Ámbito | `LAN-Empresa`, `192.168.10.100` – `192.168.10.200` / 24 |
| Puerta de enlace | `192.168.10.1` |
| DNS | `192.168.10.10` |
| Dominio | `empresa.local` |
| Duración de la concesión | 8 días |

![Opciones de DNS del ámbito](ambito-opciones-dns.png)

En una red solo puede haber **un servidor DHCP**: si hay dos, cada equipo recibe la configuración del que conteste primero. Por eso seguí este orden: crear el ámbito **desactivado**, apagar el DHCP del FortiGate y, después, **activar** el ámbito de Windows.

![Ámbito creado y desactivado](ambito-desactivado.png)

![Ámbito activo](ambito-activo.png)

PC-ANTONIO renovó su configuración y recibió su IP del nuevo servidor:

![Concesión de PC-ANTONIO en el servidor DHCP](concesiones-dhcp.png)

## 9. Seguridad: el SIEM vigilando el controlador de dominio

Instalé el agente de Wazuh en `DC01`. Tras registrarse tardó unos minutos en enviar su primer informe y pasar a activo:

![Agentes de Wazuh: PC-ANTONIO y DC01](agentes-wazuh.png)

### Prueba: un administrador del dominio no autorizado

Simulé la persistencia de un atacante que ya ha entrado en la red: crear una cuenta con un nombre que parece legítimo y darle permisos de administrador del dominio.

```powershell
New-ADUser -Name "soporte.extremo" -SamAccountName "soporte.extremo" `
  -Path "OU=Informatica,OU=Usuarios,OU=EMPRESA,DC=empresa,DC=local" `
  -AccountPassword (Read-Host -AsSecureString "Contraseña") -Enabled $true
Add-ADGroupMember -Identity "Admins. del dominio" -Members "soporte.extremo"
```

![Alertas de creación de la cuenta](alertas-creacion-cuenta.png)

![Alertas del cambio en Admins. del dominio](alertas-admins-dominio.png)

![Detalle: cuenta que hizo el cambio y cuenta afectada](detalle-evento-cuenta.png)

| Hora | Evento | Regla de Wazuh | Nivel |
|---|---|---|---|
| 17:10:17 | 4720: cuenta creada | 60109 *User account enabled or created* | 8 |
| 17:10:17 | 4738: propiedades de la cuenta modificadas | 60110 *User account changed* | 8 |
| 17:11:48 | 4728: miembro añadido a un grupo global | 60148 *Security Enabled Global Group Changed* | 5 |
| 17:11:48 | 4728 en *Admins. del dominio* | **60159 *Domain Admins Group Changed*** | **12** |
| 17:17:11 | 4725 y 4726: cuenta deshabilitada y eliminada (limpieza) | 60111 *User account disabled or deleted* | 8 |

El mismo evento 4728 activa dos reglas: una general, para cualquier grupo global, y una más específica y de mayor nivel cuando el grupo es *Admins. del dominio*. Es el equivalente, para todo el dominio, del evento 4732 que analicé en el caso de detección en Windows de mi [portfolio SOC](https://github.com/rubenowl/Portfolio-SOC).

### Nota de escalado

> **Alerta:** Domain Admins Group Changed (regla 60159, nivel 12), evento 4728.
> **Equipo/usuario:** controlador de dominio DC01. Cuenta que hizo el cambio: `EMPRESA\PC-Ruben`. Cuenta añadida: `soporte.extremo`. Grupo: *Admins. del dominio*.
> **Qué se observó:** el 24/12/2026 a las 17:10:17 se creó la cuenta `soporte.extremo` (evento 4720) y a las 17:11:48 se añadió al grupo *Admins. del dominio* (evento 4728).
> **Verificación:** el equipo de sistemas confirma que nadie ha creado esa cuenta ni ha pedido ese cambio.
> **Clasificación:** verdadero positivo: cuenta con privilegios de administrador del dominio no autorizada.
> **Acción:** se deshabilita `soporte.extremo` sin borrarla, se le cambia la contraseña y se saca de *Admins. del dominio*, para conservar las pruebas. Se escala con urgencia a N2 para investigar si la cuenta `PC-Ruben` está comprometida, desde dónde ha iniciado sesión y qué ha hecho `soporte.extremo` desde su creación.

Técnicas MITRE ATT&CK simuladas: **T1136.002** (*Create Account: Domain Account*) y **T1098** (*Account Manipulation*).

Al terminar la prueba, deshabilité y eliminé la cuenta:

![Alerta de cuenta deshabilitada o eliminada](alerta-cuenta-eliminada.png)

## 10. Lecciones aprendidas

- Un controlador de dominio depende del DNS: si el DNS falla, no se puede iniciar sesión ni unir equipos.
- *"Host de destino inaccesible"* con la tabla ARP vacía indica un problema de capa 2 (el "cable"), no de configuración IP ni de firewall.
- Cambiar una sola cosa cada vez es la única forma de saber qué ha resuelto un problema.
- Copiar la configuración de un equipo que funciona es un método rápido para aislar un fallo.
- Los objetos del AD se organizan en unidades organizativas propias: los contenedores por defecto no admiten directivas de grupo.
- Los permisos se asignan a grupos, y el administrador usa una cuenta separada para las tareas privilegiadas.
- En AD los permisos van por niveles: ser administrador del dominio no basta para tareas de todo el bosque, como autorizar un servidor DHCP.
- Un mensaje de error puede apuntar a una causa equivocada: hay que comprobar cada hipótesis.
- En una red solo debe haber un servidor DHCP activo, y el cambio se hace en orden para no dejar a los equipos sin IP.
- Añadir una cuenta a *Admins. del dominio* es una de las alertas más críticas de un SOC: quien entra en ese grupo controla toda la empresa.
