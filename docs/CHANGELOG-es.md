[English](https://github.com/wui-js/wuijs-views-lib/blob/main/docs/CHANGELOG-en.md) |
[Español](https://github.com/wui-js/wuijs-views-lib/blob/main/docs/CHANGELOG-es.md)
---

# Registro de Cambios

## [v0.2.0] - 2026-12-04

Características:

1. Se actualizó versión clase WUIViewProgress a `0.2`.
	- La propiedad `formFieldStyle` pasa a `"box"` y `"line"` (por defecto `"box"`), como el `fieldStyle` de `WUIForm` `0.17`: se eliminaron `fill`, `roundfill`, `border` y `roundborder`. La forma de los campos la define el tema con variables CSS.
2. Se actualizó versión clase WUIViewDatalist a `0.2`.
	- Se agregó la propiedad `listClass`, antes de `listColumns`: clases CSS adicionales del elemento de la lista (`WUIList`). La vista crea ese elemento, así que el consumidor no puede asignarle clases en el HTML.
	- La propiedad `formFieldStyle` pasa a `"box"` y `"line"` (por defecto `"box"`), como el `fieldStyle` de `WUIForm` `0.17`: se eliminaron `fill`, `roundfill`, `border` y `roundborder`.
	- Se renombró la propiedad `formFieldMode` a `formFieldLayout`, que se entrega como `fieldLayout` a `WUIForm` `0.17`. Se agregó un alias de compatibilidad con la versión `0.1` para el nombre anterior, incluido el del constructor.
	- Se actualizó la dependencia `WUIForm` a `0.17`.
	- La propiedad `modalPriority` pasa a tener `false` por defecto (antes `true`), de modo que el modal de filtros se apila sobre el último modal abierto en vez de abrirse con prioridad.
	- Los botones filtrar, agregar y eliminar de la cabecera pasan a ser una botonera `WUIButtonbar` `0.1` (`fieldset.options > .wui-buttonbar`) en lugar de tres `WUIButton`. El botón agregar de la botonera se oculta cuando la lista está vacía, y el mensaje de lista vacía lleva su propio `WUIButton` agregar (`addButtonText`, `addButtonTextData`), visible sólo con `addable`. El botón agregar ya no lleva texto en la cabecera.
	- Se eliminó la propiedad `removeButtonOutlined`. El ícono del botón eliminar toma el color de la nueva variable CSS `--wuiview-datalist-header-remove-textcolor` (`--wui-button-danger-bgcolor-out` por defecto).
	- Los botones de paginación (anterior y siguiente) pasan a ser una botonera `WUIButtonbar` `0.1` (`fieldset.paging > .wui-buttonbar`) en lugar de dos `WUIButton`. Se agregó la dependencia `WUIButtonbar` `0.1`. El clic y el doble clic (primera y última página) se conservan, Se renombró la propiedad `formHeaderJoinButton` a `buttonbarJoin` y se agregó `buttonbarFlat`, antes de ella. La botonera recibe `buttonbarFlat` como `flat` y `buttonbarJoin` como `join`.
	- El campo de búsqueda usa la clase `righticon` de `WUIForm` `0.17` (antes `icon-right`).
2. Se actualizaron las dependencias `WUIButton` a `0.18` y `WUIModal` a `0.15` en las clases WUIViewMessage, WUIViewProgress y WUIViewDatalist.

## [v0.1.0] - 2026-11-07

Características:

1. Versión inicial con las clases `WUIViewMessage` `0.1`, `WUIViewProgress` `0.1` y `WUIViewDatalist` `0.1`.
