# Frontier / Polkadot EVM – EOA Check Heuristic Analysis

This repository documents a security analysis of an EOA (Externally Owned Account)
detection heuristic used in the Frontier EVM implementation for Polkadot-based chains.

The analysis focuses on the behavioral difference introduced by commit:

`08220304f9fd621f62efd54049a09f294a3e12cb`
> Fix EOA check heuristics (#1655)

---

## 📁 Repository Structure

- `01-analysis/`  
  Technical explanation of the issue, root cause, and security implications.

- `02-poc/`  
  Proof-of-concept demonstrating the edge case or attack surface.

- `03-fix-verification/`  
  Validation of the upstream fix and reasoning about its correctness.

---

## 🎯 Scope

This repository is intended for:
- Security research
- Audit documentation
- Educational purposes in the Polkadot / Frontier ecosystem

No production exploit code is provided.

---

## 📌 Context

Frontier provides Ethereum compatibility for Substrate-based chains.
Incorrect EOA / contract classification may lead to unintended execution paths
or bypassed security assumptions in precompile handling.

---

## ⚠️ Disclaimer

This repository does **not** claim a currently exploitable vulnerability.
It documents historical behavior and its remediation.

