<a name="Top"></a>
<details>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Usage](#usage)
  - [AceGUI-3.0](#acegui-30)
  - [AceConfigDialog-3.0](#aceconfigdialog-30)

</p></details>

## [Overview][Top]

The `SFX-Header` widget adds a header with left-aligned text and a vertically-centered border. The alignment of the text and the visibility of the border can be adjusted.

<!--#### Example

![SFX-Header](img/sfx-header.png)-->

## [Usage][Top]

The `SFX-Header` widget can be used as a standard [AceGUI-3.0] widget or can be referenced in an [AceConfig-3.0] options table.

### [AceGUI-3.0][Top]

To use this widget with [AceGUI-3.0], reference it as you would any other widget.

#### Example

```lua
local header = AceGUI:Create("SFX-Header")
header:SetText("Header Text")
frame:AddChild(header)
```

> _Reference: [AceGUI-3.0 Tutorial](https://www.curseforge.com/wow/addons/ace3/pages/ace-gui-3-0-tutorial "AceGUI-3.0 Tutorial")_

#### Methods

The `SFX-Header` widget supports the following widget methods.

| Method | Parameter | Default | Description |
| :----- | :--: | :------ | :---------- |
| `:SetCenter` | _boolean_ | `nil` | Sets the text alignment. <sup>[[1]](#notes "See the notes.")</sup> |
| `:SetDisabled` | _boolean_ | `nil` | Sets the disabled state. <sup>[[2]](#notes "See the notes.")</sup> |
| `:SetText` | _string_ | `""` | Sets the header text. <sup>[[3]](#notes "See the notes.")</sup> |

#### Notes

> [!NOTE]
> 1. To center the text, pass `true` to the `SetCenter` method.


> [!NOTE]
> 2. When disabled, the border will be hidden.


> [!NOTE]
> 3. If the text is set to an empty string (`""`), the border will span the entire widget if enabled.

### [AceConfigDialog-3.0][Top]

To use this widget with [AceConfigDialog-3.0], pass `"SFX-Header"` to the `dialogControl` field of a control entry in your options table and specify the `type` as `"header"`.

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
         dialogControl = "SFX-Header",
      },
   },
}
```

> _Reference: [AceConfig-3.0 Options Tables](https://www.curseforge.com/wow/addons/ace3/pages/ace-config-3-0-options-tables "AceConfig-3.0 Options Tables")_

#### Fields

The `SFX-Header` widget supports the standard `header` control fields.

| Field | Type | Value | Description |
| :---- | :--: | :---- | :---------- |
| `dialogControl` | _string_ | `"SFX-Header"` | Sets the widget type. This must be set to `"SFX-Header"`. |
| `disabled` | _boolean_ | `nil` | Optional. Sets the disabled state. <sup>[[1]](#notes-1 "See the notes.")</sup> |
| `name` | _string_ | `"Header Text"` | The header text. <sup>[[2]](#notes-1 "See the notes.")</sup> <sup>[[3]](#notes-1 "See the notes.")</sup> |
| `type` | _string_ | `"input"` | Sets the control type. This must be set to `"header"`. |

#### Notes

1. When disabled, the border will be hidden.
2. To center the header's text, add three consecutive greater-than symbols (`>>>`) to the `name` string. Note that all occurrences of this pattern will be removed.
3. If the text is set to an empty string (`""`), the border will span the entire widget if enabled.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[AceConfig-3.0]: https://www.curseforge.com/wow/addons/ace3/pages/api/ace-config-3-0 (AceConfig-3.0)
[AceConfigDialog-3.0]: https://www.curseforge.com/wow/addons/ace3/pages/api/ace-config-dialog-3-0 (AceConfigDialog-3.0)
[AceGUI-3.0]: https://www.curseforge.com/wow/addons/ace3/pages/api/ace-gui-3-0 (AceGUI-3.0)
