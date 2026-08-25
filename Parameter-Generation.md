# Parameter Generation

This page explains how dot2net automatically generates and assigns parameters to network objects.

## Overview

dot2net automatically generates various parameters to ensure consistent and error-free network configurations:

1. **Built-in Parameters**: Object naming, IP addresses, interface names
2. **User-defined Parameters**: Custom parameters via `param_rule`

## Built-in Parameter Generation

### Object Naming

Each object automatically receives a `name` parameter:

| Object Type | Naming Source |
|-------------|---------------|
| Node | DOT node ID |
| Interface | Auto-generated (e.g., `eth0`, `eth1`) |
| Connection | Auto-generated from connected nodes |
| Group | DOT subgraph ID |

### IP Address Assignment

IP addresses are automatically assigned **per layer** in a two-stage process:

#### Stage 1: Network Segment Assignment

First, dot2net identifies network segments by traversing connections:
- Interfaces that are **layer-aware** (have IP policy) form segment boundaries
- All interfaces in a segment share the same network prefix

Then, network prefixes are assigned to segments from the IP policy pool:

```yaml
layer:
  - name: ip
    policy:
      - name: default
        range: 192.168.0.0/16
        prefix: 24           # Each segment gets a /24 block
```

#### Stage 2: IP Address Assignment

Within each segment, individual IP addresses are assigned to interfaces:
- Addresses are allocated sequentially from the segment's prefix
- Network address and broadcast address are skipped (IPv4)

#### ValueLabel Reservation

**Use it when an address has to be a particular one** — a peer that something
outside the lab is configured to reach, or an address that appears in a document you
are reproducing. Everything else is still assigned around what you fixed.

A value label names the parameter and its value. The parameter is the one the layer
generates, so a layer called `ip` reserves with `ip_net` and `ip_addr`:

```dot
// the segment's prefix, on the edge
r1 -> r2 [dir="none", class="ip_net=10.9.0.0/24"];

// one end's address, on that end's label
r1 -> r2 [dir="none", class="ip_net=10.9.0.0/24", taillabel="ip_addr=10.9.0.77"];
```

The reserved address has to fall inside the segment's prefix; dot2net says
`inconsistent specification of ip address` if it does not. `example/address_reservation`
reserves a prefix per link this way.

- **Network reservation**: The segment uses the specified prefix instead of auto-allocation
- **Address reservation**: The specified address is reserved; other interfaces in the segment avoid it
- **Consistency check**: All reservations in a segment must be consistent

#### Generated Parameters

**The prefix is the layer's name.** A layer called `ip` gives `ip_addr`; call it
`ipv4` and the same parameters arrive as `ipv4_addr`. There is no fixed `ipv4_`
or `ipv6_` — the name is yours to choose, and the parameters follow it.

| Parameter | Description | Example (layer named `ip`) |
|-----------|-------------|---------|
| `<layer>_addr` | Interface IP address | `ip_addr` = `192.168.1.1` |
| `<layer>_plen` | Prefix length | `ip_plen` = `24` |
| `<layer>_net` | Network address | `ip_net` = `192.168.1.0/24` |
| `<layer>_loopback` | Node's loopback address | `ip_loopback` = `10.0.255.1` |

`dot2net params` prints the real names for a topology, which is the reliable way to
check them.

