# System Architecture

## Overview

Truth Mesh is a layered protocol for verifiable knowledge:

\`\`\`
┌─────────────────────────────────────────┐
│         Application Layer                │
│  (CLI, API, Integrations)               │
├─────────────────────────────────────────┤
│       Verification Service              │
│  (3-step verification pipeline)         │
├─────────────────────────────────────────┤
│  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │ IPFS │  │ Ed25  │  │Merkle│         │
│  │Store │  │25519 │  │ Tree │         │
│  └──────┘  └──────┘  └──────┘         │
└─────────────────────────────────────────┘
\`\`\`

## Core Components

### 1. IPFS Storage Layer

**Purpose:** Immutable, content-addressed storage

**Implementation:**
- Helia (modern TypeScript IPFS)
- Content Identifiers (CIDs)
- Mock storage for development
- Production IPFS for deployment

**Key Properties:**
- Same content = same CID
- Can't modify without new CID
- Distributed storage
- No single point of failure

### 2. Cryptographic Signatures (Ed25519)

**Purpose:** Prove source authenticity

**Implementation:**
- 32-byte private keys
- 64-byte signatures
- Fast signing (<1ms)
- Fast verification (<1ms)

**Process:**
1. Generate keypair
2. Sign fact content with private key
3. Store signature with fact
4. Verify with public key

### 3. Merkle Proof System

**Purpose:** Efficient verification without full dataset

**Structure:**
\`\`\`
       Root Hash
       /        \
    Hash1      Hash2
    /  \       /  \
  F1   F2    F3   F4
\`\`\`

**Verification:**
- Only need: fact + path to root
- Don't need: entire tree
- Computation: O(log n)
- Storage: O(1) per fact

### 4. Verification Pipeline

**3-Step Process:**

1. **Signature Verification**
   - Extract public key
   - Verify signature matches content
   - Ensures authenticity

2. **Merkle Proof Verification**
   - Compute path to root
   - Compare with stored root
   - Ensures integrity

3. **IPFS Retrieval**
   - Fetch content by CID
   - Verify matches hash
   - Ensures immutability

**All 3 must pass for valid verification**

## Data Flow

### Storing a Fact

\`\`\`
User Input
    ↓
Sign with Ed25519
    ↓
Store to IPFS → Get CID
    ↓
Add to Merkle Tree → Get Proof
    ↓
Return: CID + Signature + Proof
\`\`\`

### Verifying a Fact

\`\`\`
User provides CID
    ↓
Retrieve from IPFS
    ↓
Verify Signature ✓
    ↓
Verify Merkle Proof ✓
    ↓
Verify IPFS Hash ✓
    ↓
Return: Valid/Invalid + Details
\`\`\`

## Performance

| Operation | Development | Production |
|-----------|-------------|------------|
| Store | ~50ms | ~500ms |
| Verify | ~30ms | ~400ms |
| Init | ~150ms | ~800ms |

Development mode is 10x faster for testing.

## Next Steps

- [API Reference](API-Reference) - Core functions
- [Integration Guide](Integration-Guide) - Build on top
- [Technical Deep Dive](Technical-Deep-Dive) - Detailed specs