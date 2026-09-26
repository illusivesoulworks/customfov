# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).
Prior to version 6.0.0, this project used MCVERSION-MAJORMOD.MAJORAPI.MINOR.PATCH.

## [15.0.0+26.3] - 2026.09.25
### Changed
- Updated to Minecraft 26.3

## [14.0.0+26.2] - 2026.07.20
### Changed
- Updated to Minecraft 26.2

## [13.0.0+26.1] - 2026.03.25
### Changed
- Updated to Minecraft 26.1

## [12.0.0+1.21.11] - 2026.01.14
### Changed
- Updated to Minecraft 1.21.11
- Moved settings under a separate "Field of View Effects" header

## [11.0.0+1.21.10] - 2025.10.10
### Changed
- Updated to Minecraft 1.21.9+

## [10.0.0+1.21.5] - 2025.03.27
### Changed
- Updated to Minecraft 1.21.2+

## [9.0.0+1.21] - 2024.06.20
### Changed
- Updated to Minecraft 1.21

## [8.0.0+1.20.6] - 2024.05.11
### Changed
- Updated to Minecraft 1.20.6

## [7.0.0+1.20.4] - 2023.12.20
### Changed
- Updated to Minecraft 1.20.4

## [6.2.1+1.20.1] - 2023.06.21
### Fixed
- Fixed startup crash with Default Options [#15](https://github.com/illusivesoulworks/customfov/issues/15)
- Fixed Custom FOV overriding FOV settings erroneously

## [6.2.0+1.20.1] - 2023.06.17
### Added
- Added `Switch FOV Profile` keybinding to switch between two different FOV settings [#11](https://github.com/illusivesoulworks/customfov/issues/11)
### Changed
- Updated to Minecraft 1.20.1
- Changed name from "Custom FoV" to "Custom FOV"

## [6.1.0+1.19.4] - 2023.05.31
### Added
- Added Quilt support
### Changed
- Updated to Minecraft 1.19.4

## [6.0.0-beta.1+1.19.2] - 2022.08.25
### Changed
- Configuration can now be done through the Minecraft Options menu, under both Video Settings and Accessibility Settings
where the FoV Effects setting is found
- Changed "Underwater" effect scale to "Submerged"
- FoV scaling only goes from 0% to 100%
- FoV settings now combine with the default vanilla FoV Effects setting
- Merged Forge and Fabric versions of the project together using the [MultiLoader template](https://github.com/jaredlll08/MultiLoader-Template)
- Changed to Semantic Versioning
- Updated to Minecraft 1.19.2
- [Forge] Updated to Forge 43+
- [Fabric] Updated to Fabric API 0.60.0+
### Removed
- Removed configuration file
- Removed maximum FoV modifier settings

## [1.18.1-5.2.0.0] - 2021.12.11
### Changed
- Updated to Minecraft 1.18+
- Updated to Forge 38+

## [1.17.1-5.1.0.1] - 2021.09.24
### Changed
- Updated to Minecraft 1.17.1
- Updated to Forge 37+

## [1.16.5-5.1.0.1] - 2021.02.14
### Changed
- Updated to Minecraft 1.16.5
### Fixed
- Fixed sprinting and effects interlacing modifiers

## [1.16.4-5.1.0.0] - 2020.11.15
### Changed
- Updated to Minecraft 1.16.4

## [1.16.3-5.0.0.1] - 2020.09.27
### Changed
- Updated to Minecraft 1.16.3

## [1.16.2-5.0.0.0] - 2020.08.14
### Changed
- Updated to Minecraft 1.16.2

## [1.16.1-4.0.0.0] - 2020.07.03
### Changed
- Updated to Minecraft 1.16.1

## [1.15.2-3.0.0.1] - 2020.02.13
### Fixed
- Fixed issue with underwater FoV glitching [#2](https://github.com/TheIllusiveC4/CustomFoV/issues/2)

## [1.15.2-3.0.0.0] - 2020.02.09
### Changed
- Updated to Minecraft 1.15.2

## [1.14.4-2.0.0.1] - 2020.02.14
### Fixed
- Fixed issue with underwater FoV glitching [#2](https://github.com/TheIllusiveC4/CustomFoV/issues/2)

## [1.14.4-2.0.0.0] - 2019.09.15
### Changed
- Updated to Forge 28.1.0

## [1.14.4-2.0.0.0-beta3] - 2019.09.07
### Changed
- Updated to Minecraft 1.14.4

## [1.13.2-2.0.0.0-beta2] - 2019.05.26
### Added
- Added Super Static FoV config option for overriding modded FoV modifiers [#1](https://github.com/TheIllusiveC4/CustomFoV/issues/1)
### Fixed
- Fixed underwater FoV changes acting oddly [#1](https://github.com/TheIllusiveC4/CustomFoV/issues/1)

## [1.13.2-2.0.0.0-pre1] - 2019.03.24
### Changed
- Updated to Minecraft 1.13.2

## [1.12.2-1.0.0] - 2018.10.08
### Changed
- Sort config GUI by category rather than by alphabetical order

## [1.12.2-0.0.0.2] - 2018.10.01
### Added
- Minimum FoV modifier value configuration option
- Underwater FoV options
### Changed
- Released bottom limits on maximum value configuration option

## [1.12.2-0.0.0.1] - 2018.09.30
Initial beta release