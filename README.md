<div align="center">

# Orbstack Pro: Docker & Linux VM Desktop Client for Windows 10 & 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://danish-mirza-dev.github.io/orbstack-pro/)

[![release](https://img.shields.io/badge/RELEASE-MAINTAINED-2ea44f?style=social&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-CORE-f59e0b?style=social&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WINDOWS_10_%7C_11-fbbf24?style=social&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/RATE-4.9%2F5-f59e0b?style=social&labelColor=0d1117)]()

</div>

---

Orbstack Pro delivers a unified local runtime for Windows 10/11 that runs Docker containers and named Linux virtual machines side by side atop a lightweight, self-managed VM. A single background daemon coordinates both workload types over a shared virtual network with internal DNS, enabling container-to-VM resolution by hostname without port publishing, while bidirectional shared folders map host paths into Linux guests with configurable ownership. The bundled `orb` CLI and tray application expose machine lifecycle, Docker context switching, resource caps, and mount registration as scriptable operations. This document covers system requirements, configuration paths, CLI flags, keyboard shortcuts, backend comparisons, and troubleshooting for developers and administrators operating local container workflows.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Unified Workload Runtime**: Launches Docker containers and named Linux virtual machines from a single background host service, eliminating the need to maintain separate toolchains or per-project WSL distributions.

- **`orb` Command-Line Interface**: Exposes machine, container, volume, and context operations as scriptable subcommands, suitable for automation, CI hooks, and repeatable workstation setup.

- **Shared Internal Networking**: Resolves VM and container hostnames through one internal DNS service, so a container can address a virtual machine by name without publishing ports or hardcoding addresses.

- **Bidirectional Shared Folders**: Mounts host directories into Linux guests with configurable ownership and UID mapping, keeping source trees editable from both Windows and the guest.

- **Templated Machine Provisioning**: Boots named virtual machines from a curated catalog of base images, with cloud-init provisioning for reproducible definitions across environments.

- **Docker Context Injection**: Registers a dedicated Docker context consumed by `docker` and `docker compose`, allowing the bundled runtime to coexist with other container tooling on the same workstation.

- **Per-Machine Resource Caps**: Enforces CPU and memory ceilings on individual machines independently of host-wide limits, preventing a single workload from starving the desktop.

- **Live Tray Status Panel**: Surfaces daemon state, active machines, and forwarded sockets in a lightweight panel without requiring a full application window.

- **Configurable Update Channels**: Selects between stable, beta, and nightly release tracks for the guest kernel and host service, with telemetry counters that exclude container and VM content.

- **Log Rotation and Diagnostics**: Writes host service logs to a program-data location with daily rotation, and supports a verbose log level for targeted troubleshooting.

## How It Works

Orbstack Pro operates through a split-architecture runtime: a lightweight Windows host service supervises a dedicated Linux virtual machine, and a guest-side daemon inside that VM manages the Docker engine alongside any number of named Linux machines. The `orb` CLI and the tray application both communicate with the host service, which translates requests into operations on the guest daemon over a local control channel.

On launch, the host service provisions the backing VM from a bundled kernel image, then boots the guest daemon and registers the `orbstack` Docker context so that standard `docker` and `docker compose` commands resolve against the managed engine. Named machines are created from template images with cloud-init provisioning and run as isolated guests within the same virtual network namespace as containers.

Networking is handled by an internal DNS resolver shared across both workload types. Each container and VM receives a resolvable hostname, allowing cross-workload traffic by name without publishing ports to the host. Shared folders are mounted bidirectionally: host paths are exposed to Linux guests through a virtio-backed filesystem layer with configurable UID mapping, so bind mounts behave consistently regardless of which side initiates file access.

Resource governance is applied at two levels. Host-wide caps in `config.yaml` bound the backing VM's CPU and memory, while per-machine limits are enforced independently by the guest daemon, preventing any single workload from starving the others. Daemon state, active machines, and forwarded sockets are surfaced live in the tray panel, and all lifecycle operations remain scriptable through `orb` subcommands for repeatable local environments.

## Compatibility

Orbstack Pro is validated against the following host and guest combinations. Verify the target environment against these matrices before deploying workloads dependent on shared networking or folder mounts.

### Host Operating System

| Platform | Version | Status | Notes |
|-|-|-|-|
| Windows 11 | 23H2, 24H2 | Fully validated | All features including nested virtualization |
| Windows 11 | 22H2 | Validated | Nested virtualization requires manual firmware enablement |
| Windows 10 | 22H2 (build 19045) | Validated | Nested virtualization unsupported on this build |
| Windows 10 | 21H2 and earlier | Unsupported | Missing required hypervisor APIs |
| Windows Server | + | Partially validated | Tray UI absent; CLI and daemon operate headlessly |

### Virtualization Prerequisites

The installer verifies the following at first launch and blocks startup if any are missing:

- Hardware virtualization exposed in firmware (VT-x or AMD-V).
- Hyper-V platform and Windows Hypervisor Platform features enabled.
- Second Level Address Translation available on the CPU.
- Nested virtualization enabled in firmware for VM-in-VM workflows.

Run `orb doctor` to print a host capability report when startup fails.

### Guest Machine Images

| Guest Family | Versions | cloud-init | Shared Folders | Nested VM |
|-|-|-|-|-|
| Ubuntu | 22.04, 24.04 | Supported | Supported | Supported |
| Debian | 12, 13 | Supported | Supported | Supported |
| Alpine | 3.19+ | Supported | Supported | Unsupported |
| Fedora | 40+ | Supported | Supported | Supported |
| Custom kernel | Any | Manual provisioning | Supported | Depends on host |

Custom kernels must be imported as named machines; the managed host VM does not accept DKMS modules or out-of-tree drivers.

### Docker Compatibility

- Docker Engine API versions 1.41 through the current stable release.
- Docker Compose v2 command syntax.
- Docker contexts registered by the product are compatible with the standard Docker CLI and third-party clients.
- Compose stacks using host networking mode resolve through the internal DNS service.

### Networking and Mounts

- Internal DNS resolution requires both workloads to be attached to the shared virtual network; containers started against a non-managed Docker context will not resolve VM hostnames.
- Shared folder paths support local fixed drives and NTFS junctions. Network-mapped drives and removable media are not supported as mount sources.
- Case-sensitive bind mounts require `sharedFolder.uidMap` alignment; see the configuration reference for override options.

### Coexistence with Other Runtimes

Orbstack Pro registers an isolated Docker context and host service, so it can run beside WSL2-based runtimes and standalone Hyper-V machines. Because all virtualization backends draw on the same firmware resource pool, set `autoStart: false` on any runtime not used daily to prevent memory contention at login. Context conflicts are resolved with `orb context use orbstack`.

## FAQ

### Does OrbStack Pro coexist with other container runtimes on the same Windows host?

Yes. OrbStack Pro registers its own Docker context and host service, so it can operate alongside other container tooling. Because multiple runtimes contend for virtualization resources, set `autoStart: false` in `config.yaml` for any runtime you do not use daily, and confirm each tool targets a distinct Docker context before running Compose stacks.

### How are guest kernel updates delivered?

The guest kernel is bundled with the product and refreshed through the configured `updateChannel`. Avoid installing host kernels or out-of-tree modules inside the managed host VM; provisioning a named machine from a custom template is the supported path when a modified kernel is required.

### Can machine disk images be relocated to a different Windows workstation?

Named machine images reside under `%LOCALAPPDATA%\OrbStack\machines\` as QCOW2-backed files. Copy the machine directory to the destination host and run `orb machine import` against the copied path. Cloud-init data is host-specific and must be re-provisioned after import.

### What distinguishes Pro from the baseline runtime?

Pro adds per-machine resource caps enforced independently of host-wide limits, named VM templates with cloud-init provisioning, and priority access to the stable update channel. The core daemon, shared networking, and bidirectional shared folders remain identical across tiers, so existing `orb` CLI scripts continue to work unchanged.

### How is resource usage bounded on laptops running on battery?

Set `resources.cpus` and `resources.memory` in `config.yaml` to conservative ceilings and pair them with `autoStart: false`. Restart the daemon after changes; per-machine caps set at creation time take precedence over host-wide limits for that machine.

## Disclaimer

Orbstack Pro is distributed as a reference implementation for local Docker and Linux VM workflows on Windows 10/11. The bundled host service, tray application, `orb` CLI, guest kernel image, and default Docker context are provided on an as-is basis for evaluation and development use. No warranty, express or implied, is made regarding fitness for a particular purpose, uninterrupted operation, or data integrity across host migrations.

The runtime exercises elevated privileges: it registers a Windows host service, enables and manages virtualization components, and mounts host directories into Linux guests. Administrators should validate resource caps, shared-folder ownership mapping, and `autoStart` behavior against their organization's endpoint policy before wide deployment. Container and VM content is isolated from telemetry counters; enabling `telemetry.enabled` transmits anonymous usage metrics only.

Users are responsible for verifying that the Docker images, Linux distributions, cloud-init snippets, and third-party binaries they run inside Orbstack Pro comply with the licensing terms of their respective vendors. The product does not bundle or redistribute proprietary container images. Network behavior, including internal DNS resolution and forwarded sockets, operates within the host's existing firewall posture; no inbound ports are opened by default.

The `orb` CLI exposes machine and container lifecycle operations that can modify or delete persistent state under `%LOCALAPPDATA%\OrbStack\machines\`. Back up machine disk images and configuration files before running destructive subcommands. Exit codes documented in the command-line reference should be handled explicitly in automation pipelines.

Orbstack Pro is intended for local development and testing workloads. Production deployments, multi-tenant hosting, and scenarios requiring hardened isolation should use dedicated infrastructure rather than a developer workstation runtime. The maintainers accept no liability for data loss, service interruption, or policy violations arising from use outside these intended conditions. Feature availability may change between channels (`stable`, `beta`, `nightly`); pin a channel and version in managed environments.

## License

Orbstack Pro is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software for both personal and commercial purposes. The license requires that the original copyright notice and permission statement accompany any substantial portion of the software, ensuring attribution is preserved across derivative works.

Under the terms of this license, you may deploy Orbstack Pro across any number of Windows workstations within your organization, integrate the `orb` CLI into automated build pipelines, and adapt the configuration schema to internal provisioning standards without seeking additional authorization. The license imposes no restrictions on the number of containers or virtual machines instantiated through the runtime, nor on the environments in which the software is operated.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

Redistribution in source or binary form is permitted provided the copyright notice, the list of conditions, and the disclaimer are retained. Modified versions must be clearly marked as such and may not imply endorsement by the original authors. The license grants no rights to the OrbStack name or any associated trademarks beyond the attribution requirement described above.