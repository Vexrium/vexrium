# Vexrium Wallet SCOS v0.3-FINAL (PC/SC)

![Vexrium App for Cold Wallet](vexrium.jpg)

> **Smartcard-native cryptographic signing, key slot management, BIP143 SegWit transaction assembly, and multi-network node broadcasting for Vexrium SCOS smartcards on Windows.**

[![Platform](https://img.shields.io/badge/platform-Windows%20(x86%2Fx64)-0078D6?style=flat-square&logo=windows)](#)
[![Smartcard](https://img.shields.io/badge/interface-PC%2FSC%20(T%3D0%20%2F%20T%3D1)-1F2937?style=flat-square)](#)
[![Firmware](https://img.shields.io/badge/SCOS-v0.3--FINAL-0F766E?style=flat-square)](#)
[![Release](https://img.shields.io/badge/release-Windows%20.exe%20Preview-D97706?style=flat-square)](#release-status--roadmap)

---

## Overview

**Vexrium Wallet SCOS v0.3-FINAL** is a lightweight, native Win32 desktop utility built to communicate directly with **Vexrium SCOS** smartcards over **PC/SC**. Designed for hardware testing, key lifecycle inspection, cryptographic signing, and transaction broadcasting, it pairs a compact control surface with a real-time **Live & Debug Log** window.

### Key Capabilities

- **PC/SC Reader & Card Management:** Enumerate connected PC/SC smartcard readers, inspect card ATRs, extract/format card serial numbers, and communicate over `T=0` or `T=1` protocols.
- **PIN & PUK Lifecycle Controls:** Verify PIN (`00 20`), change PIN (`00 24`), change PUK (`00 26`), and unlock/authorize slots via PUK (`00 28`) with clear SCOS status code diagnostics (`9000`, `6380`–`6388`, `61xx`, `64xx`).
- **Multi-Slot Key Operations (`00`–`0F`):** Generate key pairs (`00 82`), read public keys (`00 84 06`), export private keys (`00 84 07` with PUK authorization and `UNSAFE` state awareness), inject keys (`00 88 06` / `00 88 07`), and wipe slots cleanly.
- **Multi-Chain & Post-Quantum Profiles:** Switch between **Bitcoin**, **Ethereum**, **Solana**, **Cardano**, **Tezos**, **Polkadot**, **ML-DSA-44**, **SHRINCS**, and **EIP-8141** command templates and node endpoints.
- **Bitcoin BIP143 SegWit Workflow:** Automatically look up UTXOs (such as `mempool.space/testnet4`), compute BIP143 `sighash` digests, sign with the card (`00 80` + multi-chunk draining via `00 86` / `00 C0` and low-`S` DER normalization), assemble raw SegWit transactions, and broadcast directly to nodes.
- **6 Built-In UI Languages:** Switch seamlessly between **FR**, **EN**, **IT**, **ES**, **PT**, and **DE**.

---

## Quick Start (Windows `.exe` Release)

1. **Connect your smartcard reader** and insert your **Vexrium SCOS** smartcard.
2. **Download and run** the Windows `.exe` binary from the **Releases** section of this repository.
3. **Click `Actualiser` (Refresh)** if needed to detect your PC/SC reader, then click **`Connexion Carte`** (**Connect Card**).
4. **Authenticate** by entering your PIN (default `2323`) and clicking **`Verify PIN`**.
5. **Inspect or sign:**
   - Select a key slot (`00`–`0F`) and click **`Get Pub`** or **`GenKey`**.
   - Enter UTXO details (or let the tool query supported endpoints) and click **`Prep Digest`**, **`Signer`**, and **`Assembler TX`**.
   - Choose a blockchain node endpoint and click **`Publier sur Noeud`** (**Publish to Node**) to broadcast.
6. **Monitor every step** in the companion **Live & Debug Log** window, or copy the full log with **`Exporter / Copier`**.

---

## Supported SCOS Status Codes at a Glance

| Status (`SW1 SW2`) | Meaning |
| :--- | :--- |
| `90 00` | Command succeeded (`OK`) |
| `63 80` / `63 81` | Private key state is `SAFE` (`6380`) or `UNSAFE` / exported (`6381`) |
| `63 82` / `63 83` / `63 84` | PIN required (`6382`), PIN error (`6383`), or PIN max counter / locked (`6384`) |
| `63 85` / `63 86` / `63 87` | PUK required (`6385`), PUK error (`6386`), or PUK max counter / locked (`6387`) |
| `63 88` | User account exists |
| `61 xx` / `64 xx` | Additional response bytes or signature chunk available (`00 C0` / `00 86`) |

---

## Release Status & Roadmap

> **Current Distribution Notice:** This repository initially publishes the **precompiled Windows `.exe` binary** for testing and evaluation with Vexrium SCOS smartcards.

- **Phase 1 — Windows `.exe` Release (Current):** Standalone Windows executable distributed via GitHub Releases for immediate PC/SC testing, transaction signing, and node publishing.
- **Phase 2 — Full Open-Source C++ Release (Upcoming):** The complete C++ source code will be published openly on the **Vexrium GitHub** repository (`github.com/Vexrium`), enabling community auditing, custom builds, and direct contributions.

---

## Security Notes

- **Testnet First:** Always test transaction assembly and node broadcasting on **Testnet4** or **Signet** before using mainnet funds.
- **PIN Lockout Protection:** Avoid repeated failed PIN attempts (`63 83`) so the card does not reach its lock threshold (`63 84`).
- **Private Key Export Warning:** Exporting a private key (`00 84 07`) transitions the key slot state to `UNSAFE` on the card according to SCOS behavior. Handle exported key material carefully.