See [Template System - Namespace](Template-System#namespace) for accessing these in templates.

### Cross-Object References

Related object parameters are accessible via prefixes (`node_`, `conn_`, `opp_`, etc.).

See [Template System - Namespace](Template-System#namespace) for details.

## User-defined Parameters (param_rule)

The [`param_rule` section](YAML-Configuration#parameter-rules) allows defining custom parameter generation rules.

### Two Modes

**One value per object, or several.** A router has one AS number — that is
distribute. A switch has one VLAN configuration per VLAN it carries, and a
router one static route per destination — that is attach, which brings objects
into being so that a template can be written once for one of them.

| Mode | Description | Use Case |
|------|-------------|----------|
| `distribute` (default) | One value per object | Sequential numbering, unique IDs |
| `attach` | Multiple Values per object | VLAN lists, route tables |

## Distribute Mode (Default)

Distributes parameters across objects, one value per object.

### Basic Syntax

```yaml
param_rule:
  - name: vlan_id
    # mode: distribute  # default, can be omitted
    assign: segment     # "object" (default), "segment", "connection"
    layer: ip           # Required when assign: "segment"
    type: integer       # "integer" (default) or "file"
    min: 100
    max: 999
    header: vlan
    footer: ""
```

### Assignment Scope

**What counts as "the same" thing, for the purpose of getting the same value.**
Both ends of a link need one VLAN id between them, not two; everything on a
shared segment needs the same one. Saying which is what `assign` does.

| Assign | Behavior |
|--------|----------|
| `object` (default) | Unique value per object |
| `segment` | Same value for all interfaces in a network segment |
| `connection` | Same value for both ends of a connection |

### Source Types

#### Integer Type (default)

Generates sequential numbers:

```yaml
param_rule:
  - name: as_number
    type: integer
    min: 65001
    max: 65100
    header: ""
    footer: ""
```

Result: `65001`, `65002`, `65003`, ...

#### File Type

Reads values from a file (one value per line):

```yaml
param_rule:
  - name: hostname
    type: file
    sourcefile: ./hostnames.txt
```

**hostnames.txt:**
```
router-tokyo
router-osaka
router-nagoya
```

Result: First object gets `router-tokyo`, second gets `router-osaka`, etc.

#### Values a module works out

Some Value lists cannot be written down because only the platform knows them —
the files containerlab has to bind-mount into a node, for instance, which follow
from what the topology asked to have placed there. A rule can name a generator a
module publishes instead of a source:

```yaml
param_rule:
  - name: clab_binds
    generator: clab.filemounts
```

The name is the module's — `<module>.<generator>`. containerlab publishes
`clab.filemounts` (the files to bind into a node), `clab.collectfiles` (the ones
to copy back out) and `clab.copyfiles` (the ones to place inside it). Most
topologies never write one: the modules that need these rules add them
themselves.

### Usage in Classes

Reference in class definition via `params`:

```yaml
interfaceclass:
  - name: trunk
    params: [vlan_id]
    config:
      - name: vlan_config
        template:
          - "switchport trunk allowed vlan {{ .vlan_id }}"
```

## Attach Mode (Value Class)

Attaches multiple parameter sets (Values) to a single object.

### Basic Syntax

```yaml
param_rule:
  - name: vlan_ids
    mode: attach
    source:
      type: range    # "range", "sequence", "list", "file"
      start: 100
      end: 102
    param_format:
      vlan_id: "{{ .value }}"
    config:
      - name: vlan_entry
        template:
          - "vlan {{ .vlan_id }}"
```

### Source Types

#### range

Generates integer sequence:

```yaml
source:
  type: range
  start: 100
  end: 103    # exclusive: generates 100, 101, 102
```

Generated Values (before param_format):
```
[
  { "value": "100", "index": "0" },
  { "value": "101", "index": "1" },
  { "value": "102", "index": "2" }
]
```

#### sequence

Same as range (for compatibility):

```yaml
source:
  type: sequence
  start: 1
  end: 5
```

#### list

Explicit value list with multiple parameters per Value:

```yaml
source:
  type: list
  values:
    - { network: "10.0.0.0/8", gateway: "192.168.1.1", metric: "100" }
    - { network: "172.16.0.0/12", gateway: "192.168.1.2", metric: "200" }
```

Generated Values:
```
[
  { "network": "10.0.0.0/8", "gateway": "192.168.1.1", "metric": "100", "index": "0" },
  { "network": "172.16.0.0/12", "gateway": "192.168.1.2", "metric": "200", "index": "1" }
]
```

#### file

Reads values from a file. The format is auto-detected from the file extension, or can be explicitly specified.

**Supported Formats:**

| Extension | Format | Description |
|-----------|--------|-------------|
| `.yaml`, `.yml` | yaml | YAML array of objects |
| `.json` | json | JSON array of objects |
| `.csv` | csv | CSV with header row |
| other | text | One value per line (default) |

**Text format (default):**

```yaml
source:
  type: file
  file: ./vlans.txt
```

**vlans.txt:**
```
100
101
102
```

Generated Values:
```
[
  { "value": "100", "index": "0" },
  { "value": "101", "index": "1" },
  { "value": "102", "index": "2" }
]
```

**YAML format:**

```yaml
source:
  type: file
  file: ./routes.yaml
```

**routes.yaml:**
```yaml
- network: "10.0.0.0/8"
  gateway: "192.168.1.1"
- network: "172.16.0.0/12"
  gateway: "192.168.1.2"
```

Generated Values:
```
[
  { "network": "10.0.0.0/8", "gateway": "192.168.1.1", "index": "0" },
  { "network": "172.16.0.0/12", "gateway": "192.168.1.2", "index": "1" }
]
```

**JSON format:**

```yaml
source:
  type: file
  file: ./routes.json
```

**routes.json:**
```json
[
  {"network": "10.0.0.0/8", "gateway": "192.168.1.1"},
  {"network": "172.16.0.0/12", "gateway": "192.168.1.2"}
]
```

**CSV format:**

```yaml
source:
  type: file
  file: ./routes.csv
```

**routes.csv:**
```csv
network,gateway,metric
10.0.0.0/8,192.168.1.1,100
172.16.0.0/12,192.168.1.2,200
```

Generated Values:
```
[
  { "network": "10.0.0.0/8", "gateway": "192.168.1.1", "metric": "100", "index": "0" },
  { "network": "172.16.0.0/12", "gateway": "192.168.1.2", "metric": "200", "index": "1" }
]
```

**Explicit format override:**

Use `format` to override auto-detection:

```yaml
source:
  type: file
  file: ./data.txt
  format: yaml    # Parse as YAML despite .txt extension
```

### Parameter Formatting (param_format)

The `param_format` field formats source values into Value parameters:

```yaml
param_rule:
  - name: vlans
    mode: attach
    source:
      type: range
      start: 100
      end: 103
    param_format:
      vlan_id: "{{ .value }}"
      vlan_name: "VLAN{{ .value }}"
```

Result:
```
[
  { "vlan_id": "100", "vlan_name": "VLAN100", "index": "0" },
  { "vlan_id": "101", "vlan_name": "VLAN101", "index": "1" },
  { "vlan_id": "102", "vlan_name": "VLAN102", "index": "2" }
]
```

### Config Block Generation

Each Value generates its own config block via `config`:

```yaml
param_rule:
  - name: vlans
    mode: attach
    source:
      type: list
      values:
        - { id: "100", name: "mgmt" }
        - { id: "101", name: "data" }
    config:
      - name: vlan_entry
        template:
          - "vlan {{ .id }}"
          - " name {{ .name }}"
```

Generated config blocks:
```
vlan 100
 name mgmt
vlan 101
 name data
```

### Referencing Values in Class Templates

Use `values_` prefix to embed aggregated Value config blocks:

```yaml
nodeclass:
  - name: switch
    params: [vlans]
    config:
      - file: switch.conf
        template:
          - "! VLAN Configuration"
          - "{{ .values_vlan_entry }}"
```

Output:
```
! VLAN Configuration
vlan 100
 name mgmt
vlan 101
 name data
```

## Complete Examples

### Example 1: VLAN Assignment per Segment

```yaml
param_rule:
  - name: vlan_id
    assign: segment
    layer: ip
    min: 100
    header: ""

interfaceclass:
  - name: access_port
    params: [vlan_id]
    config:
      - name: port_config
        template:
          - "switchport mode access"
          - "switchport access vlan {{ .vlan_id }}"
```

### Example 2: Static Routes with Attach Mode

```yaml
param_rule:
  - name: static_routes
    mode: attach
    source:
      type: list
      values:
        - { network: "10.0.0.0/8", gateway: "192.168.1.1" }
        - { network: "172.16.0.0/12", gateway: "192.168.1.2" }
        - { network: "0.0.0.0/0", gateway: "192.168.1.254" }
    config:
      - name: route_entry
        template:
          - "ip route {{ .network }} {{ .gateway }}"

nodeclass:
  - name: router
    params: [static_routes]
    config:
      - file: router.conf
        template:
          - "! Routing Configuration"
          - "{{ .values_route_entry }}"
```

### Example 3: Reading VLANs from File

```yaml
param_rule:
  - name: allowed_vlans
    mode: attach
    source:
      type: file
      file: ./allowed_vlans.txt
    param_format:
      vlan_id: "{{ .value }}"
    config:
      - name: vlan_permit
        format: comma_list
        template:
          - "{{ .vlan_id }}"

interfaceclass:
  - name: trunk_port
    params: [allowed_vlans]
    config:
      - name: trunk_config
        template:
          - "switchport mode trunk"
          - "switchport trunk allowed vlan {{ .values_vlan_permit }}"
```

**allowed_vlans.txt:**
```
100
101
200
```

Output:
```
switchport mode trunk
switchport trunk allowed vlan 100,101,200
```

The `format: comma_list` option uses [FormatStyle](FormatStyle-Design) to join values with commas.

## Summary: Choosing the Right Approach

| Topology | Mode | Type/Source |
|----------|------|-------------|
| Unique ID per object | distribute | integer |
| Same value per segment | distribute (assign: segment) | integer |
| Names from file | distribute | file |
| Multiple VLANs per switch | attach | range or list |
| Static routes per router | attach | list |
| Dynamic list from file | attach | file |
