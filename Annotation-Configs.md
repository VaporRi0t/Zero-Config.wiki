# Annotation Configs

Write a class, register it with `ConfigFile.create`, and `AutoConfigScreen.create(file, parent)` builds the screen from its fields.

![Generated screen with a nested group](https://raw.githubusercontent.com/VaporRi0t/zero-config/main/docs/images/annotations-nested.png)

## Rules for the class

- It needs a **no-argument constructor** (the default one is fine).
- Every non-static, non-final, non-transient field is an option, in declaration order (superclass fields first).
- Field initializers are the defaults used by the Reset button.

## Supported field types

| Type | Widget |
| --- | --- |
| `boolean` / `Boolean` | Yes/No toggle |
| `int`, `long`, `float`, `double` (and boxed) | Number field, or slider with `@Slider` |
| `int` with `@ColorPicker` | Hex color field with preview |
| `String` | Text field |
| Any `enum` | Button that cycles through the values |
| Object with `@Collapsible` | Collapsible group of its own fields |

Other types (lists, maps, ...) are skipped with a warning in the log. Mark them `@Exclude` to hide the warning; they are still saved to the file.

## Annotations

All are in `net.riotzero.zero_config.api.annotation`.

| Annotation | Effect |
| --- | --- |
| `@Category("name")` | Puts the option in a tab. Default: `general` |
| `@Tooltip("text", ...)` | Tooltip lines. Each line is a translation key or literal text. Empty uses `config.<id>.option.<path>.tooltip` |
| `@Range(min = ..., max = ...)` | Limits a number. Out-of-range input shows an error; values in the file are clamped on load |
| `@Slider` | Shows a number as a slider. Needs `@Range` |
| `@ColorPicker(alpha = false)` | Shows an `int` as `#RRGGBB` (or `#AARRGGBB` with `alpha = true`) |
| `@RequiresRestart` | Tells the player to restart after saving a changed value |
| `@Collapsible(startExpanded = false)` | Shows a nested object as a group |
| `@Exclude` | Hidden from the screen, still saved |

## Full example

```java
public class MyConfig {
    @Tooltip("Turns the whole feature on or off.")
    public boolean enabled = true;

    @Range(min = 1, max = 64)
    public int maxCount = 16;

    @Slider @Range(min = 0, max = 1)
    public double volume = 0.75;

    public String greeting = "Hello!";

    public Mode mode = Mode.BALANCED;

    @Category("visuals") @ColorPicker
    public int highlightColor = 0x55FFAA;

    @Category("visuals") @Slider @Range(min = 0, max = 100)
    public int opacity = 80;

    @Category("advanced") @RequiresRestart
    public boolean experimentalRenderer = false;

    @Category("advanced") @Collapsible
    public Network network = new Network();

    @Exclude
    public int fileVersion = 1;

    public enum Mode { FAST, BALANCED, QUALITY }

    public static class Network {
        @Range(min = 1, max = 65535)
        public int port = 25565;

        @Range(min = 0.5, max = 60)
        public float timeoutSeconds = 10f;

        public boolean retry = true;
    }
}
```

Sliders round decimals to two places; integer sliders snap to whole numbers.

## Names

Without translations, names come from the field name: `maxCount`, `max_count` and `MAX_COUNT` all become "Max Count". See [[Translations]] to set your own.
