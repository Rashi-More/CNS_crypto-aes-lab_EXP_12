<div align="center">

# 🔐 AES SECURITY ANALYSIS
### ECB vs CBC Mode Comparison

<strong>A practical cryptography experiment demonstrating why encryption mode matters.</strong>

<br>

[![Overview](https://img.shields.io/badge/🔎_Overview-2563EB?style=for-the-badge)](#-overview)
[![Features](https://img.shields.io/badge/✨_Features-7C3AED?style=for-the-badge)](#-features)
[![ECB vs CBC](https://img.shields.io/badge/⚔️_ECB_vs_CBC-059669?style=for-the-badge)](#️-ecb-vs-cbc)

<br>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![AES-128](https://img.shields.io/badge/AES--128-Cryptography-DC2626?style=flat-square)
![PyCryptodome](https://img.shields.io/badge/PyCryptodome-Library-F59E0B?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square)

</div>

<br>

## 🔎 Overview

This project demonstrates the security differences between **AES-ECB** and **AES-CBC** encryption modes.

A deliberately repetitive plaintext is encrypted using both modes. The resulting ciphertext blocks are then analyzed to show how ECB can expose patterns, while CBC uses a random Initialization Vector (IV) and chaining to hide those patterns.

> 💡 **Main Idea:** The security of AES depends not only on the cipher itself, but also on how the cipher is used.

<br>

## 🎯 Objectives

<table>
<tr>
<td width="50%" valign="top">

**🔐 Encryption**
- AES-128 encryption
- ECB mode
- CBC mode
- PKCS#7 padding
- Random CBC IV

</td>
<td width="50%" valign="top">

**🔍 Analysis**
- Display ciphertext blocks
- Detect repeated blocks
- Compare ECB and CBC
- Verify decryption
- Demonstrate pattern leakage

</td>
</tr>
</table>

<br>

## 🧪 Experiment

### Input

The experiment uses intentionally repeated data:

```
TEMP=30C;TEMP=30C;TEMP=30C;
TEMP=30C;TEMP=30C;TEMP=30C;
```

The repeated values make the difference between ECB and CBC easier to observe.

<br>

## ⚔️ ECB vs CBC

| Feature | 🔴 ECB | 🟢 CBC |
|---|:---:|:---:|
| **Initialization Vector** | ❌ No | ✅ Yes |
| **Chaining** | ❌ No | ✅ Yes |
| **Identical Plaintext Blocks** | ⚠️ Same Ciphertext | ✅ Different Ciphertext |
| **Pattern Leakage** | 🔴 High | 🟢 Reduced |
| **Suitable for General Data** | ❌ No | ⚠️ Legacy Mode |

<br>

### 🔴 ECB — Pattern Leakage

ECB encrypts every block independently.

```
┌──────────────────┐
│ Plaintext Block  │
└────────┬─────────┘
         │
         ▼
   ┌───────────┐
   │    AES    │
   │    KEY    │
   └─────┬─────┘
         │
         ▼
┌──────────────────┐
│ Ciphertext Block │
└──────────────────┘
```

Therefore:

```
Same Plaintext
      ↓
Same Key
      ↓
Same Ciphertext
```

This means repeated data can produce repeated ciphertext blocks.

<br>

### 🟢 CBC — Chaining

CBC combines each plaintext block with the previous ciphertext block.

```
                 Random IV
                    │
                    ▼
Plaintext ── XOR ──► AES ──► Ciphertext
                    ▲             │
                    │             │
                    └──── XOR ◄───┘
```

This prevents identical plaintext blocks from directly producing identical ciphertext blocks.

<br>

## 📊 Block Analysis

AES operates on blocks of:

```
16 bytes
```

The program displays every ciphertext block and calculates:

```python
len(ecb_blocks)
len(set(ecb_blocks))
```

and:

```python
len(cbc_blocks)
len(set(cbc_blocks))
```

This allows the experiment to detect repeated ciphertext blocks.

<br>

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 AES-128 | Uses a 128-bit AES key |
| 🔴 ECB | Demonstrates pattern leakage |
| 🟢 CBC | Demonstrates block chaining |
| 🎲 Random IV | Generates a new IV for CBC |
| 📦 Block Analysis | Displays 16-byte ciphertext blocks |
| 🔍 Pattern Detection | Counts repeated blocks |
| 🔓 Decryption | Recovers original plaintext |
| ✅ Verification | Confirms successful encryption/decryption |

<br>

## 🛠️ Installation

Install PyCryptodome:

```bash
pip install pycryptodome
```

Then run the notebook in **Google Colab** or **Jupyter Notebook**.

<br>

## 📁 Project Structure

```
AES-Security-Analysis/
│
├── 📓 Untitled0.ipynb
└── 📄 README.md
```

<br>

## ✅ Expected Output

The program verifies that both encryption modes successfully recover the original plaintext:

```
ECB: Decryption successful.
CBC: Decryption successful.
```

The security analysis should show that ECB may contain repeated ciphertext blocks, while CBC produces different blocks for the repeated plaintext pattern.

<br>

## 🛡️ Security Note

> This project is designed for **educational purposes**.
>
> ECB should generally be avoided for encrypting structured or multi-block data because it can reveal plaintext patterns.
>
> CBC reduces this particular problem but does not provide authentication or integrity protection. For modern applications, an authenticated encryption mode such as **AES-GCM** is generally preferred.

<br>

<div align="center">

### 🔐 Key Takeaway

**AES is strong, but the encryption mode matters.**

<br>

🔴 **ECB** → Pattern Leakage ⚠️
&nbsp;&nbsp;&nbsp;&nbsp;
🟢 **CBC** → Chaining + Random IV 🔒

<br>

⭐ *Cryptography Experiment* ⭐
Built for learning and security analysis

</div>
