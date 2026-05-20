# Fedora Flatpak Dependency Analyzer

This repository manages Fedora Flatpak package configurations for dependency analysis using [content-resolver](https://github.com/minimization/content-resolver). 
The analysis results are published at [tiny.distro.builders](https://tiny.distro.builders).

 ## Original Author                                                                                                                                                                                      
                                                                                                                                                                                                  
This is a fork of the original work by **Yaakov Selkowitz** (Red Hat). 
All original configurations and architecture were created and maintained as part of the Fedora Flatpak SIG efforts.

## Quick Start

### Run Analysis with Docker Compose

```bash
# Build and run analysis
docker-compose up content-resolver-flatpaks

# Run interactive shell
docker-compose run --rm content-resolver-flatpaks-shell

# Inside the shell, run manually:
./content-resolver/content_resolver.py --dnf-cache-dir /dnf_cachedir flatpaks/configs flatpaks/output
```

### Run Analysis with Podman

```bash
./refresh-flatpaks.sh
```

## Repository Structure

- **configs/** - Workload YAML files (200+ Flatpak app configurations)
  - `base-fedora-flatpak-app.yaml` - Base environment for apps
  - `base-fedora-flatpak-runtime.yaml` - Base environment for runtimes
  - Individual app configs: `audacity.yaml`, `blender.yaml`, etc.

- **flatpak2cr.sh** - Convert Flatpak manifests to content-resolver workloads
- **refresh-flatpaks.sh** - Run dependency analysis via Podman

- **Generated directories** (gitignored):
  - `output/` - HTML analysis results
  - `cache/` - DNF and dependency cache
  - `logs/` - Analysis run logs

## Adding a New Flatpak

Create a YAML config in `configs/<app-name>.yaml`:

```yaml
document: feedback-pipeline-workload
version: 1
data:
  name: myapp
  description: Fedora org.example.MyApp flatpak
  maintainer: flatpak-sig
  labels:
    - flatpak-app           # or flatpak-kde5-app, flatpak-kde6-app
  packages:
    - myapp
    - myapp-plugins
```

## Label Types

- `flatpak-app` - Standard GNOME/GTK apps
- `flatpak-kde5-app` - Qt5/KF5 apps
- `flatpak-kde6-app` - Qt6/KF6 apps
- `flatpak-runtime` - Runtime environments
- `flatpak-sdk` - SDK environments

## Common Workflows

### Migrating Qt5 → Qt6

```yaml
# Change label
labels:
  - flatpak-kde6-app  # was: flatpak-kde5-app

# Update Qt dependencies if needed
packages:
  - myapp  # Qt dependencies resolved automatically
```

### Architecture-Specific Packages

```yaml
packages:
  - myapp
arch_packages:
  x86_64:
    - myapp-x86-plugin
  aarch64:
    - myapp-arm-plugin
```

## Requirements

- **Docker** or **Podman**
- **yq** (for flatpak2cr.sh script)
- Parent `content-resolver` repository at `../content-resolver`

## Related Projects

- [yselkowitz/content-resolver-flatpaks](https://github.com/yselkowitz/content-resolver-flatpaks) - Original upstream repository
- [content-resolver](https://github.com/minimization/content-resolver) - Upstream dependency analyzer
- [tiny.distro.builders](https://tiny.distro.builders) - Published analysis results

 