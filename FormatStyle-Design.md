# FormatStyle Design

## Overview

`FormatStyle` (formerly `FileFormat`) controls how configuration blocks are formatted and merged in dot2net. It uses a clear two-phase approach:

1. **Format Phase**: Individual config blocks are formatted with prefixes/suffixes
2. **Merge Phase**: Multiple formatted blocks are combined together

This design ensures that formatting is applied exactly once, avoiding the double-formatting issues that existed in earlier versions.

## FormatStyle Structure

```go
type FormatStyle struct {
    Name string

    // Format Phase (applied to individual config blocks)
    FormatLinePrefix     string  // Prefix added to each line
    FormatLineSuffix     string  // Suffix added to each line
    FormatLineSeparator  string  // Separator between lines
    FormatBlockPrefix    string  // Prefix added to entire block
    FormatBlockSuffix    string  // Suffix added to entire block

    // Merge Phase (applied when combining multiple blocks)
    MergeBlockSeparator  string  // Separator between blocks
    MergeResultPrefix    string  // Prefix added to entire merged result
    MergeResultSuffix    string  // Suffix added to entire merged result

    // Legacy fields (v0.6.x compatibility, removed in v0.7.0)
    LinePrefix     string  // Falls back to FormatLinePrefix
    LineSuffix     string  // Falls back to FormatLineSuffix
    LineSeparator  string  // Falls back to FormatLineSeparator
    BlockPrefix    string  // Falls back to FormatBlockPrefix
    BlockSuffix    string  // Falls back to FormatBlockSuffix
    BlockSeparator string  // Falls back to MergeBlockSeparator
}
```

## Two-Phase Processing

**Why two phases and not one:** the punctuation inside a block and the
punctuation between blocks are different things, and a single pass cannot tell
them apart. FRR ends a block with `!` but joins blocks with a newline;
containerlab indents every line but joins with a comma. Applying one set of
rules twice, or the wrong set at the wrong moment, is what produced the doubled
formatting this design replaced.

### Format Phase

The Format Phase processes a single config block (template output) and applies line-level and block-level formatting:

```
Input: ["router ospf", "network 10.0.1.0/24 area 0"]

Step 1 - formatConfigLines():
  ├─ Split into lines: ["router ospf", "network 10.0.1.0/24 area 0"]
  ├─ Apply to each line: FormatLinePrefix + line + FormatLineSuffix
  └─ Join with: FormatLineSeparator

  Example (format_lineprefix="  ", format_linesuffix=";", format_lineseparator="\n"):
    "  router ospf;\n  network 10.0.1.0/24 area 0;"

Step 2 - formatSingleConfigBlock():
  ├─ Take formatted lines from Step 1
  ├─ Wrap with: FormatBlockPrefix + content + FormatBlockSuffix

  Example (format_blockprefix="BEGIN\n", format_blocksuffix="\nEND"):
    "BEGIN\n  router ospf;\n  network 10.0.1.0/24 area 0;\nEND"

Output: Fully formatted single config block
```

### Merge Phase

The Merge Phase combines multiple already-formatted blocks:

```
Input: ["Block1", "Block2", "Block3"] (already formatted in Format Phase)

Step 1 - mergeConfigBlocks():
  ├─ Join blocks with: MergeBlockSeparator

  Example (merge_blockseparator="\n---\n"):
    "Block1\n---\nBlock2\n---\nBlock3"

Step 2 - Wrap result (optional):
  ├─ If MergeResultPrefix or MergeResultSuffix is set:
  └─ Wrap with: MergeResultPrefix + merged + MergeResultSuffix

  Example (merge_resultprefix="# Config Start\n", merge_resultsuffix="\n# Config End"):
    "# Config Start\nBlock1\n---\nBlock2\n---\nBlock3\n# Config End"

Output: Fully merged and wrapped result
```

### Key Design Principle

**Format is applied ONCE** - Config blocks are formatted during the Format Phase and stored. The Merge Phase only combines these pre-formatted blocks; it never re-applies Format Phase formatting.

This prevents double-formatting issues where the same formatting rules were incorrectly applied multiple times.

## Which style a config entry uses

A config entry names its styles with `format:` (or `formats:` for several). Two
more keys name styles for particular moments:

| Key | Which moment |
|---|---|
| `format` / `formats` | the block's own text, and the file it is written to |
| `namespace_format` / `namespace_formats` | the block as it is **registered under its `name:`**, for another template to embed |
| `assembly_format` / `assembly_formats` | the result of **assembling** — the blocks a sort gathers, or the ones `blocks:` merges |

The three are separate because the same block is read in different places and
wants different decoration in each. A block written as a shell command may need
one form on the line it occupies in a script and another when it is embedded in
a YAML list. Leave the last two out and the entry's own `format:` is used.

## When Each Phase is Used

### Format Phase

**Always used** when processing any ConfigTemplate:
- Interface templates
- Node templates
- Connection templates
- Network templates

Every template output goes through Format Phase formatting before being stored or used.

### Merge Phase

**Only used** when combining multiple config blocks:

1. **Sorter Templates** (`style: sort`):
   ```yaml
   - file: "frr.conf"
     style: sort
     sort_group: "frr_config"
     format: frr_format
   ```
   Merges all blocks collected in `sort_group` into a single file.

