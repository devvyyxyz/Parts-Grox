# Parts-Grox

Adds Grox parts to the Creature Creator as a separate **Grox** pack tab inside
the existing Details, Feet, Graspers, and Eyes & Senses categories. It does not
add a new main editor category.

The mod references models and textures already supplied by Spore: Galactic
Adventures. It does not bundle the game's model or texture files. It includes
palette thumbnails for the Grox parts.

## Requirements

- Spore with Galactic Adventures
- Universal Property Enhancer (UPE), with its
  [**Palette Icons** feature](https://zarklord.github.io/UniversalPropertyEnhancer/legacy-palette-icons.html)
  enabled to display Grox as its own pack tab.

## Build

Open this project in SporeModder FX and choose **File > Pack mod**. The package
name is `Parts-Grox.package`; the project config writes it to
`C:\users\steamuser\Downloads`.

## Test

Launch Spore and choose **Create > Creature**. In the Creature Editor, open
**Details**, **Feet**, **Graspers**, and **Eyes & Senses**, then select the
**Grox** pack tab in each category. Confirm the Grox parts appear with
thumbnails. Attach several parts, then save and reopen the creature to check
that the parts persist.

If the Grox tab or thumbnails are missing, check that UPE's Palette Icons
feature is enabled. If parts fail to appear or persist, send the game logs and
a screenshot of the relevant Creature Editor palette.

## License

MIT for all original files. Spore/EA assets and game-provided thumbnails
remain © EA and are not covered by this license.

## AI Usage Disclosure

AI was used to help debug and write small parts of this codebase. You can check the commit history for more information.

All AI models were run locally through GitHub Copilot Chat in Visual Studio Code (VS Code), so no prompts or code were sent to cloud-hosted models.