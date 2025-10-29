# CLI Usage Guide

## Installation

See [Getting Started](Getting-Started#installation)

## Commands

### `truth-mesh init`

Initialize Truth Mesh configuration and keypair.

\`\`\`bash
truth-mesh init
\`\`\`

**Output:**
\`\`\`
✓ Initialized Truth Mesh
✓ Generated keypair
✓ Configuration saved
\`\`\`

**What it does:**
- Creates `~/.truth-mesh/` directory
- Generates Ed25519 keypair
- Creates configuration file
- Sets up local storage

---

### `truth-mesh store`

Store a fact with signature and Merkle proof.

\`\`\`bash
truth-mesh store <content> <source>

# Example
truth-mesh store "Water boils at 100°C at sea level" "Physics textbook"
\`\`\`

**Output:**
\`\`\`
✓ Fact stored
  CID: QmXk7W...
  Signature: verified ✓
  Merkle proof: generated ✓
  Time: 45ms
\`\`\`

---

### `truth-mesh verify`

Verify a fact by CID.

\`\`\`bash
truth-mesh verify <CID>

# Example
truth-mesh verify QmXk7W...
\`\`\`

**Output:**
\`\`\`
✓ Verification Result

Checks:
✓ Signature valid
✓ Merkle proof valid
✓ IPFS content retrieved

Content: "Water boils at 100°C at sea level"
Source: Physics textbook
Timestamp: 2025-10-29T14:30:00Z

⏱ Verification time: 32ms
\`\`\`

---

### `truth-mesh info`

Get detailed information about a fact.

\`\`\`bash
truth-mesh info <CID>
\`\`\`

**Output:**
\`\`\`
Fact Information

CID: QmXk7W...
Content: "Water boils at 100°C at sea level"
Source: Physics textbook
Timestamp: 2025-10-29T14:30:00Z
Signature: 8f3a2b...
Public Key: 7c4d1e...
Merkle Root: 9a5b3c...
\`\`\`

---

### `truth-mesh keypair`

Manage cryptographic keypairs.

\`\`\`bash
# Show current keypair
truth-mesh keypair show

# Generate new keypair
truth-mesh keypair generate
\`\`\`

---

### `truth-mesh config`

Manage configuration.

\`\`\`bash
# List all configuration
truth-mesh config list

# Get specific value
truth-mesh config get ipfs.host

# Set value
truth-mesh config set ipfs.host localhost
\`\`\`

## Examples

### Basic Workflow

\`\`\`bash
# Initialize
truth-mesh init

# Store facts
truth-mesh store "Fact 1" "Source A"
truth-mesh store "Fact 2" "Source B"

# Verify
truth-mesh verify <CID>

# Get info
truth-mesh info <CID>
\`\`\`

### Batch Operations (Future)

\`\`\`bash
# Store from file
truth-mesh store --file facts.json

# Verify batch
truth-mesh verify --batch cids.txt
\`\`\`

## Troubleshooting

**Issue:** Command not found

**Solution:**
\`\`\`bash
cd packages/cli
npm link
\`\`\`

**Issue:** Verification fails

**Solution:** Check:
- Fact exists (correct CID)
- Keypair matches
- IPFS accessible

## Next Steps

- [API Reference](API-Reference) - Use as library
- [Examples](Examples) - More use cases