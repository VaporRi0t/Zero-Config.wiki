# Entry Types

All are started from `ConfigEntryBuilder` (`builder.entryBuilder()`).

| Method | Value | Widget | Extra options |
| --- | --- | --- | --- |
| `startBooleanToggle(name, value)` | `Boolean` | Yes/No button | `setYesNoTextSupplier(b -> Component)` |
| `startStrField(name, value)` | `String` | Text box | |
| `startIntField(name, value)` | `Integer` | Number box | `setMin`, `setMax` |
| `startLongField(name, value)` | `Long` | Number box | `setMin`, `setMax` |
| `startFloatField(name, value)` | `Float` | Number box | `setMin`, `setMax` |
| `startDoubleField(name, value)` | `Double` | Number box | `setMin`, `setMax` |
| `startIntSlider(name, value, min, max)` | `Integer` | Slider | `setTextGetter(v -> Component)` |
| `startLongSlider(name, value, min, max)` | `Long` | Slider | `setTextGetter` |
| `startFloatSlider(name, value, min, max)` | `Float` | Slider, 2 decimals | `setTextGetter` |
| `startDoubleSlider(name, value, min, max)` | `Double` | Slider, 2 decimals | `setTextGetter` |
| `startEnumSelector(name, EnumClass.class, value)` | enum | Cycling button | `setNameProvider(v -> Component)` |
| `startSelector(name, List.of(...), value)` | any | Cycling button | `setNameProvider` |
| `startColorField(name, 0xRRGGBB)` | `Integer` | Hex box + swatch | `setAlphaMode(true)` for `#AARRGGBB` |
| `startTextDescription(text)` | none | Wrapped text | `setColor(0xAARRGGBB)` |
| `startSubCategory(name)` | none | Collapsible group | `add`, `addAll`, `setExpanded` |

## Notes

- **Number fields:** text that isn't a number shows "Invalid value" and blocks saving. `setMin`/`setMax` show "Must be at least/most ...".
- **Color fields:** accept `#RRGGBB`, `RRGGBB` or `0xRRGGBB`.
- **Sliders:** the default text is the value; use `setTextGetter` to add units, e.g. `v -> Component.literal(v + "%")`.
- **Enums:** by default the constant's name is shown as-is (`FAST`). Use `setNameProvider` for nicer text. Annotation configs prettify it automatically.
- **Changed values** are shown in *italics* until saved.

![Color picker and slider](https://raw.githubusercontent.com/VaporRi0t/zero-config/main/docs/images/annotations-visuals.png)
