# File Output and Modules

This page explains how dot2net generates output files and how modules integrate with user configurations.

## Overview

File output in dot2net involves three key concepts:

| Concept | Role |
|---------|------|
| **FileDefinition** | Defines file properties (name, path, output location) |
| **ConfigTemplate.file** | Associates a template with a file for output |
| **Module** | Provides file definitions and requires specific config blocks from user |

## File Definition

FileDefinitions declare output files with their properties:

```yaml
file:
  - name: frr.conf
    path: /etc/frr/frr.conf      # Container path (for bind mounts)

  - name: startup
    output: root                  # Output to lab root directory
    name_suffix: .startup         # Results in "r1.startup", "r2.startup"
```

### FileDefinition Fields

| Field | Description | Default |
|-------|-------------|---------|
| `name` | File identifier (referenced by ConfigTemplate.file) | Required |
| `path` | Target path inside container (used for bind mounts) | "" |
| `scope` | `network` or `node` - determines file generation scope | `node` |
| `output` | `root` or `node` - output directory location | Inferred from scope |
| `name_prefix` | Prefix for output filename | "" |
| `name_suffix` | Suffix for output filename | "" |

### Output Location Control

The `output` field controls where files are placed:

```
output_directory/
├── topo.yaml              # scope: network (always in root)
├── r1.startup             # scope: node, output: root
├── r2.startup             # scope: node, output: root
├── r1/
│   └── frr.conf           # scope: node, output: node (default)
└── r2/
    └── frr.conf
```

**Examples:**

```yaml
file:
  # Traditional: node config in subdirectory
  - name: frr.conf
    path: /etc/frr/frr.conf
    # output: node (default for node scope)

  # Kathara-style: startup files in root with node name
  - name: startup
    output: root
    name_suffix: .startup
    # Results: r1.startup, r2.startup in root

  # Network-scope file (always in root)
  - name: topo.yaml
    scope: network
```

### Filename Generation

When `name_prefix` or `name_suffix` is set, the filename is constructed as:

```
{name_prefix}{object_name}{name_suffix}
```

| Configuration | Object | Result |
|---------------|--------|--------|
| `name_suffix: .startup` | r1 | r1.startup |
| `name_prefix: config_` | r1 | config_r1 |
| `name_prefix: init_, name_suffix: .sh` | r1 | init_r1.sh |

If neither prefix nor suffix is set, the `name` field is used as the filename.

## ConfigTemplate and File Output

A ConfigTemplate generates output to a file when it has a `file` attribute:

```yaml
nodeclass:
  - name: router
    config:
      - name: frr_config
        file: frr.conf           # Output to this file
        template:
          - "hostname {{ .name }}"
          - "!"
```

### File Generation Rules

A file is generated for an object only if:

1. The object has a ConfigTemplate with matching `file` attribute
2. The ConfigTemplate conditions are satisfied ([required_params](YAML-Configuration#conditional-template-output-required_params), class conditions, etc.)

This means different nodes can generate different sets of files based on their class configurations.

## Module System

Modules extend dot2net with platform-specific functionality. They:

1. **Define output files** (FileDefinition)
2. **Provide internal templates** for platform-specific output
3. **Require specific config blocks** from user configurations

### How Modules Work

```
User Configuration          Module (e.g., containerlab)
─────────────────          ─────────────────────────────
nodeclass:                  Defines: topo.yaml file
  - name: router            Provides: node entry template
    config:                 Requires: "startup" config block
      - name: startup  ──────────────────────────────────►  Uses in exec section
        template: [...]
```

### Module-User Contract

Modules establish a contract with user configurations:

| Module Provides | User Provides |
|-----------------|---------------|
| File definitions (e.g., topo.yaml) | Required config blocks (e.g., startup) |
| Platform-specific templates | Node parameters (e.g., image, kind) |
| Automatic file mounting | File definitions for bind mounts |

## Example: Containerlab Module

The containerlab module generates `topo.yaml` for [Containerlab](https://containerlab.dev/).

### Module Requirements

| Requirement | Description |
|-------------|-------------|
| `image` parameter | Container image for each node |
| `kind` parameter | Containerlab node kind (linux, etc.) |
| `startup` config block | Commands to run in container (optional) |

### User Configuration

```yaml
module:
  - containerlab

file:
  - name: frr.conf
    path: /etc/frr/frr.conf    # Bind mount target

nodeclass:
  - name: router
    values:
      image: quay.io/frrouting/frr:8.5.0
      kind: linux
    config:
      - file: frr.conf
        template:
          - "hostname {{ .name }}"

      # This "startup" block is used by containerlab module
      - name: startup
        template:
          - "vtysh -b"
```

### Generated topo.yaml

```yaml
name: mylab
topology:
  nodes:
    r1:
      kind: linux
      image: quay.io/frrouting/frr:8.5.0
      binds:
        - r1/frr.conf:/etc/frr/frr.conf
      exec:
        - vtysh -b
    r2:
      kind: linux
      image: quay.io/frrouting/frr:8.5.0
      binds:
        - r2/frr.conf:/etc/frr/frr.conf
      exec:
        - vtysh -b
  links:
    - endpoints: [r1:net0, r2:net0]
```

### Conditional Sections

The containerlab module uses [required_params](YAML-Configuration#conditional-template-output-required_params) internally:

- **binds section**: Only output if node has files with `path` defined
- **exec section**: Only output if `startup` config block exists and is non-empty

This means nodes without startup commands won't have empty `exec:` sections.

## Example: TiNet Module

The TiNet module generates `spec.yaml` for [TiNet](https://github.com/tinynetwork/tinet).

Similar to containerlab, it:
- Requires `image` parameter
- Uses `startup` config block for `cmds` section
- Generates bind mounts from FileDefinitions with `path`

## Available Modules

| Module | Output File | Required Parameters | Optional Blocks |
|--------|-------------|---------------------|-----------------|
| [containerlab](Module-Containerlab) | topo.yaml | image, kind | startup |
| [tinet](Module-TiNet) | spec.yaml | image | startup |
| [frr](Module-FRR) | (none) | - | - |

For detailed documentation on each module, see the individual module pages.

## See Also

- [Module: Containerlab](Module-Containerlab) - Containerlab integration details
- [Module: TiNet](Module-TiNet) - TiNet integration details
- [Module: FRR](Module-FRR) - FRR FormatStyle helpers
- [YAML Configuration - Files Configuration](YAML-Configuration#files-configuration)
- [YAML Configuration - Module Configuration](YAML-Configuration#module-configuration)
- [Architecture Overview - Module System](Architecture-Overview#module-system)
