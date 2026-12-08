# Builder API

Use the builder when you want full control: values stored somewhere other than a `ConfigFile`, custom ordering, text blocks, or validation rules.

![Builder screen with color field and group](https://raw.githubusercontent.com/VaporRi0t/zero-config/main/docs/images/colors-and-groups.png)

## Basic screen

```java
public static Screen createScreen(Screen parent) {
    ConfigBuilder builder = ConfigBuilder.create()
            .setParentScreen(parent)
            .setTitle(Component.literal("My Mod"))
            .setSavingRunnable(MyMod::saveConfig); // runs once, after all save consumers

    ConfigEntryBuilder entries = builder.entryBuilder();
    ConfigCategory general = builder.getOrCreateCategory(Component.literal("General"));

    general.addEntry(entries.startBooleanToggle(Component.literal("Enabled"), settings.enabled)
            .setDefaultValue(true)
            .setTooltip(Component.literal("Turns the feature on or off"))
            .setSaveConsumer(v -> settings.enabled = v)
            .build());

    general.addEntry(entries.startIntSlider(Component.literal("Count"), settings.count, 0, 10)
            .setDefaultValue(5)
            .setSaveConsumer(v -> settings.count = v)
            .build());

    return builder.build();
}
```

## ConfigBuilder

| Method | Does |
| --- | --- |
| `create()` | Starts a builder |
| `setParentScreen(screen)` | Screen to return to when closed |
| `setTitle(component)` | Title at the top |
| `setSavingRunnable(runnable)` | Runs after all entries are saved |
| `getOrCreateCategory(name)` | A tab; same name returns the same tab |
| `entryBuilder()` | Starts entry builders |
| `build()` | The finished `Screen` (needs at least one category) |

One category shows no tab bar. Categories appear in the order you create them.

## Options every value entry has

| Method | Does |
| --- | --- |
| `setDefaultValue(value)` or `(supplier)` | Enables the Reset button |
| `setSaveConsumer(v -> ...)` | Receives the value when the player saves |
| `setErrorSupplier(v -> Optional<Component>)` | Return an error to block saving |
| `setTooltip(Component...)` | Tooltip lines shown when hovering the label |
| `requireRestart()` | Shows a restart notice after saving a changed value |
| `build()` | Creates the entry |

## Validation example

```java
entries.startStrField(Component.literal("Name"), settings.name)
        .setDefaultValue("Steve")
        .setErrorSupplier(v -> v.isBlank()
                ? Optional.of(Component.literal("Name cannot be empty"))
                : Optional.empty())
        .setSaveConsumer(v -> settings.name = v)
        .build();
```

While any entry has an error, its label and tab turn red and **Save & Quit** is disabled, with the error as its tooltip.

## Groups and text

```java
general.addEntry(entries.startTextDescription(Component.literal("These options affect rendering."))
        .setColor(0xFFAAAAAA)
        .build());

general.addEntry(entries.startSubCategory(Component.literal("Advanced"))
        .add(entries.startBooleanToggle(Component.literal("Debug"), settings.debug)
                .setDefaultValue(false)
                .setSaveConsumer(v -> settings.debug = v)
                .build())
        .setExpanded(false)
        .build());
```

Groups can contain groups. See [[Entry Types]] for every widget.
