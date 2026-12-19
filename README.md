# Unstable SMP Fabric

A clean-room Fabric mod prototype for Minecraft Java 1.21.11, based on the documented features available in the supplied UnstableSMP plugin package.

## Build
GitHub Actions builds the mod automatically on every push to `main`, and can also be started manually from the Actions tab. The build artifact is named `unstablesmp-fabric-1.21.11`.

## Requirements
- Minecraft Java 1.21.11
- Fabric Loader 0.18.4 or newer
- Fabric API 0.141.7+1.21.11 or compatible
- Java 21

## Commands
- `/unstable` – opens the text-based admin menu
- `/unstable status` – feature status
- `/unstable modules` – module catalogue
- `/unstable orbital list` – orbital catalogue
- `/unstable orbital strike`
- `/unstable orbital pearl_cannon [amount]`
- `/unstable orbital wither|wind|portal|railgun|creaking|warden|dogs|null_horn`
- `/unstable kit <unstable|strength|blizz|bliss|mythical>`
- `/unstable give <item_id>`
- `/unstable bot spawn <name>`
- `/unstable rules`
- `/unstable worlds`
- `/unstable farlands`

## Important limitations
This is a prototype reimplementation, not a byte-for-byte conversion of the sealed Paper plugin. Some commands use vanilla entities/items and visual effects as stand-ins. Full fake-player AI, custom item abilities, server integrations, and some world generators are not implemented. High-count orbital commands can affect server performance; test on a backup world first.

Do not redistribute third-party world assets without respecting the license notices bundled with those assets in the project archive.
