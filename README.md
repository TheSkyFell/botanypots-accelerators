# Botany Pots: Growth Accelerators

A NeoForge 1.21.1 mod, made for the Create: Mint & Machine modpack. Mod ID: `botanypots_accelerators`.

- Mystical Agriculture Growth Accelerators and Botania Agricarnations speed up Botany Pots.
- Thaumaturge Lamps of Growth speed up pots within their 6-block reach too (1.0.2), each paying one of its charges per pot every 10 seconds. A lamp with a redstone signal or no charges left doesn't help.
- Ars Nouveau Agronomic Sourcelinks get Source from pots.
- The part of a pot's growth that Agricarnations pay for with mana earns no Agronomic Source (1.0.3; `agricarnationGivesSource` turns it back on). For crops in the world, see [Botania & Ars Nouveau Balance](https://github.com/TheSkyFell/botania-ars-balance).

**Settings:** `config/botanypots_accelerators-common.toml`

## Reporting a problem

Open an issue at [TheSkyFell/botanypots-accelerators/issues](https://github.com/TheSkyFell/botanypots-accelerators/issues/new/choose). The form asks for the mod and NeoForge versions and a link to the game log (`logs/latest.log`) or crash report.

## Building

```
./gradlew build
```

The jar lands in `build/libs/`. GitHub Actions builds every push; the latest jar and build log are pushed to the `ci-output` branch and attached to each run as an artifact.

The plain-Java rules have unit tests (`./gradlew test`, also run by `build`).

Other mods' classes come from `stubs/`: compile-only stand-ins whose signatures are copied from the exact versions in the modpack. They are never packaged, and CI fails if a stub class ends up in the jar. If a mod this depends on changes its API, update the matching stub.

MIT-licensed (`LICENSE`). Moved here from [TheSkyFell/mint-machine-mods](https://github.com/TheSkyFell/mint-machine-mods), with its history.
