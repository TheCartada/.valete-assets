# Valete — binários públicos

Este repositório existe apenas para distribuir os binários do **Valete**. O
código-fonte permanece no repositório privado `TheCartada/Valete`.

- Site: https://valete.thecartada.com.br
- Releases: https://github.com/TheCartada/.valete-assets/releases
- Instalador Linux: `curl -fsSL https://github.com/TheCartada/.valete-assets/releases/latest/download/install.sh | sh`

## Conteúdo de cada release

| Arquivo | Plataforma |
| --- | --- |
| `valete-linux-amd64` | Linux x86_64 |
| `valete-linux-arm64` | Linux ARM64 |
| `valete-windows-amd64.exe` | Windows x86_64 |
| `valete-windows-arm64.exe` | Windows ARM64 |
| `checksums.txt` | SHA-256 de todos os binários |
| `install.sh` | Instalador usado pelo comando acima |

Os binários são compilados a partir da tag correspondente no repositório
privado e verificados por `sha256sum -c checksums.txt` antes da publicação.

## Publicação

Feita por `updateRelease.sh` no repositório privado ou pelo workflow
`.github/workflows/release.yml` (que usa o secret `ASSETS_TOKEN` para espelhar
os assets neste repositório).
