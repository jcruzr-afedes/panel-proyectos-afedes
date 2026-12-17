# Horarios del personal

Cuadrante semanal del personal de AFEDES. Sustituye al Excel `horario_de_2026.xlsx`.

- **Dirección:** https://jcruzr-afedes.github.io/panel-proyectos-afedes/horarios/
- **Inicio de sesión:** cuenta de Microsoft 365 de AFEDES. Usa el mismo registro de aplicación de Entra ID que el Panel de proyectos.
- **Datos:** lista `HorariosAFEDES` del sitio de la intranet de SharePoint. En este repositorio no hay ningún dato del personal.

## Cómo se guardan los datos

La lista tiene dos columnas: `Title` y `DatosJSON` (varias líneas de texto, texto sin formato).

| Title | Contenido |
|---|---|
| `config` | Personal, actividades, ubicaciones, vehículos y personas que editan |
| `semana-AAAA-MM-DD` | Una por semana (la fecha es el lunes): notas, disponibilidad de ubicaciones y tramos |

Antes de guardar, la app lee siempre lo último que hay en SharePoint y aplica solo el cambio. Así no se pisan los cambios cuando dos personas trabajan a la vez.

## Permisos

Quién puede editar lo decide **SharePoint**, en los permisos de la lista `HorariosAFEDES`:

- **Editar:** las personas que preparan los horarios.
- **Leer:** el resto del personal.

Si alguien con permiso de lectura intenta guardar, SharePoint lo rechaza y la app pasa a modo consulta.

En **Ajustes → Personas que editan** se indican los correos que verán los botones de edición, para que el resto entre directamente en modo consulta. Esa lista solo cambia lo que se ve en pantalla; el permiso real sigue estando en SharePoint.

## Puesta en marcha (una sola vez)

1. **Crear la lista en SharePoint.** En el sitio de la intranet, crea una lista en blanco llamada `HorariosAFEDES` y añade la columna `DatosJSON` de tipo *Varias líneas de texto*, con *texto sin formato*.
2. **Dar los permisos.** En la configuración de la lista, entra en *Permisos de esta lista* y pulsa *Dejar de heredar permisos*. Después:
   - Da **Editar** al grupo o a las personas que preparan los horarios.
   - Da **Leer** al resto del personal.
   - Quita cualquier otro grupo que tenga Editar o Control total y no deba tenerlo.
3. **Autorizar la dirección en Entra ID.** En el registro de aplicación que usa el panel (Id. de cliente `008f25be-…`), entra en *Autenticación → Aplicación de página única* y añade el URI de redirección `https://jcruzr-afedes.github.io/panel-proyectos-afedes/horarios/`.
4. **Cargar los datos iniciales.** Abre la app con una cuenta que pueda editar y entra en *Ajustes → Copias de seguridad → Cargar copia*. Elige el archivo de copia inicial.
