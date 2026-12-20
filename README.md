# Convenience Store for RPG Maker MZ

A reusable 25 x 16 convenience-store interior for RPG Maker MZ. The package includes the map,
Tileset database entry, and the original custom A5 tileset. RPG Maker standard tilesets, character
art, and BGM are declared as external dependencies and are not redistributed.

## Install

```powershell
uv tool install git+https://github.com/lemonhall/rmmz-scene-registry.git
rmmz-scene install lemonhall/convenience-store --target 'E:\path\to\your\RMMZ-project'
rmmz-scene install lemonhall/convenience-store --target 'E:\path\to\your\RMMZ-project' --apply
```

The first install command is a dry run. It verifies the package and all required external assets
before changing the target project. Apply creates a backup and adds both the map and its Tileset
database record.

## Compatibility

- RPG Maker MZ 1.x
- RPG Maker MV is not currently supported
- Requires the eight external assets listed in the package manifest

## License

The bundled custom A5 tileset is licensed under CC BY 4.0 by lemonhall. RPG Maker assets are not
included and remain governed by their original license. JSON scene data and repository text are MIT.

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
