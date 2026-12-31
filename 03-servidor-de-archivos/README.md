# Servidor de archivos: carpetas por departamento, permisos NTFS y unidad de red automática

> **Práctica en laboratorio propio.** Sobre el dominio `empresa.local` de los laboratorios [01](../01-active-directory-dns-dhcp) y [02](../02-directivas-de-grupo), monté un servidor de archivos con una carpeta por departamento, permisos asignados con el modelo AGDLP, carpetas ocultas a quien no tiene acceso y una unidad de red que aparece sola al iniciar sesión. Las capturas son reales de mi laboratorio.

| Campo | Valor |
|---|---|
| **Servidor** | `DC01`, Windows Server 2025, con un disco de datos `E:` |
| **Cliente** | `PC-ANTONIO` (Windows 11 Enterprise, unido al dominio) |
| **Usuarios de prueba** | `lucia.gaitan` (Almacén) y `antonio.garcia` (Administración) |
| **Herramientas** | Explorador de Windows, `icacls`, `New-SmbShare`, Administración de directivas de grupo |
| **Conceptos** | Permisos de recurso compartido y NTFS, AGDLP, herencia, enumeración basada en el acceso (ABE), asignación de unidades por GPO, acceso efectivo |

---

## 1. Objetivo

Dar a cada departamento un espacio en el servidor donde solo entren sus miembros, más una carpeta común para todos, con un caso realista: Administración necesita **leer** la documentación de Almacén, pero no modificarla. Y que cada usuario encuentre su unidad de red al iniciar sesión, sin configurar nada en su equipo.

## 2. Diseño

### Dos capas de permisos

| Capa | Dónde se configura | Afecta a |
|---|---|---|
| Permisos del recurso compartido | Pestaña *Compartir* | Solo a quien entra por la red |
| Permisos NTFS | Pestaña *Seguridad* | A todos, por la red o en el propio servidor |

Si las dos capas no coinciden, gana la más restrictiva. Seguí la práctica habitual: el recurso compartido abierto a los usuarios del dominio y todo el control en NTFS, que es más detallado. Así los permisos se revisan en un solo sitio.

### AGDLP

Modelo de Microsoft para asignar permisos con grupos:

```
A  ── cuentas de usuario          lucia.gaitan
G  ── grupos globales             GG_Almacen          → quién es: agrupa personas
DL ── grupos de dominio local     DL_Almacen_M        → qué puede hacer: agrupa permisos
P  ── permisos                    Modificar en E:\Empresa\Almacen
```

Los usuarios están en grupos globales por departamento (creados en el laboratorio 01), esos grupos se meten en grupos de dominio local, uno por permiso, y solo los de dominio local reciben permisos en las carpetas. La terminación indica el permiso: `_M`, Modificar; `_L`, Lectura.

| Carpeta | Grupo de dominio local | Contiene | Permiso NTFS |
|---|---|---|---|
| `Administracion` | `DL_Administracion_M` | `GG_Administracion` | Modificar |
| `Almacen` | `DL_Almacen_M` | `GG_Almacen` | Modificar |
| `Almacen` | `DL_Almacen_L` | `GG_Administracion` | Lectura y ejecución |
| `Informatica` | `DL_Informatica_M` | `GG_Informatica` | Modificar |
| `Comun` | `DL_Comun_M` | Los tres grupos globales | Modificar |

La ventaja se ve con el caso de Administración: para que pueda leer Almacén no hubo que tocar la carpeta, solo meter `GG_Administracion` en `DL_Almacen_L`. Y revisando los grupos `DL_` se sabe quién tiene acceso a qué.

![Grupos globales y de dominio local](grupos-agdlp.png)

```powershell
$ou = "OU=Grupos,OU=EMPRESA,DC=empresa,DC=local"
"DL_Administracion_M","DL_Almacen_M","DL_Almacen_L","DL_Informatica_M","DL_Comun_M" | ForEach-Object {
  New-ADGroup -Name $_ -GroupScope DomainLocal -GroupCategory Security -Path $ou
}
Add-ADGroupMember DL_Almacen_L -Members GG_Administracion
# ... y el resto de pertenencias de la tabla
```

## 3. Disco de datos

Añadí a la máquina virtual un segundo disco de 20 GB y lo formateé en NTFS como `E:`. Los datos de los usuarios no se guardan en el disco del sistema: si el disco de datos se llena, el servidor sigue funcionando, y cada disco se puede copiar o ampliar por separado.

![Disco de datos E: separado del sistema](disco-datos.png)

## 4. Carpetas y permisos NTFS

```
E:\Empresa
├── Administracion
├── Almacen
├── Informatica
└── Comun
```

### Problema: los permisos heredados del disco dejaban entrar a todos

Tras dar a cada carpeta su grupo `DL_`, revisé los permisos con `icacls`. Todas las entradas de `E:\Empresa` tenían la marca `(I)`, de **heredado**, y entre ellas estaba `BUILTIN\Usuarios`, heredado del disco:

![icacls con la herencia sin cortar](icacls-herencia-sin-cortar.png)

En `Almacen`, los grupos `DL_` eran correctos, pero cualquier usuario del dominio podía igualmente **leer la carpeta y crear archivos en ella** (`RX`, `AD`, `WD` heredados). Los permisos por departamento no servían de nada.

**Solución:** cortar la herencia en la carpeta raíz, quitar *Usuarios* y dejar a los usuarios del dominio solo la posibilidad de ver el contenido de `E:\Empresa`, sin que ese permiso baje a las subcarpetas:

```powershell
icacls E:\Empresa /inheritance:d                              # cortar la herencia conservando los permisos como propios
icacls E:\Empresa /remove:g "BUILTIN\Usuarios"                 # quitar Usuarios
icacls E:\Empresa /grant "EMPRESA\Usuarios del dominio:(RX)"   # ver el contenido, solo en esta carpeta (sin (OI)(CI))
```

