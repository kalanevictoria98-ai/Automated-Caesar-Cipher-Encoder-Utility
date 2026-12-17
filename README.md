# Caesar Cipher Encoder

A lightweight Python implementation of a **Caesar Cipher** that encrypts plaintext messages using a fixed forward shift of **15 positions**. Built using pure Python with zero external dependencies, this project demonstrates classical substitution cryptography, ASCII character manipulation, and modular arithmetic.

---

## Overview

The Caesar cipher is one of the earliest known substitution ciphers, where each letter in the plaintext is replaced by a letter a fixed number of positions down the alphabet. 

This module (`cipher.py`) applies a cyclical **ROT15** (shift of `15`) transformation while preserving character case, spacing, numbers, and punctuation.

### Key Features
* **Cyclical Alphabet Wrapping:** Uses modulo 26 arithmetic (`% 26`) so letters past `Z` wrap seamlessly back to `A`.
* **Case Preservation:** Processes uppercase (`A–Z`) and lowercase (`a–z`) letters independently.
* **Non-Alphabetic Integrity:** Leaves spaces, digits, and special characters completely unchanged.
* **Zero Dependencies:** Uses only Python’s built-in `ord()` and `chr()` functions.
---

## How It Works

The `encode_message(message)` function iterates through each character in the input string and applies the following logic:

1. **Lowercase Letters (`a–z`):** Converts the character to a 0–25 index using `ord(char) - ord('a')`, adds `15`, applies `% 26` to wrap around the alphabet, and converts it back to a character via `chr()`.
2. **Uppercase Letters (`A–Z`):** Applies the exact same shift calculation anchored to `ord('A')`.
3. **Other Characters:** Appends spaces, punctuation, and symbols directly to the output string without modification.

---

## Getting Started

### Prerequisites
* Python 3.x

### Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Run the encoder:**
   ```bash
   python cipher.py
   ```

3. **Enter a message when prompted:**
   ```text
   Enter message to encode: Hello, World!
   Encoded message: Wtaad, Ldgas!
   ```

---

## Cryptanalysis & Security Context

While useful for understanding fundamental cryptographic concepts like substitution and modular arithmetic, the Caesar cipher is **not secure for modern data protection**:

* **Small Keyspace:** With only 25 possible non-trivial shifts, an attacker can easily break the ciphertext via a brute-force attack in seconds.
* **Frequency Analysis:** Because each plaintext letter always maps to the exact same ciphertext letter, the cipher preserves letter frequency patterns, making it vulnerable to statistical analysis.

For real-world confidentiality, modern symmetric encryption standards such as **AES-256** or **ChaCha20** should be used instead.
