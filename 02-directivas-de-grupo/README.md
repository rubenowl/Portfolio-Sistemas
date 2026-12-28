# Directivas de grupo (GPO): contraseñas, bloqueo de cuentas y configuración centralizada

> **Práctica en laboratorio propio.** Sobre el dominio `empresa.local` del [laboratorio 01](../01-active-directory-dns-dhcp), configuré directivas de grupo para todo el dominio, para los equipos y para un departamento concreto, comprobé que llegaban a quien debían y vi en el SIEM el bloqueo de una cuenta. Las capturas son reales de mi laboratorio.

| Campo | Valor |
|---|---|
| **Servidor** | `DC01`, Windows Server 2025 (controlador de dominio de `empresa.local`) |
| **Cliente** | `PC-ANTONIO` (Windows 11 Enterprise, unido al dominio) |
| **Herramientas** | Administración de directivas de grupo (`gpmc.msc`), `gpupdate`, `gpresult`, `auditpol`, Wazuh |
| **Conceptos** | Configuración de equipo y de usuario, vínculos, herencia, orden de aplicación, filtrado de seguridad, preferencias de GPO, auditoría |

---

## 1. Objetivo

En una empresa no se configura cada equipo a mano: se define una vez en el controlador de dominio y llega automáticamente a todos los usuarios y equipos. El objetivo era aplicar las configuraciones más habituales (seguridad de las contraseñas, bloqueo de pantalla, ajustes del Explorador y restricciones por departamento), comprobar a quién llega cada una y detectar en el SIEM el bloqueo de una cuenta.

## 2. Conceptos clave

| Concepto | Qué significa |
|---|---|
| **Configuración del equipo** | Se aplica a los **equipos** de la OU, al arrancar |
| **Configuración de usuario** | Se aplica a los **usuarios** de la OU, al iniciar sesión |
| **Vínculo** | Una GPO no hace nada hasta que se vincula a una OU o al dominio |
| **Herencia** | Una GPO vinculada a una OU se aplica también a las OU que contiene |
| **Orden (LSDOU)** | Local, sitio, dominio y OU: si dos GPO configuran lo mismo, gana la última en aplicarse |
| **Filtrado de seguridad** | A quién de la OU se aplica. Por defecto, a *Usuarios autentificados* |

El error más habitual es vincular una GPO con configuración de usuario a una OU donde solo hay equipos: no hace nada. Por eso en el laboratorio 01 separé las OU `Usuarios` y `Equipos`.

## 3. Problema: la opción Editar aparecía en gris

Al intentar editar la *Default Domain Policy*, la opción **Editar…** estaba deshabilitada.

![Editar en gris](editar-en-gris.png)

**Causa:** no tenía permiso para editar GPO con la sesión que estaba usando. Por defecto solo pueden hacerlo *Admins. del dominio*, *Administradores de empresas* y *Propietarios del creador de directivas de grupo*. Además, Windows lee los grupos de una cuenta **al iniciar sesión**: si cambian, hay que cerrar sesión para que se apliquen.

**Solución:** reinicié e inicié sesión con mi cuenta de administración `admin.ruben`, que está en *Admins. del dominio*. Como hice dos cambios a la vez, no puedo asegurar cuál de los dos lo resolvió; en cualquier caso, la buena práctica es usar siempre la cuenta de administración para estas tareas.

## 4. Política de contraseñas y bloqueo de cuentas

Para las cuentas del dominio, esta política **solo tiene efecto a nivel de dominio**: en una GPO vinculada a una OU no se aplica. Por eso la configuré en la **Default Domain Policy**.

| Opción | Valor |
|---|---|
| Longitud mínima de la contraseña | 12 caracteres |
| Requisitos de complejidad | Habilitada |
| Historial de contraseñas | 24 recordadas |
| Umbral de bloqueo de cuenta | 5 intentos fallidos |
| Duración del bloqueo | 15 minutos |
| Restablecer el contador tras | 15 minutos |

![Directiva de contraseñas](directiva-contrasenas.png)

![Directiva de bloqueo de cuenta](directiva-bloqueo.png)

