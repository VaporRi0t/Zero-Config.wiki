# Mod Menu Integration

Zero Config doesn't depend on Mod Menu. Your mod adds the integration itself so players get a config button in the mod list.

## 1. Add Mod Menu at compile time

```groovy
repositories {
    maven { url "https://maven.terraformersmc.com/releases" }
}

dependencies {
    compileOnly "com.terraformersmc:modmenu:MODMENU_VERSION"
}
```

## 2. Add the entrypoint class (client source set)

Annotation config:

```java
public class MyModMenu implements ModMenuApi {
    @Override
    public ConfigScreenFactory<?> getModConfigScreenFactory() {
        return parent -> AutoConfigScreen.create(MyMod.CONFIG, parent);
    }
}
```

Builder screen:

```java
public class MyModMenu implements ModMenuApi {
    @Override
    public ConfigScreenFactory<?> getModConfigScreenFactory() {
        return MyConfigScreen::createScreen;
    }
}
```

## 3. Register it in `fabric.mod.json`

```json
"entrypoints": {
    "modmenu": ["com.example.mymod.client.MyModMenu"]
}
```

Mod Menu stays optional: without it installed, the entrypoint is never loaded.

## Mod icon tip

Mod Menu turns your icon path into a Minecraft resource ID, so the file name must be **lowercase** (`icon.png`, not `MyIcon.png`). Otherwise it shows a "?" icon.
