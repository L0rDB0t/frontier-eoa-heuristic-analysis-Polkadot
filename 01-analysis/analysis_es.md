# **Frontier – EOA Check Heuristics Vulnerability Analysis**

# 

# **Summary**

# Frontier used `code\_len == 0` as a heuristic to determine whether a caller

# address is an Externally Owned Account (EOA).  

# This assumption is incorrect and can lead to contracts being misclassified

# as EOAs under several valid EVM scenarios.

# 

# \## Impact

# A smart contract can be incorrectly treated as an EOA and gain access to

# precompiles that are intended to be callable only by EOAs, breaking the

# expected security model.

# 

# \## Root Cause

# The root cause is relying solely on `EXTCODESIZE == 0` to distinguish EOAs

# from contracts. In the EVM, a contract may legitimately have zero code size

# while still being a contract account.

# 

# \## Affected Scenarios

# \- Contracts during construction (constructor phase)

# \- Self-destructed contracts

# \- Special or pre-deployed addresses

# 

# \## Evidence

# Fix commit:

# `08220304f9fd621f62efd54049a09f294a3e12cb`

# 

# File:

# `precompiles/src/precompile\_set.rs`

# 

# \## Notes

# This issue was addressed by improving the EOA detection heuristics and

# adding additional checks beyond code length.