La opción *Permitir bloqueo de cuenta de administrador* venía habilitada: en las versiones actuales de Windows, también la cuenta `Administrador` integrada se bloquea, y deja de ser un objetivo fácil para la fuerza bruta.

Mantuve la vigencia máxima de 42 días que trae por defecto, aunque las recomendaciones actuales de Microsoft y del NIST son no obligar a cambiar la contraseña periódicamente cuando es larga y hay MFA, porque los cambios frecuentes llevan a contraseñas predecibles.

![gpupdate /force aplicado correctamente](gpupdate.png)

## 5. GPO propias

| GPO | Mitad | Vinculada a | Qué hace |
|---|---|---|---|
| `EQ-Bloqueo-Pantalla2` | Equipo | OU `Equipos` | Bloquea la sesión tras 10 minutos sin uso (*Inicio de sesión interactivo: límite de inactividad del equipo* = 600 s) |
| `US-Mostrar-Extensiones` | Usuario | OU `Usuarios` | Muestra las extensiones de archivo, mediante una preferencia de registro: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced\HideFileExt` = 0 |
| `US-Almacen-Restricciones` | Usuario | OU `Usuarios\Almacen` | Prohíbe el acceso al Panel de control y a la Configuración de Windows |

Los prefijos `EQ-` y `US-` indican, solo con el nombre, si la GPO es de equipo o de usuario.

![Estructura de GPO vinculadas a las OU](estructura-gpo.png)

`US-Mostrar-Extensiones` está vinculada a `Usuarios`, pero los usuarios están en las subcarpetas de cada departamento: se les aplica por **herencia**. Mostrar las extensiones evita uno de los trucos más comunes del malware, un ejecutable llamado `factura.pdf.exe` que, con las extensiones ocultas, se ve como `factura.pdf`.

## 6. Comprobación en el equipo

Inicié sesión en PC-ANTONIO con `lucia.gaitan`, usuaria de Almacén, y comprobé con `gpresult /r` qué directivas recibía:

![gpresult de la usuaria de Almacén](gpresult-almacen.png)

| Dato | Valor |
|---|---|
| Ubicación en AD | `OU=Almacen,OU=Usuarios,OU=EMPRESA` |
| Directivas aplicadas desde | `DC01.empresa.local` |
| GPO de usuario aplicadas | `US-Almacen-Restricciones` y `US-Mostrar-Extensiones` |

La *Default Domain Policy* aparece entre las filtradas para el usuario, porque su parte de usuario está vacía: toda su configuración es de equipo.

Los efectos se comprobaron en la sesión:

![El Panel de control está restringido](restriccion-panel-control.png)

![El Explorador muestra las extensiones (.zip, .exe, .xml)](extensiones-visibles.png)

Si un usuario llama con el mensaje *"Esta operación ha sido cancelada debido a las restricciones especificadas para este equipo"*, `gpresult /r` muestra qué GPO se lo está aplicando.

**Pendiente de comprobar:** la aplicación de `EQ-Bloqueo-Pantalla2` en el equipo (`gpresult /r /scope computer`) y que un usuario de otro departamento sí puede abrir el Panel de control.

## 7. Seguridad: una cuenta bloqueada vista en el SIEM

Fallé la contraseña de `antonio.garcia` en la pantalla de inicio de sesión de PC-ANTONIO. Windows 11 retrasa cada nuevo intento tras un fallo, y al alcanzar el umbral la cuenta quedó bloqueada:

![Windows retrasa el siguiente intento](retraso-intentos.png)

![Cuenta bloqueada](cuenta-bloqueada.png)

En Wazuh, los eventos aparecen en **dos equipos distintos**:

![Fallos en PC-ANTONIO y bloqueo en DC01](alertas-bloqueo-wazuh.png)

| Hora | Equipo | Evento | Regla de Wazuh | Nivel |
|---|---|---|---|---|
| 20:22:41 – 20:29:35 | PC-ANTONIO | 4625: inicio de sesión fallido | 60122 *Logon Failure - Unknown user or bad password* | 5 |
| 20:29:35 | **DC01** | **4740: cuenta bloqueada** | **60115 *User account locked out (multiple login errors)*** | **9** |

Los fallos se registran en el equipo donde se intenta entrar; el bloqueo, en el controlador de dominio, que es quien lleva la cuenta de intentos. Ver juntos los eventos de los dos equipos es **correlación**, la razón de ser de un SIEM.

### Lectura de un evento 4625

![Detalle de un evento 4625](detalle-4625.png)

| Campo | Valor | Lectura |
|---|---|---|
| `targetUserName` | `antonio.garcia` | Cuenta con la que se intentó entrar |
| `logonType` | 2 | Interactivo: alguien delante del equipo |
| `ipAddress` | `127.0.0.1` | El propio equipo, no la red |
| `subjectUserName` | `DESKTOP-5I1FC06$` | La cuenta del equipo (el `$` final), que gestiona la pantalla de inicio de sesión |
| `status` / `subStatus` | `0xc000006d` / **`0xc000006a`** | Fallo de inicio de sesión: **contraseña incorrecta** de un usuario que existe |

El `subStatus` distingue situaciones muy distintas con el mismo evento:

| `subStatus` | Significado | Qué sugiere |
|---|---|---|
| `0xc000006a` | Contraseña incorrecta | Despiste del usuario o ataque contra una cuenta concreta |
| `0xc0000064` | El usuario no existe | Alguien probando nombres de usuario: muy sospechoso |
| `0xc0000234` | Cuenta bloqueada | Siguen intentándolo después del bloqueo |
| `0xc0000072` | Cuenta deshabilitada | Intento de usar una cuenta dada de baja |

En este caso, contraseña incorrecta, inicio interactivo y origen local indican que alguien delante de PC-ANTONIO se equivocó de contraseña varias veces. Un ataque por la red mostraría un `logonType` 3 o 10 y otra IP de origen.

Por último, desbloqueé la cuenta como lo haría el soporte:

```powershell
Search-ADAccount -LockedOut | Select-Object Name
Unlock-ADAccount antonio.garcia
```

## 8. Hallazgo: los fallos de Kerberos no se auditan

Esperaba ver también el evento **4771** (fallo de autenticación Kerberos) en `DC01`, pero no apareció. La configuración de auditoría lo explica:

![auditpol: Kerberos y validación de credenciales solo con Aciertos](auditpol-kerberos.png)

| Subcategoría | Configuración | Qué no se registra |
|---|---|---|
| Servicio de autenticación Kerberos | Solo aciertos | Fallos de contraseña en el dominio (4771) |
| Validación de credenciales | Solo aciertos | Fallos de validación (4776) |

Es un **hueco de visibilidad**: si un atacante prueba contraseñas desde un equipo que el SIEM no vigila, no se verían los fallos, solo el bloqueo final. Y con *password spraying* (una contraseña contra muchas cuentas) no se llega a bloquear ninguna, así que no se vería nada.

**Mejora pendiente:** crear una GPO `EQ-DC-Auditoria`, vinculada a la OU *Domain Controllers*, que active *Aciertos y errores* en estas dos subcategorías, sin modificar la *Default Domain Controllers Policy*.

## 9. Lecciones aprendidas

- Las GPO tienen dos mitades: la de equipo se vincula donde están los equipos y la de usuario, donde están los usuarios.
- La política de contraseñas y bloqueo de las cuentas del dominio solo funciona a nivel de dominio.
- Las GPO se heredan: una vinculada a una OU llega a todas las que contiene.
- `gpresult /r` es la herramienta para saber qué directivas recibe un usuario o equipo y por qué alguna no le llega.
- Editar GPO requiere permisos concretos, y los cambios de grupo no se aplican hasta volver a iniciar sesión.
- En un bloqueo de cuenta, el SIEM tiene que reunir eventos de varios equipos para contar la historia completa.
- El `subStatus` de un 4625 dice mucho más que el evento por sí solo.
- La configuración de auditoría por defecto deja fuera eventos importantes: hay que comprobar qué se registra antes de confiar en el SIEM.
