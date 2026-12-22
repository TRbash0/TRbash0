# Enes Gençoğlu — Security Researcher
**AI-Augmented Smart-Contract & Protocol Security**

Self-taught security researcher focused on smart-contract and protocol security. I build and operate AI-augmented audit pipelines, then verify their output by hand to find real, high-severity vulnerabilities in production DeFi — across **Solidity, Rust, Go, and off-chain TypeScript**.

📍 Turkey (remote) · ✍️ Working language: English · 𝕏 [@0bash_](https://x.com/0bash_)

---

### 🔎 Selected vulnerability findings
All responsibly disclosed, each backed by a runnable proof of concept:
- **Chainlink** (llo-feeds / RewardManager) — reported a **HIGH**-severity vulnerability
- **Across Protocol** (DonationBox / sponsored bridging) — reported a **Medium→High** vulnerability
- **marginfi**, **Aladdin / f(x) v2**, and audit contests — additional reported vulnerabilities
- Public example — a fix that resulted from one of my marginfi reports: [0dotxyz/marginfi-v2#682](https://github.com/0dotxyz/marginfi-v2/issues/682)

### 🛠️ Security tooling I built
Six AI-augmented, multi-phase audit pipelines — one per major web3 attack surface. Each runs **recon → detection → verification** and ships a PoC before anything is reported:

| Tool | Attack surface |
|---|---|
| **Krait** | Solidity / EVM smart contracts |
| **Taipan** | Rust contracts (Solana/Anchor, Arbitrum Stylus, NEAR, CosmWasm, ink!) |
| **Bullsnake** | Go blockchain infrastructure (consensus clients, Cosmos-SDK, bridges, relayers) |
| **Boomslang** | Off-chain TypeScript in the web3 trust path (wallet SDKs, signing tools) |
| **Mamba** | Node/TS CLI tools, package/plugin installers & agent-tooling supply chains |
| **Sidewinder** | Shell / Bash Linux distros, dotfiles & desktop installers |

### 🧪 How I work
Automated detection surfaces candidates; **manual verification is what makes a finding real.** On every candidate I: (1) read the exact code path and confirm an *unprivileged* attacker can reach it — including the macros and inheritance that generate checks you never see in the source; (2) verify it against the **deployed** contract on mainnet (read-only RPC / Sourcify / explorers), not just a repo branch; (3) duplicate-gate against prior audits and map severity to the program's **own** table. Every report ships a PoC built and run on a local fork or fresh deploy — **never against a live deployment**.

### 🧰 Skills
`Solidity` `Rust` `Go` `TypeScript` `Python` · Foundry · Hardhat · Slither · Echidna / Medusa · EVM · Solana / Anchor · Cosmos-SDK · IBC · cross-chain messaging & bridges · invariant fuzzing · on-chain forensics (RPC, Sourcify, explorers)

### 📫 Contact
𝕏 [@0bash_](https://x.com/0bash_) · ✉️ egencoglu107@gmail.com
