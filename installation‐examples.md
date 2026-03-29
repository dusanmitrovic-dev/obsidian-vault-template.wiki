# Installation Examples

While the Quick Start command in the `README.md` installs the default vault, the installation script accepts several arguments to customize your setup.

> [!NOTE]
> The `install.sh` is compatible with `Linux`. `MacOS` and `Windows` support is planned.

---

## Bash Installer Options

| Argument | Short | Description | Default | Examples |
| :--- | :--- | :--- | :--- | :--- |
| `--name <NAME>` | `-n` | Set a custom vault name. | `vault` | `second-brain` |
| `--tag <TAG>` | `-t` | Specify a release tag or branch to download. | `latest` | `v1.0.0`, `main` |
| `--info` | `-i` | Output the resolved tag name without downloading or installing | | |
| `--help` | `-h` |Display the script usage info. | | |

---

### Usage Examples

> [!IMPORTANT]
> When piping the script from `curl` into `bash`, you must pass arguments using `-s --` followed by the flags you want to use.

---

> **Install with a custom vault name:**

> [!NOTE]
> If you want the vault to be named `second-brain` instead of the default `vault`.

```bash
curl -sSL https://raw.githubusercontent.com/dusanmitrovic-dev/obsidian-vault-template/main/scripts/install.sh | bash -s -- --name="second-brain"
```

---

> **Install a specific version:**

> [!NOTE]
> If you want to target a specific tag or branch (e.g, `v1.0.0` or `main`).

```bash
curl -sSL https://raw.githubusercontent.com/dusanmitrovic-dev/obsidian-vault-template/main/scripts/install.sh | bash -s -- --tag="v1.0.0"
```

---

> **Get info only:**

> [!NOTE]
> Get info on the latest version number or the branch name if no releases exist.
> If this argument is combined with other arguments, they will be ignored.

```bash
curl -sSL https://raw.githubusercontent.com/dusanmitrovic-dev/obsidian-vault-template/main/scripts/install.sh | bash -s -- --info
```

---

> **View script usage info:**

> [!NOTE]
> Help command, which will print usage.

```bash
curl -sSL https://raw.githubusercontent.com/dusanmitrovic-dev/obsidian-vault-template/main/scripts/install.sh | bash -s -- --help
```

---

> **Combine arguments:**

> [!NOTE]
> Combine arguments for custom workflow.

```bash
curl -sSL https://raw.githubusercontent.com/dusanmitrovic-dev/obsidian-vault-template/main/scripts/install.sh | bash -s -- --tag="v1.0.0" --name="second-brain"
```

> [!IMPORTANT]
> `--help` has higher priority than `--info`, but both ignore any other argument.