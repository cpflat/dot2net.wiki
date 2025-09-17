# dot2net Wiki

**dot2net** implements **Topology-driven Configuration**, a revolutionary approach that separates network topology from generalized configuration settings. Instead of manually editing multiple device configurations when adding a single router, dot2net generates all required configuration files from a simple topology graph (DOT) and reusable configuration templates (YAML).

## 🚀 Quick Start

### Prerequisites

**For building dot2net:**
- Go 1.23+ OR Docker

**For deploying generated networks:**
- **Using Containerlab/TiNET**: Linux environment with Docker and sudo privilege
- **Manual deployment**: Any environment (dot2net generates config files only)

**Deployment platforms (choose one):**
- [Containerlab](https://containerlab.dev/) - container-based network labs
- [TiNET](https://github.com/tinynetwork/tinet) - Linux namespace-based emulation
- Manual deployment to physical/virtual equipment

### Installation & Basic Usage

```bash
# 1. Build dot2net
go build .
# or with Docker: docker run --rm -i -v $PWD:/v -w /v golang:1.23.4 go build -buildvcs=false

# 2. Navigate to a tutorial scenario
cd tutorial/

# 3. Generate configuration files
dot2net build -c ./input.yaml ./input.dot
# This creates: r1/, r2/, r3/ directories + topo.yaml + spec.yaml

# 4a. Deploy with Containerlab
sudo containerlab deploy --topo topo.yaml
# Test connectivity: docker exec -it clab-tutorial-r1 ping <r3_ip>
# Cleanup: sudo containerlab destroy --topo topo.yaml

# 4b. Or deploy with TiNET
tinet up -c spec.yaml | sudo sh -x
tinet conf -c spec.yaml | sudo sh -x
# Cleanup: tinet down -c spec.yaml | sudo sh -x
```

### Understanding dot2net Files

- **`input.dot`**: Network topology in DOT language (Graphviz format)
- **`input.yaml`**: Configuration templates, IP policies, and class definitions
- **Generated files**: Node-specific config directories + platform deployment files

**Example topology (`input.dot`):**
```dot
digraph {
    r1 [xlabel="router"];
    r2 [xlabel="router"];
    r3 [xlabel="router"];

    r1 -> r2 [dir="none"];
    r2 -> r3 [dir="none"];
}
```

## 📖 Documentation

### **Core Documentation**
- [Basic Concepts](Basic-Concepts) - Topology-driven configuration principles and architecture
- [DOT File Syntax](DOT-File-Syntax) - Network topology definition using DOT language
- [YAML Configuration](YAML-Configuration) - Configuration templates and class system
- [Command Reference](Command-Reference) - Complete command-line interface reference

### **Best Practices & Advanced Usage**
- [Best Practices](Best-Practices) - Design principles, scalability, and maintainability
<!-- - [Template System](Template-System) - Template syntax, variables, and conditionals -->
<!-- - [Module System](Module-System) - TiNET, Containerlab, and custom modules -->
<!-- - [Example Scenarios](Example-Scenarios) - Real-world scenarios (OSPF, BGP, VXLAN, etc.) -->
<!-- - [Advanced Features](Advanced-Features) - Cross-object references, custom modules, etc. -->
<!-- - [Troubleshooting](Troubleshooting) - Common issues and solutions -->

<!-- ### **Development & Integration** -->
<!-- - [Module Development](Module-Development) - Creating custom modules for platforms -->
<!-- - [CI/CD Integration](CI-CD-Integration) - Automated network deployment pipelines -->
<!-- - [API Integration](API-Integration) - Programmatic usage and automation -->

## 🔧 Developer Documentation

### **Architecture**
<!-- - [Architecture Overview](Architecture-Overview) - System design overview -->
<!-- - [Code Structure](Code-Structure) - Directory structure and main packages -->
<!-- - [Data Flow](Data-Flow) - DOT parsing → Model building → Config generation -->
<!-- - [Module Architecture](Module-Architecture) - Module system design -->

### **Internal Implementation**
<!-- - [Config Generation](Config-Generation) - Configuration generation engine details -->
<!-- - [Dependency Processing](Dependency-Processing) - Dependency resolution algorithm -->
<!-- - [Template Engine](Template-Engine) - Template processing implementation -->
<!-- - [Conflict Detection](Conflict-Detection) - Class conflict detection system -->

### **Development & Testing**
<!-- - [Development Setup](Development-Setup) - Setting up development environment -->
<!-- - [Testing Guide](Testing-Guide) - Running tests and creating new tests -->
<!-- - [Contributing](Contributing) - How to contribute to the project -->
<!-- - [Release Process](Release-Process) - Release procedures -->

### **Reference**
<!-- - [API Reference](API-Reference) - Key functions and structures reference -->
<!-- - [Large Scale Networks](Large-Scale-Networks) - Performance considerations -->
<!-- - [Roadmap](Roadmap) - Future plans and TODO items -->

## 🌟 Key Features

- **Automatic Parameter Assignment**: IP addresses, interface names, and other parameters
- **Flexible Class System**: Reusable node, interface, connection, and group configurations
- **Template-Based Configuration**: Generate any configuration format using Go templates
- **Multi-Platform Support**: TiNET and Containerlab emulation platforms
- **Conflict Detection**: Intelligent detection and reporting of configuration conflicts
- **Scalable Design**: Handle large networks with hundreds of nodes and connections

## 📋 Supported Platforms

- **[TiNET](https://github.com/tinynetwork/tinet)**: Linux namespace-based network emulation
- **[Containerlab](https://containerlab.dev/)**: Container-based network labs

## 🤝 Community

- **GitHub**: [https://github.com/cpflat/dot2net](https://github.com/cpflat/dot2net)
- **Issues**: Report bugs and request features
- **Discussions**: Ask questions and share experiences

---

## About This Wiki

*This wiki documentation has been primarily generated using AI assistance ([Claude Code](https://claude.ai/code)) to provide comprehensive and up-to-date information about dot2net. The content is continuously being updated and improved. If you find missing information or have suggestions, please feel free to contribute!*

## License

This documentation is part of the dot2net project and is licensed under the [Apache License 2.0](https://github.com/cpflat/dot2net/blob/master/LICENSE).

```
Copyright 2022 Satoru Kobayashi

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
