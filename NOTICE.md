# Third-Party Notices and License Exclusions

The [MIT License](LICENSE) covers the mongbat-ui source code and documentation shipped in each release. It does not cover the following files (paths are relative to the release zip):

## Icons and Textures

The images under `Icons/` and `Textures/` were generated with AI tools as replacements for icons in the Ultima Online Enhanced Client. Because copyright status for AI-generated artwork is unsettled, this project claims no copyright in them and grants no license to them.

## Fonts

`Fonts/Inter-Regular.ttf` and `Fonts/Inter-Medium.ttf` are the Inter typeface, Copyright (c) 2016 The Inter Project Authors (<https://github.com/rsms/inter>), licensed under the SIL Open Font License 1.1 (`Fonts/OFL.txt`).

## Game Client Material

Electronic Arts Inc. owns the underlying game data and UI structure referenced by the following files:

Templates derived from the default client UI:

- `UI/Drag.xml`
- `UI/GenericGump.xml`

Data tables matching the default client UI:

- `build/data/places.lua`: Named map locations.
- `Icons/icons.xml`: Icon IDs and names.
- `build/data/actionicons.lua` and `build/data/mapicons.lua`: Action and map marker icon lists.
- `build/data/stockCommands.lua`: Default Actions window commands.
- `build/data/spellMenus.lua`: Spells that open sub-menus and their options.
- `build/data/sextant.lua`: Sextant coordinate conversion constants.
- `lua/iconsizes.lua`: Icon image dimensions.

No game client files are distributed in any release. You need your own copy of the Ultima Online Enhanced Client to use this UI.

## Trademark

Ultima Online is a trademark of Electronic Arts Inc. This project is not affiliated with or endorsed by Electronic Arts Inc. or Broadsword Online Games.
