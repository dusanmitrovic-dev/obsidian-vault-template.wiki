# Installation

While the Quick Start command in the `README.md` installs the default vault, the installation script accepts several arguments to customize your setup.

> [!NOTE]
> The `install.sh` is compatible with `Linux` and may work on `macOS` (not tested). `Windows` support is planned.

---

## Bash Installer Options

| Argument | Short | Description | Default | Examples |
| :--- | :--- | :--- | :--- | :--- |
| `--name <NAME>` | `-n` | Set a custom vault name. | `vault` | `second-brain` |
| `--tag <TAG>` | `-t` | Specify a release tag or branch to download. | `latest` | `v1.0.0`, `main` |
| `--info` | `-i` | Output the resolved tag name without downloading or installing | | |
| `--help` | `-h` |Display the script usage info. | | |

---

Read Next: [Usage Examples Linux](https://github.com/dusanmitrovic-dev/obsidian-vault-template/wiki/usage%E2%80%90examples%E2%80%90linux)