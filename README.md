# Elliptic Curve Cryptography

A comprehensive implementation of elliptic curve cryptography primitives, protocols, and cryptanalysis algorithms in Rust.

## Features

- **Finite Field Arithmetic**: Prime field operations with big integer support
- **Elliptic Curve Operations**: Point addition, doubling, scalar multiplication
- **ECDH Protocol**: Elliptic Curve Diffie-Hellman key exchange
- **ECDSA Protocol**: Digital signature generation and verification
- **Discrete Logarithm Attacks**:
    - Brute force algorithm
    - Pollard's rho algorithm
    - Baby-step Giant-step (placeholder)

### Dependencies

- `ark-ff`: Finite field arithmetic and big integer operations
- `sha2`: SHA-256 hashing for ECDSA
- `rand`: Cryptographically secure random number generation

## Getting started

1. Clone the repository

```bash
git clone https://github.com/minsubb13/elliptic-curves-rs.git && cd elliptic-curve-rs
```

2. Compile the code:

```bash
cargo build
```

3. Run the test

```bash
cargo test
```

## Project Structure

```
src/
├── core/                   # Core mathematical abstractions
│   ├── field.rs            # Field and PrimeField traits
│   ├── curve.rs            # Elliptic curve trait definition
│   └── point.rs            # Point arithmetic and operations
├── curves/                 # Specific curve implementations
│   └── secp256k1/          # secp256k1 curve implementation
│                           # other curves ...
├── protocols/              # Cryptographic protocols
│   ├── ecdh.rs             # Elliptic Curve Diffie-Hellman
│   └── ecdsa.rs            # Elliptic Curve Digital Signature Algorithm
└── breaking_dlp/           # Discrete logarithm cryptanalysis
    ├── brute_force.rs      # O(n) brute force attack
    ├── pollards_rho.rs     # O(√n) Pollard's rho algorithm
    └── baby_step_giant_step.rs  # O(√n) BSGS algorithm (TODO)

```
