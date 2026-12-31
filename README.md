# Portfolio de Sistemas – Rubén Ortiz

Laboratorios prácticos de **administración de sistemas**, hechos en un entorno propio que reproduce la infraestructura de una oficina. Cada laboratorio incluye qué configuré, los problemas que encontré y cómo los resolví, con capturas reales.

Llevo desde 2019 trabajando como técnico de sistemas y soporte, y tengo el Grado Superior de ASIR. Este portfolio documenta la parte de servidores e infraestructura; la parte de seguridad está en mi [Portfolio SOC](https://github.com/rubenowl/Portfolio-SOC).

## Laboratorio

| Máquina | Sistema | Función |
|---|---|---|
| `DC01` | Windows Server 2025 | Controlador de dominio, DNS y DHCP de `empresa.local` |
| `PC-ANTONIO` | Windows 11 Enterprise | Equipo de un empleado, unido al dominio |
| `FGT-LAB` | FortiGate-VM 7.4 | Firewall perimetral y puerta de enlace |
| `soc-wazuh1` | Ubuntu Server 24.04 + Wazuh | SIEM que vigila los equipos |

Todo funciona en VMware Workstation, en una red aislada.

```
                 Internet
                    │
           [ FortiGate FGT-LAB ] ── Wazuh (SIEM)
                    │
        ┌───────────┴───────────┐
   DC01 (AD, DNS, DHCP)     PC-ANTONIO
```

## Laboratorios

| # | Laboratorio | Qué demuestra |
|---|---|---|
| 01 | [Active Directory, DNS y DHCP](01-active-directory-dns-dhcp) | Controlador de dominio desde cero, unidades organizativas, usuarios y grupos, equipo unido al dominio, DHCP en Windows Server y vigilancia del SIEM sobre el controlador de dominio |
| 02 | [Directivas de grupo (GPO)](02-directivas-de-grupo) | Política de contraseñas y bloqueo, GPO de equipo y de usuario, herencia, restricciones por departamento, diagnóstico con `gpresult` y bloqueo de cuenta visto en el SIEM |
| 03 | [Servidor de archivos](03-servidor-de-archivos) | Carpetas por departamento con permisos NTFS y modelo AGDLP, herencia, enumeración basada en el acceso, unidad de red por GPO y comprobación con acceso efectivo |

**Próximos:** copias de seguridad, PowerShell para administración, parches con WSUS, Linux (Rocky Linux) y monitorización con Zabbix.

## Herramientas

**Windows Server:** Active Directory, DNS, DHCP, directivas de grupo (GPO), servidor de archivos y permisos NTFS, PowerShell
**Red:** FortiGate (políticas, NAT, DHCP), diagnóstico de red (ping, ARP, nslookup)
**Seguridad:** Wazuh (SIEM), eventos de seguridad de Windows
**Virtualización:** VMware Workstation

## Formación

- CFGS Administración de Sistemas Informáticos en Red (ASIR)
- Cisco Networking Academy: Introducción a la Ciberseguridad y Hacker Ético
- Fortinet: ruta Secure Networking (en curso)

## Contacto

[LinkedIn](https://www.linkedin.com/in/ortiz95r)
