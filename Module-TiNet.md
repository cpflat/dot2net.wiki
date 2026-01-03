# Module: TiNet

This page describes the TiNet module for dot2net.

## What is TiNet?

[TiNet](https://github.com/tinynetwork/tinet) (Tiny Network) is a lightweight container-based network emulation tool. It uses Docker containers connected via Linux network namespaces and veth pairs to create virtual network topologies.

- **GitHub**: [https://github.com/tinynetwork/tinet](https://github.com/tinynetwork/tinet)

## What dot2net Generates

The TiNet module generates `spec.yaml`, the specification file for TiNet:

```yaml
nodes:
  - name: r1
    image: quay.io/frrouting/frr:8.5.0
    interfaces:
      - { name: net0, type: direct, args: r2#net0 }
    sysctls:
      - sysctl: net.ipv4.ip_forward=1
    mounts:
      - { src: ./r1/frr.conf, dst: /etc/frr/frr.conf }

switches: []

node_configs:
  - name: r1
    cmds:
      - cmd: vtysh -b
```

### Generated Sections

| Section | Source | Description |
|---------|--------|-------------|
| `nodes` | DOT nodes | Node definitions with image, interfaces, mounts |
| `switches` | - | Switch definitions (if any) |
| `node_configs` | `startup` block | Commands to run on each node |

### Automatic Features

- **interfaces**: Automatically generated from DOT edge definitions
- **mounts**: Generated from [FileDefinitions](File-Output-and-Modules#file-definition) that have `path` set
- **cmds**: Generated from user-defined `startup` config block

## Required Parameters

Each non-virtual node must have this parameter defined:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `image` | Container image | `quay.io/frrouting/frr:8.5.0` |

Define this in your NodeClass:

```yaml
nodeclass:
  - name: router
    values:
      image: quay.io/frrouting/frr:8.5.0
```

## Optional: startup Config Block

The `startup` config block defines commands to run inside the container. This is used to generate the `cmds` section in `node_configs`.

```yaml
nodeclass:
  - name: router
    config:
      - name: startup
        template:
          - "vtysh -b"
          - "ip addr add {{ .ip_loopback }}/32 dev lo"
```

**Behavior:**
- If `startup` exists and is non-empty → `node_configs` entry is generated
- If `startup` is missing or empty → no `node_configs` entry for that node

## Optional: File Mounts

Files with `path` defined in FileDefinition are automatically mounted into containers:

```yaml
file:
  - name: frr.conf
    path: /etc/frr/frr.conf    # This triggers mount generation
  - name: daemons
    path: /etc/frr/daemons
```

**Generated mounts:**
```yaml
mounts:
  - { src: ./r1/frr.conf, dst: /etc/frr/frr.conf }
  - { src: ./r1/daemons, dst: /etc/frr/daemons }
```

## Complete Example

### input.yaml

```yaml
name: ospf_lab
module:
  - tinet
  - frr

file:
  - name: frr.conf
    path: /etc/frr/frr.conf
  - name: daemons
    path: /etc/frr/daemons

layer:
  - name: ip
    default_connect: true
    policy:
      - name: p2p
        range: 10.0.0.0/16
        prefix: 30

nodeclass:
  - name: router
    values:
      image: quay.io/frrouting/frr:8.5.0
    config:
      - file: frr.conf
        template:
          - "hostname {{ .name }}"
          - "!"
          - "router ospf"
          - " router-id {{ .ip_loopback }}"
      - file: daemons
        sourcefile: ./daemons
      - name: startup
        template:
          - "vtysh -b"
```

### input.dot

```dot
digraph {
  r1 [class="router"]
  r2 [class="router"]
  r1 -- r2
}
```

### Generated spec.yaml

```yaml
nodes:
  - name: r1
    image: quay.io/frrouting/frr:8.5.0
    interfaces:
      - { name: net0, type: direct, args: r2#net0 }
    sysctls:
      - sysctl: net.ipv4.ip_forward=1
    mounts:
      - { src: ./r1/frr.conf, dst: /etc/frr/frr.conf }
      - { src: ./r1/daemons, dst: /etc/frr/daemons }
  - name: r2
    image: quay.io/frrouting/frr:8.5.0
    interfaces:
      - { name: net0, type: direct, args: r1#net0 }
    sysctls:
      - sysctl: net.ipv4.ip_forward=1
    mounts:
      - { src: ./r2/frr.conf, dst: /etc/frr/frr.conf }
      - { src: ./r2/daemons, dst: /etc/frr/daemons }

switches: []

node_configs:
  - name: r1
    cmds:
      - cmd: vtysh -b
  - name: r2
    cmds:
      - cmd: vtysh -b
```

## Running the Lab

After generating files with dot2net:

```bash
# Generate configuration files
dot2net build -c input.yaml input.dot

# Deploy the lab
sudo tinet up -c spec.yaml | sudo sh -x

# Execute commands on nodes
sudo tinet conf -c spec.yaml | sudo sh -x

# Destroy the lab
sudo tinet down -c spec.yaml | sudo sh -x
```

## Comparison with Containerlab

| Feature | TiNet | Containerlab |
|---------|-------|--------------|
| Complexity | Simpler, lightweight | More features |
| Node types | Docker containers | Multiple kinds (SR Linux, cEOS, etc.) |
| Execution | Shell script output | Direct deployment |
| Interface naming | Configurable | Fixed pattern |

## See Also

- [File Output and Modules](File-Output-and-Modules) - General module concepts
- [Module: Containerlab](Module-Containerlab) - Alternative container-based platform
- [Module: FRR](Module-FRR) - FRR configuration helpers
- [YAML Configuration](YAML-Configuration) - Configuration reference
