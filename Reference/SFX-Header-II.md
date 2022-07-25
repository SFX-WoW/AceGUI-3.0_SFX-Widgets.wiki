<details>
<summary><strong>Contents</strong></summary><p>

- [Overview](#Overview "Overview")
- [Usage](#Usage "Usage")
  - [AceGUI-3.0](#AceGUI-30 "AceGUI-3.0")
  - [AceConfigDialog-3.0](#AceConfigDialog-30 "AceConfigDialog-3.0")

</p></details>

## [Overview][Top]

The `SFX-Header-II` widget adds a header with left-aligned text and a border beneath the text. The alignment of the text and the visibility of the border can be adjusted.

<!--#### Example

![SFX-Header-II](img/SFX-Header-II.png)-->

## [Usage][Top]

The `SFX-Header-II` widget can be used as a standard [AceGUI-3.0] widget or can be referenced in an [AceConfig-3.0] options table.

### [AceGUI-3.0][Top]

To use this widget with [AceGUI-3.0], reference it as you would any other widget.

#### Example

```lua
local header = AceGUI:Create("SFX-Header-II")
header:SetText("Header Text")
frame:AddChild(header)
```

> _Reference: [AceGUI-3.0 Tutorial](https://www.curseforge.com/wow/addons/ace3/pages/ace-gui-3-0-tutorial "AceGUI-3.0 Tutorial")_

#### Methods

The `SFX-Header-II` widget supports the following widget methods.

| Method | Parameter | Default | Description |
| :----- | :--: | :------ | :---------- |
| `:SetCenter` | _boolean_ | `nil` | Sets the text alignment. <sup>[[1]](#Notes "See the notes.")</sup> |
| `:SetDisabled` | _boolean_ | `nil` | Sets the disabled state. <sup>[[2]](#Notes "See the notes.")</sup> |
| `:SetText` | _string_ | `""` | Sets the header text. <sup>[[3]](#Notes "See the notes.")</sup> |

#### Notes

1. To center the text, pass `true` to the `SetCenter` method.
2. When disabled, the border will be hidden.
3. If the text is set to an empty string (`""`), the border will span the entire widget if enabled.

### [AceConfigDialog-3.0][Top]

To use this widget with [AceConfigDialog-3.0], pass `"SFX-Header-II"` to the `dialogControl` field of a control entry in your options table and specify the `type` as `"header"`.

#### Example

```lua
-- Options Table
local Options = {
   type = "group",
   name = "Options",
   args = {
      Header = {
         type = "header",
         name = "Header Text",
         -- disabled = true,
         dialogControl = "SFX-Header-II",
      },
   },
}
```

> _Reference: [AceConfig-3.0 Options Tables](https://www.curseforge.com/wow/addons/ace3/pages/ace-config-3-0-options-tables "AceConfig-3.0 Options Tables")_

#### Fields

The `SFX-Header-II` widget supports the standard `header` control fields.

| Field | Type | Value | Description |
| :---- | :--: | :---- | :---------- |
| `dialogControl` | _string_ | `"SFX-Header-II"` | Sets the widget type. This must be set to `"SFX-Header-II"`. |
| `disabled` | _boolean_ | `nil` | Optional. Sets the disabled state. <sup>[[1]](#Notes-1 "See the notes.")</sup> |
| `name` | _string_ | `"Header Text"` | The header text. <sup>[[2]](#Notes-1 "See the notes.")</sup> <sup>[[3]](#Notes-1 "See the notes.")</sup> |
| `type` | _string_ | `"input"` | Sets the control type. This must be set to `"header"`. |

#### Notes

1. When disabled, the border will be hidden.
2. To center the header's text, add three consecutive greater-than symbols (`>>>`) to the `name` string. Note that all occurrences of this pattern will be removed.
3. If the text is set to an empty string (`""`), the border will span the entire widget if enabled.

[Links]: #

[Top]: #Top (Top of the Page)

[AceConfig-3.0]: https://www.curseforge.com/wow/addons/ace3/pages/api/ace-config-3-0 (AceConfig-3.0)
[AceConfigDialog-3.0]: https://www.curseforge.com/wow/addons/ace3/pages/api/ace-config-dialog-3-0 (AceConfigDialog-3.0)
[AceGUI-3.0]: https://www.curseforge.com/wow/addons/ace3/pages/api/ace-gui-3-0 (AceGUI-3.0)
