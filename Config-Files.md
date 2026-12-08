# Config Files

`ConfigFile<T>` (in `net.riotzero.zero_config.api`) stores a config object as JSON. It works on both client and server.

## Creating

```java
public static final ConfigFile<MyConfig> CONFIG = ConfigFile.create("mymod", MyConfig.class);
```

- The file is `config/<id>.json`.
- Each id can only be registered once; a second `create` with the same id throws.
- The file is loaded immediately, then written back so new options appear in it.

## Methods

| Method | Does |
| --- | --- |
| `get()` | The live config object. Read options from it |
| `save()` | Writes the current values and runs save listeners |
| `load()` | Re-reads the file |
| `reset()` | Restores all defaults and saves |
| `createDefault()` | A fresh object holding the defaults |
| `onSave(listener)` | Runs after every save, e.g. to apply new values |
| `getId()`, `getPath()`, `getType()` | Info about the file |
| `ConfigFile.byId(id)` | Finds a registered config |

The config screen calls `save()` when the player presses **Save & Quit**.

## Changing values in code

```java
MyMod.CONFIG.get().maxCount = 32;
MyMod.CONFIG.save();
```

## Reacting to changes

```java
MyMod.CONFIG.onSave(cfg -> MyRenderer.setOpacity(cfg.opacity));
```

## What happens when...

| Situation | Result |
| --- | --- |
| The file doesn't exist | Created with defaults |
| An option is missing from the file | Keeps its default |
| The file has an unknown key | Ignored, and removed on the next save |
| A number is outside its `@Range` | Clamped into the range on load |
| The file is broken JSON | Renamed to `<id>.json.broken`, defaults are used, and the error is logged |

## Format

Files are pretty-printed JSON written with Gson. Enums are stored by name, colors as plain integers.

```json
{
  "enabled": true,
  "maxCount": 16,
  "mode": "BALANCED",
  "network": {
    "port": 25565
  }
}
```
