# KeyContinuity

**Hybrid Non-Custodial Wallet Recovery Protocol**

*Your assets. Your authority. Beyond a single key.*

KeyContinuity is a proposed recovery protocol for Ethereum smart accounts. If you lose your signing key, the account can **replace the authorized signer** while keeping the same address, ETH, tokens and NFTs.

> **v1.0 design · Early development**  
> The architecture is defined. Smart contracts, testing and independent security review are pending. Development is limited to local networks and testnets. Do not use real funds.

## How can the wallet keep the same address?

A **smart account** holds your assets at its own address. A smart contract defines which key can authorize everyday transactions. That key is called the **signer**.

Recovery updates the contract's record of the authorized signer without moving any assets. You keep your private keys and seed phrase to yourself. Nobody needs to reconstruct the lost key.

**You must set up recovery before losing access.** KeyContinuity cannot restore a seed phrase or unlock an unrelated wallet.

## Who can authorize recovery?

Guardians are people you choose to help approve recovery. If they could appoint a new signer on their own, two compromised guardians could hand control to someone else. KeyContinuity combines **independent proof from the owner** with **approval from two of three guardians**. Neither side can recover the account alone.

You can prove ownership in either of two ways.

| Owner verification | What you need |
| --- | --- |
| **Standard** | Any two of three credentials — your hardware security key, registered secondary device and offline recovery key. |
| **Emergency** | Proof that you know your emergency PIN. This route must work without the original device. Secure PIN verification is still under research. |

In both cases, you must also provide **cryptographic proof that you control the new key**. This check helps prevent a switch to a key you cannot use.

Guardians cannot spend funds. The developer and any company providing support have no authority to override the contract or recover an account on their own.

## Recovery flow

```mermaid
flowchart TD
    A["2 of 3 owner credentials"] --> C["Owner verified by either route"]
    B["Emergency PIN proof"] --> C
    C --> F{"All checks pass for the same request?"}
    D["2 of 3 guardians approve"] --> F
    E["Proof of control of the new key"] --> F
    F -->|No| G["Keep current signer"]
    F -->|Yes| H["Start 7-day timelock"]
    H -->|Authorized cancellation| G
    H -->|Delay ends and request remains valid| I["Execute signer replacement"]
```

### Example — you lose your phone

Suppose your phone held the only copy of your signing key. You still have your hardware security key and offline recovery key.

1. **Create a new key.** Use another device and prove that you control the replacement key.
2. **Verify ownership.** Present your two remaining credentials. You can use this route even if you forgot your PIN.
3. **Collect approvals.** Two different guardians approve the request naming your new signer.
4. **Wait seven days.** The delay starts once all checks pass. An authorized party can cancel the request during this window.
5. **Complete recovery.** If the request is still valid after the delay, the contract can replace the signer. The old key loses its signing authority. Your account address and assets stay the same.

### What if something else goes wrong?

- **You lose two owner credentials.** The emergency PIN route is designed for this case. You still need two guardian approvals, proof of the new key and the full seven-day delay.
- **Only one guardian is available.** Recovery cannot proceed, even if you have all three owner credentials.
- **Someone else has your old key.** The seven-day delay applies to signer replacement. The current design gives no guarantee that spending is frozen during that time.

## Why the emergency PIN is still under research

The emergency route is a **required part of the design**. The owner chooses a numeric PIN of 8–36 digits and keeps both the PIN and its length private. The target is a maximum of **five incorrect attempts in total**, including attempts from different devices.

The central problem is how to count guesses. If public blockchain data lets someone check a guess on their own computer, the contract never sees that attempt. An on-chain counter alone cannot enforce the limit.

The design still needs a way to verify the PIN without enabling offline guessing, enforce a shared attempt limit and prevent strangers from using up the owner's attempts.

## Planned smart contract tests

| Scenario | Expected result |
| --- | --- |
| Two guardians approve without owner proof | Recovery is blocked. |
| One guardian signs twice | Only one approval counts. |
| An unauthorized caller tries to change the recovery rules | The contract rejects the change. |
| Someone changes the proposed signer after approval | The original approvals cannot authorize the new signer. |
| Someone reuses a completed recovery request | The contract rejects it. |
| Someone tries to execute before seven days have passed | The current signer remains in place. |
| An authorized party cancels during the delay | The cancelled request can never replace the signer. |
| A valid request completes after seven days | The new key can sign, the old key cannot, and recovery moves no assets. |

## Planned technology stack

| Purpose | Technology |
| --- | --- |
| Smart account and recovery rules | Solidity on the Ethereum Virtual Machine (EVM) |
| Local development and automated tests | Hardhat 3, TypeScript and Mocha |
| Blockchain interaction and wallet connection | ethers.js and MetaMask |
| Frontend | React |
| Public test network | Ethereum Sepolia |

KeyContinuity builds on existing smart account and social recovery designs. Its research focuses on combining independent owner verification, mandatory guardian approval and device-independent emergency PIN recovery. The project makes no claim of novelty or production readiness.

**Author** · Siddharam Kolle
