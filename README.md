# LodOS trial files

Temporary download files for the closed trial of LodOS. The trial app fetches them by itself; there is nothing to install from here by hand. They will be removed when the trial ends. The code is in the main LodOS repository.

*LodOS'un kapalı denemesi için geçici dosyalar. Deneme uygulaması bunları kendi indirir, elle kurulacak bir şey yok. Deneme bitince kaldırılacak.*

The files are in the pre-release [`deneme-1`](https://github.com/ApoBen/LodOS-files/releases/tag/deneme-1):

| File | What it is | SHA-256 |
|---|---|---|
| `debian-trixie-arm64.tar.zst` | Debian 13 (trixie) base system for arm64 | `ecb5299f336bea8431a2665644457279b936c06e404966d11712a904761473f7` |
| `lodos-windows-games-arm64.tar.zst` | Wine, FEX and libraries for Windows games | `cbf152305e4428371cc8ff3cdbf7ab3fa07a6f80fa67d586b2162cb59c8597de` |
| `lodos-windows-games-sources.tar` | sources for the copyleft parts of the package above | `0d34ff2bb8b749d793150e580f7af7726bd14daff0cd262d7c72039f064ff839` |

## Licences and sources

- **Debian base system:** the image of linuxcontainers.org with its package lists removed, otherwise unchanged. Each package's licence is in `/usr/share/doc/<package>/copyright` inside the archive, and the exact versions are in `/var/lib/dpkg/status`. Sources: <https://sources.debian.org> and, for exact versions, <https://snapshot.debian.org>.
- **Windows games package:** licence texts and `COMPONENTS.tsv` (component, version, licence, source address) are in its `LICENSES/` folder. The sources of the LGPL parts are in `lodos-windows-games-sources.tar`. The libraries are separate files and can be replaced.
- No Microsoft fonts, Valve code or game files are included.

These are test files without any warranty.
