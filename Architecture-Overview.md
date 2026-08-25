# Architecture Overview

This page provides a technical overview of dot2net's internal architecture for developers who want to understand or contribute to the codebase.

## Package Structure

```
dot2net/
├── main.go, commands.go     # CLI entry points (urfave/cli)
├── pkg/
│   ├── model/               # Core build logic
│   │   ├── model.go         # NetworkModel construction and config generation
│   │   ├── diagram.go       # DOT file parsing (gographviz wrapper)
│   │   ├── format.go        # Config block formatting and assembly
│   │   ├── format_net.go    # Network address formatting
│   │   ├── address.go       # IP address assignment
│   │   ├── parameter.go     # Parameter generation
│   │   ├── dependency.go    # Dependency graph processing
│   │   ├── aggregate.go     # Aggregating connections that cross machines
│   │   ├── boundary.go      # Classifying the connections that cross them
│   │   ├── worker.go        # The machines a lab is spread over
│   │   ├── outputfiles.go   # Which files a build would write
│   │   ├── diagram.go       # Reading the DOT file
│   │   └── module.go        # Module loading
│   ├── types/               # Core data structures
│   │   ├── object.go        # Network model objects and interfaces
│   │   ├── namespace.go     # Relative namespace construction
│   │   └── config.go        # Configuration structures (YAML mapping)
│   └── visual/              # Visualization features
│       ├── data.go          # Graph data structures for visualization
│       └── dot.go           # DOT output generation for visual command
└── mod/                     # Modules
    ├── builtin/             # Built-in format definitions
    ├── assert/              # Checks the expectations a topology states
    ├── frr/                 # FRRouting support
    ├── containerlab/        # Containerlab support
    ├── tinet/               # TiNET support
    └── kathara/             # Kathara support
```

## Processing Flow

```
DOT File + YAML Config
        ↓
   [1] Parse DOT (Diagram)
        ↓
   [2] Load Config + Modules
        ↓
   [3] Build NetworkModel
        ├── Create objects (Node, Interface, Connection, Group)
        ├── Apply class labels
        ├── Assign IP addresses
        └── Generate parameters
        ↓
   [4] Build ConfigFiles
        ├── Process ConfigTemplates
        ├── Format config blocks
        └── Assemble into files
        ↓
   Output Files
```

## Core Components

### NetworkModel

The `NetworkModel` is the central data structure that represents the parsed network topology. It contains all network objects (nodes, interfaces, connections, groups) with their computed parameters.

See [NetworkModel Design](NetworkModel-Design) for detailed documentation.

### Configuration System

The `Config` struct (`pkg/types/config.go`) maps directly to YAML configuration files and contains:

- **Class definitions**: NodeClass, InterfaceClass, ConnectionClass, GroupClass, SegmentClass
- **FormatStyles**: Text formatting rules for config generation
- **FileDefinitions**: Output file specifications
- **Layers**: Network layer definitions (L2, L3, etc.)

Each class type defines:
- **ConfigTemplates**: Templates for generating configuration blocks
- **Parameters**: Required parameter flags
- **IPPolicy**: IP address assignment policies
- **Values**: Static parameter values

### Module System

Modules extend dot2net with platform-specific functionality:

| Module | Purpose |
|--------|---------|
| `builtin` | Built-in format definitions (always loaded) |
| `frr` | FRRouting configuration (adds FRRVtyshCLI format) |
| `containerlab` | Containerlab topology generation |
| `tinet` | TiNET configuration generation |
| `kathara` | Kathara `lab.conf` generation |
| `assert` | Checks that classes the topology expects really are applied |

Modules are loaded based on the `module:` field in YAML configuration and can:
- Add FormatStyles and class definitions
- Generate platform-specific parameters
- Validate configuration requirements

### DOT File Processing

The `Diagram` struct (`pkg/model/diagram.go`) wraps the gographviz library to parse DOT files.

**Note**: dot2net uses a [forked version of gographviz](https://github.com/cpflat/gographviz) that relaxes DOT syntax restrictions, allowing custom attributes like `headclass` that are not part of the standard DOT specification.

DOT attributes are parsed into:
- **Class labels**: Applied as object classes (e.g., `router`, `ospf`)
- **Place labels**: `@name` - Creates globally-accessible parameter namespace
- **Value labels**: `key=value` - Direct parameter assignment
- **Relational labels**: `type#class` - References to other class types

## See Also

### Developer Documentation
- [NetworkModel Design](NetworkModel-Design) - Network model objects and interfaces
- [FormatStyle Design](FormatStyle-Design) - Two-phase formatting system
- [Development Guide](Development-Guide) - Building, testing, and releasing

### User Documentation
- [Basic Concepts](Basic-Concepts) - Topology-driven configuration principles
- [YAML Configuration](YAML-Configuration) - Configuration syntax reference
- [DOT File Syntax](DOT-File-Syntax) - Network topology definition
