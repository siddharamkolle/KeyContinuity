# KeyContinuity

**Hybrid Non-Custodial Wallet Recovery Protocol**

*Your assets. Your authority. Beyond a single key.*

KeyContinuity is an Ethereum-based recovery protocol designed to preserve control of digital assets when the original wallet signing key is lost. It replaces the authorized signer of a programmable smart account without reconstructing the lost private key or moving the underlying assets.

## The Problem

Losing a private key or seed phrase can permanently prevent access to cryptocurrency. Conventional guardian-based recovery improves accessibility but can introduce another risk: compromised or colluding guardians may authorize an unwanted recovery.

## The Proposed Solution

KeyContinuity requires **independent owner verification and guardian authorization** before replacing the wallet's signer. Neither group can recover the account independently.

| Recovery component | Requirement |
| --- | --- |
| Standard owner verification | Any 2 of 3: hardware security credential, registered secondary device, offline recovery key |
| Emergency owner verification | Confidential, variable-length numerical PIN (8–36 digits); original device not required |
| Guardian verification | Mandatory 2 of 3 approvals |
| New signer verification | Cryptographic proof of possession of the replacement key |
| Security delay | 7-day timelock with authorized cancellation |
| Asset continuity | Same smart account address and assets after signer replacement |

The emergency PIN is a mandatory design requirement, with a target of five incorrect attempts maximum. Its secure verification and resistance to offline guessing remain under research.

## Recovery Architecture

```text
2-of-3 owner credentials OR valid emergency PIN proof
                         +
              2-of-3 guardian approvals
                         +
       New signer proof + valid recovery request
                         |
             7-day timelock / cancellation
                         |
            Replace the authorized signer
                         |
          Same smart account and its assets
```

## Security Principles

- Non-custodial architecture; no collection of private keys or seed phrases.
- Guardians have no direct transaction authority.
- No unilateral recovery authority for the company or developer.
- Replay protection, distinct signature verification and protected recovery policies.
- Emergency PIN verification must resist offline guessing and enforce the intended attempt limit.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Blockchain | Ethereum, EVM, Sepolia testnet |
| Smart contracts | Solidity |
| Development and testing | Hardhat 3, Mocha, TypeScript |
| Blockchain integration | Ethers.js |
| External wallet | MetaMask |
| Planned frontend | React |

## Project Status

**Version 1.0 — Early development.** The protocol architecture is defined. Smart contract implementation, secure emergency PIN verification, testing and independent security review remain pending. Development is intended for local networks and testnets only.

KeyContinuity builds upon existing smart-account and social recovery concepts. Its research focus is combining independent owner proof with mandatory guardian authorization and device-independent emergency PIN recovery. No claim of novelty or production-grade security is made.

**Author:** Shashank
