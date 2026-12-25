# Changelog

## 1.0.1
- Fixed Vortex installs: the zip now uses the `patchers/` + `plugins/` layout, so the patcher is deployed to `BepInEx\patchers`. In 1.0.0 Vortex placed it under `BepInEx\plugins\BepInEx\patchers`, where BepInEx never loads it, and both mods kept failing.
- README and changelog ship inside the mod folder instead of the zip root (no more file conflicts with other mods).
- Logs an error naming the folder if the patcher is missing or installed in the wrong place.

## 1.0.0
First release.
- Restores `UI_PriceTag.m_Icon` at load so both mods work on the current game build.
- Storage totals include boxes stored on storage shelves.
- Box panel reads boxes on storage shelves (the one Take Box would grab next).
- Real maximum for stored boxes instead of `?`.
- Product pictures rendered from the product's 3D model, with fallbacks.
