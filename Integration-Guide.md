# Integration Guide

## Using Truth Mesh as a Library

### Installation

\`\`\`bash
npm install @truth-mesh/core
\`\`\`

### Basic Usage

\`\`\`typescript
import { TruthMesh } from '@truth-mesh/core';

// Initialize
const truthMesh = new TruthMesh({
  mode: 'development', // or 'production'
});

await truthMesh.initialize();

// Store a fact
const result = await truthMesh.storeFact({
  content: 'The Earth orbits the Sun',
  source: 'Galileo',
  timestamp: Date.now(),
});

console.log('CID:', result.cid);
console.log('Signature:', result.signature);

// Verify a fact
const verification = await truthMesh.verifyFact(result.cid);

if (verification.valid) {
  console.log('Fact verified!');
  console.log('Content:', verification.fact.content);
}
\`\`\`

### Advanced Usage

\`\`\`typescript
// Custom configuration
const truthMesh = new TruthMesh({
  mode: 'production',
  ipfs: {
    host: 'ipfs.example.com',
    port: 5001,
  },
  keypair: {
    privateKey: Buffer.from('...'),
    publicKey: Buffer.from('...'),
  },
});

// Batch storage
const facts = [
  { content: 'Fact 1', source: 'Source A' },
  { content: 'Fact 2', source: 'Source B' },
];

for (const fact of facts) {
  const result = await truthMesh.storeFact(fact);
  console.log(`Stored: ${result.cid}`);
}
\`\`\`

## API Reference

See [API Reference](API-Reference) for complete documentation.

## Integration Examples

### Express.js API

\`\`\`typescript
import express from 'express';
import { TruthMesh } from '@truth-mesh/core';

const app = express();
const truthMesh = new TruthMesh({ mode: 'production' });

app.post('/facts', async (req, res) => {
  const { content, source } = req.body;
  
  const result = await truthMesh.storeFact({
    content,
    source,
    timestamp: Date.now(),
  });
  
  res.json({ cid: result.cid });
});

app.get('/facts/:cid', async (req, res) => {
  const verification = await truthMesh.verifyFact(req.params.cid);
  res.json(verification);
});

app.listen(3000);
\`\`\`

### React Frontend

\`\`\`typescript
import { useState } from 'react';

function FactVerifier() {
  const [cid, setCid] = useState('');
  const [result, setResult] = useState(null);
  
  const verify = async () => {
    const response = await fetch(`/api/facts/${cid}`);
    const data = await response.json();
    setResult(data);
  };
  
  return (
    <div>
      <input 
        value={cid} 
        onChange={(e) => setCid(e.target.value)}
        placeholder="Enter CID"
      />
      <button onClick={verify}>Verify</button>
      
      {result?.valid && (
        <div>✓ Valid: {result.fact.content}</div>
      )}
    </div>
  );
}
\`\`\`

## xAI Integration (Future)

Documentation for Grokipedia integration coming soon.

See [Roadmap](Roadmap) for timeline.

## Next Steps

- [API Reference](API-Reference) - Full API docs
- [Examples](Examples) - More integration examples
- [Architecture](Architecture) - How it works
\`\`\`

---

## ⏰ **TIMING RECOMMENDATION**

### **Option A: Quick Wiki NOW (30 min)**

**Do:**
1. Enable Wiki on GitHub (Settings → Features → Wiki ✓)
2. Create 5 essential pages above
3. Use provided content (copy-paste)
4. Link from main README

**Why now:**
- ✅ Campaign 2 running (people visiting repo)
- ✅ Shows professionalism
- ✅ xAI might check repo
- ✅ First impressions matter

**Impact:**
- Makes repo look 2-3x more mature
- Easier for visitors to understand
- Better SEO
- Professional impression

---

### **Option B: Expanded Wiki TOMORROW (2 hours)**

**Do:**
1. Let Campaign 2 finish
2. See traction results
3. Tomorrow: Build complete wiki (10-12 pages)
4. Add diagrams, examples, FAQ

**Why tomorrow:**
- Campaign 2 ends Oct 31
- Can incorporate feedback
- More time for quality
- Add based on questions asked

---

## 🎯 **MY RECOMMENDATION: DO QUICK WIKI NOW**

### **Why 30-Minute Wiki Now Makes Sense:**

**Timing Perfect:**
- ✅ Campaign 2 actively running
- ✅ People clicking GitHub link
- ✅ First-time visitors need good docs
- ✅ 30 min = small time investment

**Strategic Value:**
- ✅ Shows project maturity
- ✅ Professional impression
- ✅ Easier onboarding
- ✅ xAI engineers will check

**ROI:**
- 30 minutes → Professional wiki
- Immediate credibility boost
- Better conversion (visitors → stars)
- Can expand later

---

## 📋 **QUICK WIKI SETUP (30 Minutes)**