Las subcarpetas no hubo que tocarlas: al heredar de `E:\Empresa`, el permiso de *Usuarios* desapareció de ellas automáticamente.

![icacls con la herencia cortada](icacls-herencia-cortada.png)

Permisos de cada departamento:

```powershell
icacls E:\Empresa\Administracion /grant "EMPRESA\DL_Administracion_M:(OI)(CI)M"
icacls E:\Empresa\Almacen        /grant "EMPRESA\DL_Almacen_M:(OI)(CI)M" "EMPRESA\DL_Almacen_L:(OI)(CI)RX"
icacls E:\Empresa\Informatica    /grant "EMPRESA\DL_Informatica_M:(OI)(CI)M"
icacls E:\Empresa\Comun          /grant "EMPRESA\DL_Comun_M:(OI)(CI)M"
```

`(OI)(CI)` aplica el permiso también a los archivos y subcarpetas que se creen dentro; `M` es Modificar y `RX`, Lectura y ejecución.

## 5. Recurso compartido y enumeración basada en el acceso

Compartí `E:\Empresa` con la **enumeración basada en el acceso (ABE)** activada: cada usuario solo ve las carpetas en las que puede entrar. Sin ABE vería las cuatro y recibiría *"Acceso denegado"* al abrir las que no son suyas.

### Problema: el asistente creó otra carpeta

Creé el recurso con el asistente *Recurso compartido SMB: rápido*, que terminó sin errores. Pero, al probar, Lucía no veía **ninguna** carpeta.

![El asistente informa de que el recurso se creó correctamente](asistente-recurso-compartido.png)

**Diagnóstico:**
1. Comprobé que su sesión tenía los grupos correctos. Los grupos de dominio local aparecen como *Alias*, y le llegan a través de `GG_Almacen`: AGDLP funcionaba.

   ![Grupos en la sesión de Lucía](grupos-lucia.png)

2. Comprobé a qué carpeta apuntaba el recurso compartido:

   ![El recurso compartido apuntaba a E:\Shares\Empresa](ruta-equivocada.png)

**Causa:** al elegir el volumen `E:` en el asistente, en lugar de escribir una ruta personalizada, Windows crea una carpeta nueva con la estructura `E:\Shares\<nombre>`. Lucía estaba entrando en una carpeta vacía.

**Solución:** quité el recurso compartido (sin borrar ninguna carpeta), lo creé de nuevo con la ruta correcta y eliminé la carpeta vacía que había creado el asistente:

```powershell
Remove-SmbShare -Name Empresa -Force
New-SmbShare -Name "Empresa" -Path "E:\Empresa" `
  -FullAccess "EMPRESA\Usuarios del dominio", "BUILTIN\Administradores" `
  -FolderEnumerationMode AccessBased
```

**Lección:** el resultado de un asistente hay que comprobarlo, aunque diga que todo salió bien.

Con la ruta correcta, Lucía ve solo las carpetas de su departamento y la común:

![Lucía solo ve Almacen y Comun](abe-lucia.png)

## 6. Unidad de red automática

Creé la GPO `US-Unidad-Empresa`, vinculada a la OU `Usuarios`, con una preferencia de **asignación de unidades**: `\\DC01\Empresa` como unidad `S:`, con reconexión y la etiqueta `Empresa`.

![Asignación de la unidad S: en la GPO](gpo-unidad-s.png)

Al iniciar sesión, la unidad aparece sola en *Este equipo*:

![Unidad Empresa (S:) en el equipo del usuario](unidad-s.png)

## 7. Comprobación de permisos

Con `antonio.garcia` (Administración), sobre la unidad `S:`:

| Prueba | Resultado | Permiso que lo explica |
|---|---|---|
| Crear un archivo en `Administracion` | ✅ Permitido | `DL_Administracion_M` (Modificar) |
| Ver el archivo que Lucía creó en `Almacen` | ✅ Permitido | `DL_Almacen_L` (Lectura) |
| Crear un archivo en `Almacen` | ❌ Acceso denegado | Solo tiene lectura |

![Antonio crea un archivo en Administracion](archivo-administracion.png)

![Antonio ve el archivo de Almacén pero no puede crear ninguno](acceso-denegado-almacen.png)

La pestaña **Acceso efectivo** del servidor confirma los permisos reales de Antonio en `E:\Empresa\Almacen`, sin necesidad de que lo pruebe el usuario: puede recorrer la carpeta y leer, pero no crear, escribir, eliminar ni cambiar permisos, todo ello limitado por los permisos NTFS.

![Acceso efectivo de antonio.garcia en Almacen](acceso-efectivo.png)

Es la herramienta que usaría en soporte ante un *"no puedo guardar en la carpeta X"*.

## 8. Lecciones aprendidas

- En una carpeta compartida actúan dos capas de permisos y gana la más restrictiva: lo práctico es dejar abierta la de red y controlar todo con NTFS.
- Con AGDLP, los permisos se cambian moviendo grupos, sin tocar las carpetas, y es fácil saber quién tiene acceso a qué.
- Los permisos heredados pueden anular un buen diseño: hay que cortar la herencia en la carpeta raíz y revisar el resultado con `icacls`.
- La enumeración basada en el acceso evita mostrar a cada usuario carpetas que no le corresponden.
- Un asistente que termina "correctamente" puede haber hecho otra cosa: siempre se comprueba el resultado.
- Las unidades de red se reparten con GPO y llegan al iniciar sesión.
- El acceso efectivo responde a *"¿qué puede hacer este usuario aquí?"* sin depender de que el usuario lo pruebe.
