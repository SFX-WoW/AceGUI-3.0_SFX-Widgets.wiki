<details>
<summary><strong>Contents</strong></summary><p>

- [Overview](#Overview "Overview")
- [Usage](#Usage "Usage")
  - [AceGUI-3.0](#AceGUI-30 "AceGUI-3.0")
  - [AceConfigDialog-3.0](#AceConfigDialog-30 "AceConfigDialog-3.0")

</p></details>

## [Overview][Top]

The `SFX-Info-URL` widget adds a two-column row that can be used to display simple, table-like data with selectable text on the right. Each instance of the widget produces a single row.

<!--#### Example

![SFX-Info-URL](img/sfx-info-url.png)-->

## [Usage][Top]

The `SFX-Info-URL` widget can be used as a standard [AceGUI-3.0] widget or can be referenced in an [AceConfig-3.0] options table.

### [AceGUI-3.0][Top]

To use this widget with [AceGUI-3.0], reference it as you would any other widget.

#### Example

```lua
local row = AceGUI:Create("SFX-Info-URL")
row:SetLabel("Left Text")
row:SetText("Right Text")
frame:AddChild(row)
```

> _Reference: [AceGUI-3.0 Tutorial](https://www.curseforge.com/wow/addons/ace3/pages/ace-gui-3-0-tutorial "AceGUI-3.0 Tutorial")_

#### Methods

The `SFX-Info-URL` widget supports the following widget methods.

| Method | Return | Default | Description |
| :----- | :--: | :------ | :---------- |
| `:GetText` | _string_ | `""` | Returns the right text. |

| Method | Parameter | Default | Description |
| :----- | :--: | :------ | :---------- |
| `:SetColon` | _string_ | `":"` | Sets the column separator. <sup>[[1]](#Notes "See the notes.")</sup> |
| `:SetDisabled` | _boolean_ | `nil` | Sets the disabled state. <sup>[[2]](#Notes "See the notes.")</sup> |
| `:SetLabel` | _string_ | `""` | Sets the left text. |
| `:SetText` | _string_ | `""` | Sets the right text. |

#### Notes

1. The column separator's width is limited to a single character.
2. When enabled, the right text will be selectable and colored blue. When disabled, the widget functions the same as [`SFX-Info`](SFX-Info "SFX-Info Reference").
3. This widget handles its own tooltip.

### [AceConfigDialog-3.0][Top]

To use this widget with [AceConfigDialog-3.0], you'll need to pass `"SFX-Info-URL"` to the `dialogControl` field of a control entry in your options table and specify the `type` as `"input"`.

```lua
-- Get Function
local function getFunc(Info)
   return Info.arg
end

-- Set Function
local function setFunc() end

-- Options Table
local Options = {
   type = "group",
   name = "Options",
   args = {
      Row1 = {
         type = "input",
         name = "Left Text",
         --desc = "Tooltip",
         arg = "Right Text",
         get = getFunc,
         set = setFunc,
         order = 1,
         disabled = true,
         dialogControl = "SFX-Info-URL",
      },
   },
}
```

> _Reference: [AceConfig-3.0 Options Tables](https://www.curseforge.com/wow/addons/ace3/pages/ace-config-3-0-options-tables "AceConfig-3.0 Options Tables")_

#### Fields

The `SFX-Info-URL` widget supports the standard `input` fields.

| Field | Type | Value | Description |
| :---- | :--: | :---- | :---------- |
| `arg` | _variable_ | `-` | Optional. See the notes for details. |
| `desc` | _string_ | `"Tooltip"` | Optional. The text that appears in the body of the tooltip, if enabled. |
| `dialogControl` | _string_ | `"SFX-Info"` | Sets the widget type. This must be set to `"SFX-Info-URL"`. |
| `disabled` | _boolean_ | `nil` | Optional. Sets the disabled state. <sup>[[1]](#Notes-1 "See the notes.")</sup> |
| `get` | _function_ | `getFunc` | A function reference for getting the right text. <sup>[[2]](#Notes-1 "See the notes.")</sup> |
| `name` | _string_ | `"Left Text"` | The text that appears on the left. |
| `set` | _function_ | `setFunc` | A function reference for setting the right text. <sup>[[3]](#Notes-1 "See the notes.")</sup> |
| `type` | _string_ | `"input"` | Sets the control type. This must be set to `"input"`. |

#### Notes

1. When enabled, the widget will display a tooltip. Disabling the widget disables the tooltip.
2. In order for the right text to be set properly, a function must be assigned to the `get` field. This can be a custom function that returns the text or it can just be a simple, reusable function that returns the value of `arg`, which can be assigned the value of the right text.
3. The `set` field is generally used with a function that saves user input. Since this widget doeesn't support user input, its recommended to assign a no-op function to this field, if only to prevent an error.

[Links]: #

[Top]: #Top (Top of the Page)

[AceConfig-3.0]: https://www.curseforge.com/wow/addons/ace3/pages/api/ace-config-3-0 (AceConfig-3.0)
[AceConfigDialog-3.0]: https://www.curseforge.com/wow/addons/ace3/pages/api/ace-config-dialog-3-0 (AceConfigDialog-3.0)
[AceGUI-3.0]: https://www.curseforge.com/wow/addons/ace3/pages/api/ace-gui-3-0 (AceGUI-3.0)
