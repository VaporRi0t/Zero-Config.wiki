# Getting Started

## 1. Add the dependency

Zero Config is published on Modrinth, so you can use Modrinth's Maven repository. In `build.gradle`:

```groovy
repositories {
    maven { url "https://api.modrinth.com/maven" }
}

dependencies {
    implementation "maven.modrinth:PROJECT_SLUG:1.0.0"
}
```

In your `fabric.mod.json`:

```json
"depends": {
    "zero_config": "*"
}
```

Players need Zero Config installed alongside your mod. To ship it inside your jar instead, also add `include "maven.modrinth:PROJECT_SLUG:1.0.0"`.

## 2. Write a config class

Every public field is an option, and its initial value is the default.

```java
public class MyConfig {
    @Tooltip("Turns the feature on or off.")
    public boolean enabled = true;

    @Range(min = 1, max = 64)
    public int maxCount = 16;

    @Slider @Range(min = 0, max = 1)
    public double volume = 0.75;

    public Mode mode = Mode.NORMAL;

    public enum Mode { FAST, NORMAL, FANCY }
}
```

## 3. Register it

In your `ModInitializer`:

```java
public class MyMod implements ModInitializer {
    public static final ConfigFile<MyConfig> CONFIG = ConfigFile.create("mymod", MyConfig.class);

    @Override
    public void onInitialize() { }
}
```

This creates `config/mymod.json` on first launch.

## 4. Use the values

```java
if (MyMod.CONFIG.get().enabled) {
    int max = MyMod.CONFIG.get().maxCount;
}
```

## 5. Open the screen

On the client:

```java
Minecraft.getInstance().setScreenAndShow(AutoConfigScreen.create(MyMod.CONFIG, parentScreen));
```

Usually you hook this up to Mod Menu; see [[Mod Menu Integration]].

## Next steps

- [[Annotation Configs]] for categories, colors, nested groups and more
- [[Translations]] to give options proper names
- [[Builder API]] if you want to build the screen by hand
