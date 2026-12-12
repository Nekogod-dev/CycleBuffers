
## `CHANGELOG.md`

```markdown
# Changelog

All notable changes to Cycle Buffers will be documented in this file.

## [1.0.0] - 2026-08-17

### Added

- Production-machine input buffer limits based on recipe cycles
- Production-machine output buffer limits based on recipe cycles
- Support for solid recipe inputs
- Support for fluid recipe inputs
- Per-save input buffer cycle setting
- Per-save output buffer cycle setting
- Generator fuel buffer limiting
- Support for solid generator fuels
- Support for fluid generator fuels
- Supplemental generator-water buffer limiting
- Per-save generator buffer cycle setting
- Independent generator buffer enable/disable option
- Live reapplication when settings are changed
- Recipe-aware limits that respect session/world recipe-cost modifiers
- Effective item stack-size clamping for production outputs
- Native supplemental-water capacity clamping for generators
- Existing-save support without deleting excess buffered items
- Compatibility with increased stack-size mods

### Notes

- Existing buffers above the configured limit are preserved and allowed to drain naturally.
- Nuclear waste inventories are not modified.
- Nuclear generators are supported by the implementation, but nuclear-specific behaviour has not yet been tested in-game.


## [1.0.1] - 2026-08-17

- Fixed an intermittent crash when loading/reloading saves.
- Improved session settings lifecycle handling.
- Improved compatibility with mods that require save reloads, including stack-size mods.

## [1.1.0] - 2026-08-18

### Added

- Added an Enable Machine Buffers session setting, allowing cycle-based machine buffer limits to be turned on or off.
- Added dedicated server support for Windows Server and Linux Server.

### Changed

- Improved Coal Generator water-buffer handling before the current fuel type is known.
- Coal Generators now use a safe provisional water limit until the actual fuel is detected.
- Nuclear Power Plants are no longer subject to supplemental-water buffer limiting.
- Nuclear fuel rods are still limited normally by the configured generator buffer cycles.

### Fixed

- Improved compatibility of generator hooks across Windows and Linux builds.

## [1.1.1] - 2026-08-18

### Fixed

- Fixed incorrect cycle-based buffer limits for machines with multiple fluid or gas inputs, such as Blenders.
- Fluid and gas input limits now follow the ingredient being requested rather than relying on inventory slot or pipe-port ordering.
- Fixed cases where paired fluid inputs could receive each other’s buffer limits, for example Rocket Fuel and Nitric Acid recipes.

### Changed

- Improved manufacturer input handling to work more reliably with machines that have multiple input types and pipe connections.

## [1.1.2] - 2026-08-19

### Fixed

- Fixed duplicated starting-area entries on the New Game screen.
- Removed unintended inherited SML map, hook, UI, and session-setting registrations from Cycle Buffers' Root Game Instance Module.

### Changed

- Recreated the Root Game Instance Module using the correct generic parent class so it now contains only Cycle Buffers' own session settings.

## [1.1.3] - 2026-08-20

### Added

- Added an Enable Stack Size Bypass session setting.
- When enabled, machine input and output buffers can exceed the normal item stack size, allowing the configured cycle count to be honoured exactly.

### Notes

- Stack size bypass is disabled by default, preserving existing behaviour.
- Using high cycle counts with stack size bypass enabled can cause machines to hold very large quantities of items.
- If cycle limits are later reduced, excess items already stored in machines will remain until they are consumed.

## [1.1.4] - 2026-08-22

### Fixed

- Fixed machines sometimes continuing to consume inputs when their output inventory was already at or above a newly applied Cycle Buffers limit.
- Fixed machines remaining paused after increasing the configured output cycle count.
- Fixed machines remaining paused after disabling machine buffers and restoring their normal inventory capacity.
- Fixed live input buffer changes not always being recognised immediately by manufacturers.
- Manufacturer production caches are now refreshed whenever Cycle Buffers changes input or output slot capacities, allowing machines to respond correctly to setting changes without requiring items to move first.

### Changed

- Improved live handling of buffer-setting changes across Constructors, Smelters, Assemblers, Manufacturers, Refineries, Blenders, and other standard manufacturer-based machines.

## [1.2.0] - 2026-12-12

### Added

- Independent solid and liquid/gas buffer settings for production machines.
- Independent solid and liquid/gas buffer settings for power generators.
- All new settings default to enabled, preserving existing behaviour.

### Fixed

- Excessive inventory warning spam from fuel generators, which could cause significant performance degradation and excessively large log files.
- A potential crash caused by concurrent access to the generator water capacity cache.
- Improved inventory capacity queries to prevent warnings when inventory slots are empty.

### Compatibility

- Updated for the latest Satisfactory game update.
- Recompiled against SML 3.12.1, which is now the minimum required version.

