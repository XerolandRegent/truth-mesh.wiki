# Getting Started

## Prerequisites

- Node.js 18+ 
- npm or pnpm
- Basic command line knowledge

## Installation

### From Source

\`\`\`bash
# Clone repository
git clone https://github.com/XerolandRegent/truth-mesh.git
cd truth-mesh

# Install dependencies
cd packages/core && npm install && cd ../..
cd packages/cli && npm install && cd ../..

# Build packages
cd packages/core && npm run build && cd ../..
cd packages/cli && npm run build && cd ../..

# Link CLI globally
cd packages/cli && npm link
\`\`\`

### Verify Installation

\`\`\`bash
truth-mesh --version
truth-mesh --help
\`\`\`

## First Steps

### 1. Initialize Truth Mesh

\`\`\`bash
truth-mesh init
\`\`\`

This creates:
- Configuration file
- Ed25519 keypair
- Local storage directory

### 2. Store Your First Fact

\`\`\`bash
truth-mesh store "The Earth is approximately 4.5 billion years old" "Scientific consensus"
\`\`\`

Output:
\`\`\`
✓ Fact stored
  CID: QmXk7...
  Signature: verified ✓
  Merkle proof: generated ✓
\`\`\`

### 3. Verify the Fact

\`\`\`bash
truth-mesh verify QmXk7...
\`\`\`

Output:
\`\`\`
✓ Signature valid
✓ Merkle proof valid
✓ IPFS content retrieved
⏱ Verification time: 32ms
\`\`\`

## Next Steps

- [CLI Usage Guide](CLI-Usage) - All commands
- [Architecture](Architecture) - How it works
- [API Reference](API-Reference) - Use as library
- [Integration Guide](Integration-Guide) - Build on Truth Mesh