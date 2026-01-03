# dot2net Wiki

Welcome to the **dot2net** documentation. dot2net implements **Topology-driven Configuration** that separates network topology from configuration settings, automatically generating all device configurations from a simple topology graph (DOT) and reusable templates (YAML).

## 📖 Documentation

### **Getting Started**
- [Tutorial](Tutorial) - Installation, basic usage, and first steps with dot2net

### **Core Documentation**
- [Basic Concepts](Basic-Concepts) - Topology-driven configuration principles and architecture
- [DOT File Syntax](DOT-File-Syntax) - Network topology definition using DOT language
- [YAML Configuration](YAML-Configuration) - Configuration templates and class system
- [Command Reference](Command-Reference) - Complete command-line interface reference

### **Best Practices & Advanced Usage**
- [Best Practices](Best-Practices) - Design principles, scalability, and maintainability
- [Template System](Template-System) - Template syntax, variables, and conditionals
- [Parameter Generation](Parameter-Generation) - IP assignment, param_rule, and Value class
- [File Output and Modules](File-Output-and-Modules) - File generation control and module integration
  - [Module: Containerlab](Module-Containerlab) - Containerlab topo.yaml generation
  - [Module: TiNet](Module-TiNet) - TiNet spec.yaml generation
  - [Module: FRR](Module-FRR) - FRR configuration helpers
<!-- - [Example Scenarios](Example-Scenarios) - Real-world scenarios (OSPF, BGP, VXLAN, etc.) -->
<!-- - [Advanced Features](Advanced-Features) - Cross-object references, custom modules, etc. -->
<!-- - [Troubleshooting](Troubleshooting) - Common issues and solutions -->

<!-- ### **Development & Integration** -->
<!-- - [Module Development](Module-Development) - Creating custom modules for platforms -->
<!-- - [CI/CD Integration](CI-CD-Integration) - Automated network deployment pipelines -->
<!-- - [API Integration](API-Integration) - Programmatic usage and automation -->

## 🔧 Developer Documentation

### **Architecture**
- [Architecture Overview](Architecture-Overview) - System design, interfaces, and data structures
<!-- - [Code Structure](Code-Structure) - Directory structure and main packages -->
<!-- - [Data Flow](Data-Flow) - DOT parsing → Model building → Config generation -->
<!-- - [Module Architecture](Module-Architecture) - Module system design -->

### **Internal Implementation**
- [NetworkModel Design](NetworkModel-Design) - Network model objects and interfaces
- [FormatStyle Design](FormatStyle-Design) - Two-phase formatting system (Format/Merge)
<!-- - [Config Generation](Config-Generation) - Configuration generation engine details -->
<!-- - [Dependency Processing](Dependency-Processing) - Dependency resolution algorithm -->
<!-- - [Template Engine](Template-Engine) - Template processing implementation -->
<!-- - [Conflict Detection](Conflict-Detection) - Class conflict detection system -->

### **Development & Testing**
- [Development Guide](Development-Guide) - Building, testing, and releasing dot2net
<!-- - [Contributing](Contributing) - How to contribute to the project -->

### **Reference**
<!-- - [API Reference](API-Reference) - Key functions and structures reference -->
<!-- - [Large Scale Networks](Large-Scale-Networks) - Performance considerations -->
<!-- - [Roadmap](Roadmap) - Future plans and TODO items -->

## 🤝 Community

- **GitHub**: [https://github.com/cpflat/dot2net](https://github.com/cpflat/dot2net)
- **Issues**: Report bugs and request features
- **Discussions**: Ask questions and share experiences

## 📚 Academic Publications

dot2net has been published and demonstrated in peer-reviewed academic venues:

### IEEE Transactions on Network and Service Management (2025)
**"Topology-Driven Configuration of Emulation Networks With Deterministic Templating"**
*Satoru Kobayashi, Ryusei Shiiba, Shinsuke Miwa, Toshiyuki Miyachi, Kensuke Fukuda*
[DOI: 10.1109/TNSM.2025.3582212](https://doi.org/10.1109/TNSM.2025.3582212)

### CNSM 2023
**"dot2net: A Labeled Graph Approach for Template-Based Configuration of Emulation Networks"**
*Satoru Kobayashi, Ryusei Shiiba, Ryosuke Miura, Shinsuke Miwa, Toshiyuki Miyachi, Kensuke Fukuda*
[DOI: 10.23919/CNSM59352.2023.10327865](https://doi.org/10.23919/CNSM59352.2023.10327865)

### Citation Information

If you use dot2net in your research, please consider citing our work:

```bibtex
@article{Kobayashi_dot2net2025,
    author={Kobayashi, Satoru and Shiiba, Ryusei and Miwa, Shinsuke and Miyachi, Toshiyuki and Fukuda, Kensuke},
    journal={IEEE Transactions on Network and Service Management},
    title={Topology-Driven Configuration of Emulation Networks With Deterministic Templating},
    volume={22},
    number={5},
    pages={3933-3946},
    year={2025},
    doi={10.1109/TNSM.2025.3582212}
}

@inproceedings{Kobayashi_dot2net2023,
    author={Kobayashi, Satoru and Shiiba, Ryusei and Miura, Ryosuke and Miwa, Shinsuke and Miyachi, Toshiyuki and Fukuda, Kensuke},
    booktitle={19th International Conference on Network and Service Management (CNSM)},
    title={dot2net: A Labeled Graph Approach for Template-Based Configuration of Emulation Networks},
    pages={1-9},
    year={2023},
    doi={10.23919/CNSM59352.2023.10327865}
}
```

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
