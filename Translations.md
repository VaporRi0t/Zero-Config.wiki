# Translations

Annotation configs look up these keys in your mod's lang file (`assets/<modid>/lang/en_us.json`). Any key that is missing falls back to a name made from the field or id.

| Key | Used for |
| --- | --- |
| `config.<id>.title` | Screen title |
| `config.<id>.category.<category>` | Tab name (`general` for options without `@Category`) |
| `config.<id>.option.<field>` | Option name |
| `config.<id>.option.<outer>.<inner>` | Option inside a `@Collapsible` group |
| `config.<id>.option.<field>.tooltip` | Tooltip, when `@Tooltip` has no text |
| `config.<id>.enum.<enumname>.<constant>` | Enum value; both lower case |

`<id>` is the id given to `ConfigFile.create`.

## Example

For `ConfigFile.create("mymod", MyConfig.class)`:

```json
{
  "config.mymod.title": "My Mod Settings",
  "config.mymod.category.general": "General",
  "config.mymod.category.visuals": "Visuals",
  "config.mymod.option.maxCount": "Maximum count",
  "config.mymod.option.maxCount.tooltip": "How many things at most (1-64).",
  "config.mymod.option.network.port": "Server port",
  "config.mymod.enum.mode.balanced": "Balanced (default)"
}
```

`@Tooltip` lines can also be keys: `@Tooltip("config.mymod.option.maxCount.help")`.

## Builder screens

With the builder you pass `Component`s yourself, so use `Component.translatable("your.key")` wherever you want translations.

## Zero Config's own text

Buttons and messages use keys under `zero_config.*` (`zero_config.save`, `zero_config.reset`, `zero_config.error.too_small`, ...). Resource packs or other mods can override them.