2. **blocks.before / blocks.after**:
   ```yaml
   - file: "startup.sh"
     scope: node
     class: [router]
     blocks:
       before: ["interfaces_startup"]  # Merged before node template
       after: ["cleanup_commands"]     # Merged after node template
     format: shell_format
   ```
   Child configs are formatted individually, then merged.

## Real-World Examples

### FRR vtysh Command Format

Used to generate vtysh command-line invocations. **The frr module already
provides this one as `FRRVtyshCLI`** — a topology that loads the module writes
`format: FRRVtyshCLI` rather than defining its own. It is shown here because it
is the clearest example of what a FormatStyle does:

```yaml
format:
  - name: frr_vtysh
    format_lineseparator: "\" -c \""
    format_blockprefix: "vtysh -c \"conf t\" -c \""
    format_blocksuffix: "\""
```

Template output:
```
["router ospf", "network 10.0.1.0/24 area 0"]
```

Result:
```bash
vtysh -c "conf t" -c "router ospf" -c "network 10.0.1.0/24 area 0"
```

### Containerlab YAML List Format

Used for exec command lists:

```yaml
format:
  - name: clab_cmd
    format_lineprefix: "      - "
    merge_blockseparator: "\n"
```

Template output (multiple blocks):
```
Block 1: ["/usr/lib/frr/frr start"]
Block 2: ["vtysh -c 'conf t' -c 'router ospf'"]
```

Result:
```yaml
      - /usr/lib/frr/frr start
      - vtysh -c 'conf t' -c 'router ospf'
```

### TiNET spec.yaml Format

Used for node command definitions:

```yaml
format:
  - name: tn_spec_cmd
    format_lineprefix: "      - cmd: "
    merge_blockseparator: "\n"
```

Template output:
```
["ip addr add 10.0.1.1/24 dev eth0", "ip link set eth0 up"]
```

Result:
```yaml
      - cmd: ip addr add 10.0.1.1/24 dev eth0
      - cmd: ip link set eth0 up
```

### Complex Example with All Fields

```yaml
format:
  - name: complex_format
    # Format Phase
    format_lineprefix: "    "           # 4-space indent
    format_linesuffix: ";"              # Semicolon after each line
    format_lineseparator: "\n"          # Newline between lines
    format_blockprefix: "  config {\n"  # Block starts with "config {"
    format_blocksuffix: "\n  }"         # Block ends with "}"
    # Merge Phase
    merge_blockseparator: "\n\n"        # Blank line between blocks
    merge_resultprefix: "# Generated Configuration\n"
    merge_resultsuffix: "\n# End Configuration"
```

Processing example:

```
Input Block 1: ["option1 value1", "option2 value2"]
Input Block 2: ["option3 value3"]

Format Phase (Block 1):
  config {
      option1 value1;
      option2 value2;
  }

Format Phase (Block 2):
  config {
      option3 value3;
  }

Merge Phase:
# Generated Configuration
  config {
      option1 value1;
      option2 value2;
  }

  config {
      option3 value3;
  }
# End Configuration
```

## Implementation Details

### Format Phase Functions

**`formatConfigLines(lines []string, fs *FormatStyle) string`**
- Location: `pkg/model/format.go`
- Applies line-level formatting
- Returns a single string with all lines formatted and joined

**`formatSingleConfigBlock(content string, fs *FormatStyle) string`**
- Location: `pkg/model/format.go`
- Applies block-level formatting
- Wraps the content with block prefix/suffix

### Merge Phase Functions

**`mergeConfigBlocks(blocks []string, fs *FormatStyle) string`**
- Location: `pkg/model/format.go`
- Joins multiple pre-formatted blocks
- Optionally wraps with result prefix/suffix
- **Important**: Does NOT re-apply Format Phase formatting

### SorterConfigBlocks Integration

The `SorterConfigBlocks` structure stores formatted blocks with priority:

```go
type ConfigBlock struct {
    Block    string  // Already formatted in Format Phase
    Priority int     // For ordering within group
}

func (scb *SorterConfigBlocks) getConfigBlocks(ns types.NameSpacer, group string) []string {
    // Sort by priority, then return pre-formatted blocks
    // These blocks are then passed to mergeConfigBlocks()
}
```

## Debugging Tips

### Enable Verbose Output

```bash
dot2net build -c input.yaml input.dot --verbose
```

Look for these messages:
- `"Format Phase - formatConfigLines(...)"` - Line formatting applied
- `"Format Phase - formatSingleConfigBlock(...)"` - Block formatting applied
- `"Merge Phase - mergeConfigBlocks(...)"` - Multiple blocks merged

### Common Issues

**1. Double formatting**: Pre-v0.6.0 issue, now fixed
- **Symptom**: Format prefix/suffix applied twice
- **Solution**: Upgrade to v0.6.0+

**2. Missing block separator**:
- **Symptom**: Blocks merged without separator
- **Solution**: Set `merge_blockseparator` appropriately

**3. Unexpected line breaks**:
- **Symptom**: Extra newlines in output
- **Solution**: Check `format_lineseparator` and `merge_blockseparator`

## Related Documentation

- **[YAML Configuration](YAML-Configuration)** - Complete YAML config reference
- **[Template System](Template-System)** - Template syntax and features
- **CHANGELOG.md** - v0.6.0 release notes with migration guide
