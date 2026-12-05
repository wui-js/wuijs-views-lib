[English](https://github.com/wui-js/wuijs-views-lib/blob/main/docs/CHANGELOG-en.md) |
[Español](https://github.com/wui-js/wuijs-views-lib/blob/main/docs/CHANGELOG-es.md)
---

# Change Log

## [v0.2.0] - 2026-12-04

Features:

1. Updated WUIViewProgress class version to `0.2`.
	- The `formFieldStyle` property now takes `"box"` and `"line"` (default `"box"`), like the `fieldStyle` of `WUIForm` `0.17`: `fill`, `roundfill`, `border` and `roundborder` were removed. The shape of the fields is defined by the theme with CSS variables.
2. Updated WUIViewDatalist class version to `0.2`.
	- Added the `listClass` property, before `listColumns`: additional CSS classes of the list element (`WUIList`). The view creates that element, so the consumer cannot assign classes to it in the HTML.
	- The `formFieldStyle` property now takes `"box"` and `"line"` (default `"box"`), like the `fieldStyle` of `WUIForm` `0.17`: `fill`, `roundfill`, `border` and `roundborder` were removed.
	- Renamed the `formFieldMode` property to `formFieldLayout`, which is passed as `fieldLayout` to `WUIForm` `0.17`. Added a compatibility alias with version `0.1` for the previous name, including the constructor one.
	- The `modalPriority` property now defaults to `false` (previously `true`), so the filter modal stacks above the last open modal instead of opening with priority.
	- The header filter, add and remove buttons are now a `WUIButtonbar` `0.1` button bar (`fieldset.options > .wui-buttonbar`) instead of three `WUIButton` objects. The bar add button is hidden when the list is empty, and the empty list message carries its own add `WUIButton` (`addButtonText`, `addButtonTextData`), visible only with `addable`. The add button no longer has text in the header.
	- Removed the `removeButtonOutlined` property. The remove button icon takes the color of the new CSS variable `--wuiview-datalist-header-remove-textcolor` (`--wui-button-danger-bgcolor-out` by default).
	- The paging buttons (previous and next) become a `WUIButtonbar` `0.1` button bar (`fieldset.paging > .wui-buttonbar`) instead of two `WUIButton` objects. Added the `WUIButtonbar` `0.1` dependency. The click and double click (first and last page) are kept, The `formHeaderJoinButton` property was renamed to `buttonbarJoin` and the `buttonbarFlat` property was added before it. The button bar receives `buttonbarFlat` as `flat` and `buttonbarJoin` as `join`.
	- The search field uses the `righticon` class of `WUIForm` `0.17` (formerly `icon-right`).
3. Updated the `WUIButton` dependency to `0.18` and `WUIModal` to `0.15` in the WUIViewMessage, WUIViewProgress and WUIViewDatalist classes.

## [v0.1.0] - 2026-11-07

Features:

1. Initial version with the `WUIViewMessage` `0.1`, `WUIViewProgress` `0.1` and `WUIViewDatalist` `0.1` classes.
