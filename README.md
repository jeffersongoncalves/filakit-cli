<div class="filament-hidden">

![Filakit CLI](https://raw.githubusercontent.com/jeffersongoncalves/filakit-cli/main/art/jeffersongoncalves-filakit-cli.png)

</div>

# Filakit CLI

> [!WARNING]
> **Abandoned.** filakit-cli is replaced by **[filakit-rust](https://github.com/jeffersongoncalves/filakit-rust)**: the same `filakit` command as one native binary, no PHP needed, with the same `new`, `kits` and `add-repo` commands. Install it with `scoop bucket add filakit-rust https://github.com/jeffersongoncalves/filakit-rust` then `scoop install filakit-rust`, `winget install JeffersonGoncalves.FilakitRust`, or download it from its [releases](https://github.com/jeffersongoncalves/filakit-rust/releases). Run `composer global remove jeffersongoncalves/filakit-cli` first so the two `filakit` commands don't clash. This repository is archived and gets no more updates.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/jeffersongoncalves)

<p align="center">
  <a href="https://github.com/jeffersongoncalves/filakit-cli/actions/workflows/tests.yml"><img src="https://github.com/jeffersongoncalves/filakit-cli/actions/workflows/tests.yml/badge.svg" alt="Tests" /></a>
  <a href="https://github.com/jeffersongoncalves/filakit-cli/actions/workflows/build.yml"><img src="https://github.com/jeffersongoncalves/filakit-cli/actions/workflows/build.yml/badge.svg" alt="Build" /></a>
  <a href="https://github.com/jeffersongoncalves/filakit-cli/releases/latest"><img src="https://img.shields.io/github/v/release/jeffersongoncalves/filakit-cli" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/php-%3E%3D8.3-8892BF" alt="PHP 8.3+" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/jeffersongoncalves/filakit-cli" alt="License" /></a>
</p>

CLI tool for scaffolding Laravel projects with **Filakit starter kits**. Select from available starter kits and create a new Laravel application with a single command.

## Requirements

- PHP >= 8.3
- [Laravel Installer](https://laravel.com/docs/installation) (`composer global require laravel/installer`)

## Installation

### Download PHAR (recommended)

Download the latest `filakit.phar` from the [Releases](https://github.com/jeffersongoncalves/filakit-cli/releases) page:

```bash
# Download and make executable
curl -sL https://github.com/jeffersongoncalves/filakit-cli/releases/latest/download/filakit.phar -o filakit
chmod +x filakit
sudo mv filakit /usr/local/bin/filakit
```

### Via Composer (global)

```bash
composer global require jeffersongoncalves/filakit-cli
```

## Usage

### Interactive mode

```bash
filakit new
```

The CLI will prompt you for:
1. **Application name** - the name of your new project
2. **Starter kit** - select from the available kits

### With arguments

```bash
filakit new my-app
```

### Skip selection with `--kit`

```bash
filakit new my-app --kit=jeffersongoncalves/filakitv5
```

### Additional Options

All options from the Laravel installer are supported and forwarded directly:

| Option                  | Description                                             |
|-------------------------|---------------------------------------------------------|
| `--git`                 | Initialize a Git repository                             |
| `--github[=VISIBILITY]` | Create a GitHub repository (`private` or `public`)      |
| `--branch=NAME`         | Default branch for the repository                       |
| `--organization=ORG`    | GitHub organization for the repository                  |
| `--database=DRIVER`     | Database driver (`mysql`, `sqlite`, `pgsql`, `mariadb`) |
| `--pest`                | Install Pest testing framework                          |
| `--npm`                 | Use npm as the package manager                          |
| `--pnpm`                | Use pnpm as the package manager                         |
| `--bun`                 | Use Bun as the package manager                          |
| `--yarn`                | Use Yarn as the package manager                         |
| `--boost`               | Install Laravel Boost                                   |
| `-f`, `--force`         | Force install even if the directory already exists      |

**Examples:**

```bash
# Create with Git + Pest + pnpm
filakit new my-app --kit=jeffersongoncalves/filakitv5 --git --pest --pnpm

# Create with a GitHub repo under an organization
filakit new my-app --kit=jeffersongoncalves/filakitv5 --github=private --organization=my-org

# Force overwrite with a specific database
filakit new my-app --kit=jeffersongoncalves/filakitv5 --database=pgsql --force
```

### Private starter kits (SSH)

Register a private starter kit repository once, then use it like any other kit:

```bash
filakit add-repo git@github.com:vendor/my-skeleton.git
filakit new my-app --kit=vendor/my-skeleton
```

`add-repo` checks SSH access (`git ls-remote`) and, if it works, adds the repository to your global Composer config as `{"type":"git","url":"..."}`, so Composer always clones it over SSH (no GitHub token needed). Both `git@host:vendor/repo.git` and `ssh://user@host:port/vendor/repo.git` are accepted. If access fails, it prints the steps to create and register an SSH key.

<!-- STARTERKITS:START -->
## Available Starter Kits

### Filament v5

| Kit | Package |
|-----|--------|
| Base Kit v5 | `filakitphp/basev5` |
| Fila Kit v5 | `jeffersongoncalves/filakitv5` |
| Native Kit v5 | `jeffersongoncalves/nativekitv5` |
| Mobile Kit v5 | `jeffersongoncalves/mobilekitv5` |
| Team Kit v5 | `jeffersongoncalves/teamkitv5` |
| Service Desk Kit v5 | `jeffersongoncalves/servicedeskkitv5` |
| Help Desk Kit v5 | `jeffersongoncalves/helpdeskkitv5` |
| Evolution Kit v5 | `jeffersongoncalves/evolutionkitv5` |
| MFA Kit v5 | `jeffersongoncalves/mfakitv5` |
| FilaFlux Kit v5 | `jeffersongoncalves/filafluxkitv5` |
| Editorial Theme Kit v5 | `jeffersongoncalves/editorialthemev5` |
| LGPD Kit v5 | `jeffersongoncalves/lgpdkitv5` |
| GDPR Kit v5 | `jeffersongoncalves/gdprkitv5` |
| CCPA Kit v5 | `jeffersongoncalves/ccpakitv5` |
| US Privacy Kit v5 | `jeffersongoncalves/usprivacykitv5` |
| Quebec Kit v5 | `jeffersongoncalves/quebeckitv5` |

### Filament v4

| Kit | Package |
|-----|--------|
| Base Kit v4 | `filakitphp/basev4` |
| Fila Kit v4 | `jeffersongoncalves/filakitv4` |
| Native Kit v4 | `jeffersongoncalves/nativekitv4` |
| Mobile Kit v4 | `jeffersongoncalves/mobilekitv4` |
| Team Kit v4 | `jeffersongoncalves/teamkitv4` |
| Service Desk Kit v4 | `jeffersongoncalves/servicedeskkitv4` |
| Help Desk Kit v4 | `jeffersongoncalves/helpdeskkitv4` |
| Evolution Kit v4 | `jeffersongoncalves/evolutionkitv4` |
| MFA Kit v4 | `jeffersongoncalves/mfakitv4` |
| Editorial Theme Kit v4 | `jeffersongoncalves/editorialthemev4` |
| LGPD Kit v4 | `jeffersongoncalves/lgpdkitv4` |
| GDPR Kit v4 | `jeffersongoncalves/gdprkitv4` |
| CCPA Kit v4 | `jeffersongoncalves/ccpakitv4` |
| US Privacy Kit v4 | `jeffersongoncalves/usprivacykitv4` |
| Quebec Kit v4 | `jeffersongoncalves/quebeckitv4` |

### Filament v3

| Kit | Package |
|-----|--------|
| Base Kit v3 | `filakitphp/basev3` |
| Fila Kit v3 | `jeffersongoncalves/filakit` |
| Native Kit v3 | `jeffersongoncalves/nativekit` |
| Mobile Kit v3 | `jeffersongoncalves/mobilekit` |
| Team Kit v3 | `jeffersongoncalves/teamkit` |
| Service Desk Kit v3 | `jeffersongoncalves/servicedeskkitv3` |
| Help Desk Kit v3 | `jeffersongoncalves/helpdeskkitv3` |
| Editorial Theme Kit v3 | `jeffersongoncalves/editorialthemev3` |
| LGPD Kit v3 | `jeffersongoncalves/lgpdkitv3` |
| GDPR Kit v3 | `jeffersongoncalves/gdprkitv3` |
| CCPA Kit v3 | `jeffersongoncalves/ccpakitv3` |
| US Privacy Kit v3 | `jeffersongoncalves/usprivacykitv3` |
| Quebec Kit v3 | `jeffersongoncalves/quebeckitv3` |
<!-- STARTERKITS:END -->

## How It Works

Under the hood, Filakit CLI runs `laravel new` with the `--using` flag:

```bash
laravel new my-app --using=jeffersongoncalves/filakitv5
```

The list of available starter kits is embedded in the CLI and automatically updated via GitHub Actions when the [source list](https://raw.githubusercontent.com/jeffersongoncalves/jeffersongoncalves/refs/heads/master/plugins.json) changes.

## Development

```bash
# Clone
git clone git@github.com:jeffersongoncalves/filakit-cli.git
cd filakit-cli

# Install dependencies
composer install

# Run tests
php vendor/bin/pest

# Run code formatting
php vendor/bin/pint

# Build PHAR
php filakit app:build filakit
```

## License

Filakit CLI is open-source software licensed under the [MIT license](LICENSE).
