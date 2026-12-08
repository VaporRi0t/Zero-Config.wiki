# Development

## Requirements

- JDK 25 or newer
- IntelliJ IDEA (recommended) with the Gradle project imported

## Building

```powershell
./gradlew clean build
```

The mod jar is `build/libs/zero_config-<version>.jar`. Change the version in `gradle.properties`.

## Demo mod

`src/testmod` holds a small demo mod (`zero_config_demo`) that only loads in development. It is **not** part of the built jar.

```powershell
./gradlew runClient
```

The title screen gets a **Zero Config Demo** button that opens:

- a screen generated from `DemoConfig` (annotations), saved to `run/config/zero_config_demo.json`
- a screen built with `ConfigBuilder` (`DemoScreens`), showing every entry type

## Project layout

| Path | Contains |
| --- | --- |
| `src/main` | `ConfigFile` and the annotations (both sides) |
| `src/client` | Screens, builders and entry widgets |
| `src/testmod` | Dev-only demo mod |
| `docs` | Store description and screenshots |

## Using a local build in another mod

```powershell
./gradlew publishToMavenLocal
```

```groovy
repositories { mavenLocal() }
dependencies { implementation "net.riotzero.zero_config:zero_config:1.0.0" }
```
