# Zero Config

**Zero Config** is a lightweight config library for Fabric mods (Minecraft 26.3). It gives your mod a JSON config file and a vanilla-style in-game config screen with very little code.

![Validation and error highlighting](https://raw.githubusercontent.com/VaporRi0t/zero-config/main/docs/images/validation.png)

## Two ways to build a screen

| | Annotations | Builder |
| --- | --- | --- |
| You write | A plain class with fields | Code that adds each option |
| Saving | Automatic (`config/<modid>.json`) | You decide |
| Best for | Most mods | Custom layouts, values stored elsewhere |
| Page | [[Annotation Configs]] | [[Builder API]] |

## Pages

- [[Getting Started]]: add the library and make your first config in five minutes
- [[Annotation Configs]]: every annotation, supported field types, nesting
- [[Config Files]]: loading, saving, defaults, broken files, save listeners
- [[Builder API]]: build screens by hand
- [[Entry Types]]: every widget and its options
- [[Translations]]: lang keys for titles, options, tooltips and enums
- [[Mod Menu Integration]]
- [[Custom Entries]]: write your own widget
- [[Development]]: building, the demo mod, releasing

## Features

- Tabs for categories, a search box, per-option Reset buttons and tooltips
- Toggles, text and number fields, sliders, enum/list pickers, hex color fields with a preview, text descriptions and collapsible groups
- Invalid values turn red and block saving, with a clear error message
- "Discard changes?" prompt and "requires restart" notices
