# SCL JavaScript SDK (SCL:V1)

This repository contains the **official JavaScript/TypeScript SDK** for SCL:V1.

The SDK provides:
- Canonical parser
- Canonical validator
- Canonical runtime engine
- Canonical JSON serialization
- Deterministic golden-hash computation
- Guaranteed bit-for-bit parity with the Go and Python SDKs

The JS implementation is required for browser, Node.js, and serverless environments.

## Repository Structure

```
scl-js/
  src/        # SDK implementation (index.js placeholder)
  tests/      # Conformance and parity tests
  README.md
  LICENSE
  CHANGELOG.md
```

## Installation (after public launch)

```
npm install scl-js
```

Local development:

```
npm install
npm test
```

## Guarantees

The JavaScript SDK must:
1. Parse exactly according to `PARSER_CONTRACT_V1.md`
2. Validate exactly according to `VALIDATION_CONTRACT_V1.md`
3. Execute runtime behavior exactly as in `RUNTIME_CONTRACT_V1.md`
4. Serialize AST and runtime output exactly as defined in `CANONICAL_JSON_V1.md`
5. Compute golden hashes exactly as defined in `ENGINE_V1_CONTRACT.md`
6. Match Go and Python outputs with **zero divergence**

Any mismatch is a **protocol violation**.

## TypeScript Support

The SDK includes:
- Full TypeScript definitions
- Strongly typed AST structures
- Type-safe runtime and validator interfaces

## Contributing

The SCL:V1 specification is frozen.  
See the main spec repository for contribution rules.

## License

See `LICENSE` for usage terms.
