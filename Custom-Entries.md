# Custom Entries

Need a widget Zero Config doesn't have? Extend one of the entry classes in `net.riotzero.zero_config.api.client.entry` and add it with `category.addEntry(...)`.

## A value entry

`ValueEntry<T>` draws the label, places your widget, adds a Reset button, handles tooltips, errors and saving. You provide the widget and keep it in sync.

```java
public class PercentEntry extends ValueEntry<Integer> {
    private final Button button;

    public PercentEntry(Component name, int value) {
        super(name, value);
        this.button = Button.builder(text(value), b -> {
            this.value = (this.value + 10) % 110;   // change the value
            b.setMessage(text(this.value));
        }).size(WIDGET_WIDTH, 20).build();
    }

    private static Component text(int v) {
        return Component.literal(v + "%");
    }

    @Override
    protected AbstractWidget getWidget() {
        return button;
    }

    @Override
    protected void syncWidget() {               // called after Reset
        button.setMessage(text(value));
    }
}
```

Use it like any other entry:

```java
PercentEntry entry = new PercentEntry(Component.literal("Chance"), settings.chance);
entry.setDefaultValue(() -> 50);
entry.setSaveConsumer(v -> settings.chance = v);
category.addEntry(entry);
```

Useful hooks in `ValueEntry`:

| Method | Use |
| --- | --- |
| `getExtraWidth()` / `extractExtra(...)` | Reserve and draw space right of the widget (the color swatch uses this) |
| `getError()` | Add your own error checks |
| `isEdited()` | Customise "changed" detection |

## A row without a value

Extend `ConfigListEntry` for headers, images or buttons. Implement `getName()`, `children()` and `extractContent(...)`; override `getItemHeight(rowWidth)` for taller rows.
