# CLAUDE.md - AI Assistant Guide for MazdaCANbus

## Project Overview

This repository contains CAN (Controller Area Network) database definitions for Mazda vehicles in KCD (Kayak CAN Database) format. The database provides detailed specifications for interpreting CAN bus messages from Mazda SkyActiv and RX-8 vehicles.

**Purpose**: Document and decode CAN bus messages and signals from Mazda vehicle networks to enable aftermarket integrations, diagnostics, and research.

**License**: Distributed without warranty (see README.md for full disclaimer)

## Repository Structure

```
MazdaCANbus/
├── README.md          # Project description and format information
├── skyactiv.kcd       # CAN database for Mazda SkyActiv vehicles
├── rx8.kcd            # CAN database for Mazda RX-8 vehicles
└── CLAUDE.md          # This file - AI assistant guide
```

## File Formats and Technology

### KCD (Kayak CAN Database) Format

The KCD format is an XML-based CAN database format. Key characteristics:

- **Schema**: `http://kayak.2codeornot2code.org/1.0`
- **Conversion Tools**:
  - [canmatrix](https://github.com/ebroecker/canmatrix) - Python library for CAN database conversion
  - [CANBabel](https://github.com/julietkilo/CANBabel) - Multi-format CAN database converter
- **Alternative Formats**: Can be converted to/from DBC, ARXML, and other CAN database formats

### XML Structure

Each KCD file contains:

1. **Document** - Metadata (name, version, date)
2. **Nodes** - ECU/module definitions (PCM, BCM, etc.)
3. **Buses** - CAN network definitions (baudrate, messages)
4. **Messages** - CAN message definitions (ID, name, producer)
5. **Signals** - Data fields within messages (offset, length, encoding)

## Vehicle Coverage

### SkyActiv Platform (skyactiv.kcd)

**Defined Nodes:**
- Node 1: Powertrain Control Module (PCM)
- Node 2: Start Stop Unit (SSU)
- Node 3: Traction Control (TC)
- Node 4: Sophisticated Airbag Sensor (SAS)
- Node 5: Electric Power Steering (EPS)
- Node 6: Rear Body Control Module (RBCM)

**CAN Buses:**
- **HS-CAN**: 500 kbps (high-speed network for powertrain/chassis)
- **MS-CAN**: 125 kbps (medium-speed network for body/convenience)

**Key Messages:**
- `0x202` - Speed and RPM
- `0x228` - Transmission state and gear
- `0x09A` - Lights and indicators
- `0x420` - Temperature sensors
- `0x415` - Traction/stability control
- `0x165` - Cruise control
- `0x274` - Security and key fob
- `0x340` - Safety systems
- `0x43E` - Door status (MS-CAN)

### RX-8 Platform (rx8.kcd)

**Defined Nodes:**
- Node 1: Powertrain Control Module
- Node 2: Instrument Cluster

**CAN Buses:**
- **HS-CAN**: 500 kbps

**Key Messages:**
- `0x201` - Speed and RPM
- `0x430` - Instrument cluster

*Note: RX-8 database is less complete than SkyActiv*

## Development Conventions

### XML Formatting Standards

1. **Indentation**: Use tabs for XML indentation
2. **Attribute Quotes**: Use double quotes for all XML attributes
3. **Hex IDs**: Message IDs use hexadecimal with `0x` prefix (e.g., `0x202`)
4. **Decimal Node IDs**: Node IDs use decimal integers (e.g., `id="1"`)

### Signal Definition Standards

**Offset and Length:**
- `offset`: Bit position within the 8-byte (64-bit) CAN message
- `length`: Number of bits for the signal
- Bit 0 is the MSB of byte 0, bit 63 is the LSB of byte 7

**Endianness:**
- Most signals use `endianess="big"` (Motorola/MSB first)
- Single-bit signals typically omit endianness attribute

**Value Encoding:**
```xml
<Value slope="0.25" intercept="0" unit="rev/min"/>
```
- Formula: `Physical_Value = (Raw_Value * slope) + intercept`
- Common units: `rev/min`, `km/h`, `cel` (Celsius)

**Enumerated Values:**
```xml
<LabelSet>
    <Label name="Park" value="1"/>
    <Label name="Reverse" value="2"/>
    <Label name="Neutral" value="3"/>
    <Label name="Drive" value="4"/>
</LabelSet>
```

**Boolean Signals:**
- Single-bit signals represent on/off states
- Example: `<Signal name="Brake Warning" offset="9"/>`

### Naming Conventions

**Messages:**
- Lowercase, descriptive names (e.g., `"speed"`, `"transmission"`, `"lights"`)
- Use spaces for multi-word names

**Signals:**
- Use descriptive, title-case names
- Include full context (e.g., `"Antilock Brake System (ABS) Malfunction"`)
- Abbreviations in parentheses when appropriate

**Nodes:**
- Full module names in title case
- Common abbreviations: PCM, BCM, RBCM, EPS, SSU

## Recent Development Activity

Based on git history, recent additions include:

1. **MS-CAN RBCM door indicator** (commit 9b09d67)
   - Added door ajar signals on MS-CAN bus
   - Message ID `0x43E` from Rear Body Control Module

2. **RX-8 initial data** (commit abf87ae)
   - Basic speed/RPM message definitions
   - Less complete than SkyActiv database

3. **Cruise control enhancements** (commit e6d4c7f)
   - Added cruise set state and speed value
   - Message ID `0x165`

4. **Steering wheel controls** (commit 9bf95b1)
   - INFO+/INFO- key presses in message `0x274`

## AI Assistant Guidelines

### When Adding New Messages

1. **Identify the source node** - Determine which ECU produces the message
2. **Use consistent hex formatting** - `id="0xABC"` format for message IDs
3. **Document all known signals** - Even if incomplete, document what's known
4. **Include units and scaling** - Always specify slope, intercept, and units
5. **Test encoding** - Verify bit offsets and endianness match actual data
6. **Reference documentation** - Cite data sources when available

### When Adding New Signals

1. **Verify bit positions** - CAN message is 8 bytes (64 bits), offset 0-63
2. **Choose appropriate endianness** - Big-endian is most common for Mazda
3. **Define value ranges** - Use min/max attributes when known
4. **Create LabelSets for enums** - Don't use raw numbers for discrete states
5. **Use descriptive names** - Full phrases over cryptic abbreviations
6. **Group related signals** - Keep related data in the same message

### When Modifying Existing Data

1. **Preserve existing structure** - Maintain XML formatting and indentation
2. **Don't break compatibility** - Avoid changing existing signal definitions
3. **Add comments for clarifications** - Use XML comments for notes
4. **Update Document version** - Increment version number for significant changes
5. **Test with tools** - Validate XML and test with canmatrix/CANBabel

### Common Pitfalls to Avoid

1. **Bit offset errors** - Remember bit 0 is MSB of byte 0, not LSB
2. **Missing endianness** - Multi-bit signals need endianness specified
3. **Wrong slope/intercept** - Verify calculation produces correct physical values
4. **Invalid XML** - Always validate against KCD schema
5. **Inconsistent naming** - Follow existing naming patterns
6. **Duplicate IDs** - Each message ID must be unique per bus
7. **Missing producer** - Always specify which node produces the message

### Testing and Validation

**XML Validation:**
```bash
# Validate against KCD schema (if schema file available)
xmllint --noout --schema Definition.xsd skyactiv.kcd
```

**Format Conversion:**
```bash
# Convert KCD to DBC using canmatrix
canconvert skyactiv.kcd skyactiv.dbc

# Verify round-trip conversion
canconvert skyactiv.dbc test.kcd
diff skyactiv.kcd test.kcd
```

### Workflow for New Contributions

1. **Research** - Verify message IDs and signal definitions through:
   - CAN bus sniffing/logging
   - Existing documentation
   - Community resources

2. **Edit KCD file** - Add/modify XML elements following conventions

3. **Validate** - Check XML syntax and structure

4. **Test** - Verify with conversion tools and real vehicle data if possible

5. **Commit** - Use descriptive commit messages:
   - `added [description]` for new features
   - `fixed [description]` for corrections
   - `updated [description]` for enhancements

6. **Document** - Update this CLAUDE.md if adding new conventions

## Git Workflow

**Current Branch**: `claude/claude-md-mi03l5sqj49islws-01AyGnLXaKAhb2ZLzmnQawpy`

**Commit Message Style** (from git history):
- Lowercase, descriptive action verb
- Brief but specific (e.g., "added MS-CAN RBCM door indicator")
- Focus on what was added/changed

**Development Process**:
1. Make changes to KCD files
2. Test XML validity
3. Commit with descriptive message
4. Push to feature branch

## Resources and References

**CAN Bus Basics:**
- Standard CAN message: 11-bit or 29-bit identifier + up to 8 bytes data
- Baudrate: Communication speed (500 kbps for HS-CAN, 125 kbps for MS-CAN)
- Big-endian: MSB transmitted first (common in automotive)

**KCD Format:**
- [KCD Specification](https://github.com/julietkilo/kcd)
- [canmatrix Documentation](https://canmatrix.readthedocs.io/)

**Mazda Networks:**
- HS-CAN: High-speed powertrain and chassis systems
- MS-CAN: Medium-speed body and convenience systems
- Typical HS-CAN modules: PCM, TCM, ABS, EPS
- Typical MS-CAN modules: BCM, RBCM, instrument cluster

## Quick Reference

### Signal Bit Offset Calculation

For a CAN message with 8 bytes (labeled Byte 0-7):
```
Byte 0: bits 0-7   (bit 0 = MSB, bit 7 = LSB)
Byte 1: bits 8-15
Byte 2: bits 16-23
Byte 3: bits 24-31
Byte 4: bits 32-39
Byte 5: bits 40-47
Byte 6: bits 48-55
Byte 7: bits 56-63
```

### Common Signal Types

**RPM:**
- Typical range: 0-8000 rev/min
- Common encoding: 0.25 or 0.5 slope

**Speed:**
- Typical range: 0-255 km/h
- Common encoding: 0.00390625 or 0.01 slope

**Temperature:**
- Typical range: -40 to 160°C
- Common encoding: 0.25 or 1.0 slope with offset

**Boolean/Status:**
- Single bit (length="1")
- Often use LabelSet for multiple states

---

**Last Updated**: 2025-11-15
**Database Version**: SkyActiv 0.01, RX-8 0.01
**Status**: Active development, contributions welcome
