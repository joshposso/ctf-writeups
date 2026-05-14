# picoCTF

[picoCTF](https://picoctf.org) is a free, beginner-to-intermediate Capture The Flag run by Carnegie Mellon University's CyLab. It's broken into yearly competitions (picoCTF 2018, 2019, ... 2024) plus the **picoGym**, an always-on archive of every past challenge that's great for self-paced practice.

Categories I'm working through:

- **General Skills** — Linux, encoding, basic scripting.
- **Cryptography** — classical ciphers, modular arithmetic, RSA, AES misuse.
- **Web Exploitation** — cookies, sessions, SQL injection, JS introspection.
- **Forensics** — pcap analysis, file carving, metadata, steganography.
- **Binary Exploitation** — buffer overflows, format strings, ROP.
- **Reverse Engineering** — static analysis with Ghidra, dynamic analysis with GDB.

## Solved Challenges

| Challenge        | Category          | Points | Writeup                                                                |
| ---------------- | ----------------- | ------ | ---------------------------------------------------------------------- |
| Mod 26           | General Skills    | 10     | [writeup](./general-skills/mod-26.md)                                  |
| Cookies          | Web Exploitation  | 40     | [writeup](./web-exploitation/cookies.md)                               |

## Getting Started

If you're new to picoCTF and stumbled into this repo:

1. Make an account at [picoctf.org](https://picoctf.org).
2. Head to the **picoGym** — challenges are organized by category and difficulty, and you can solve them at your own pace.
3. Start with **General Skills** to get comfortable with the platform's web shell and challenge format, then branch out.
4. Read writeups *after* you've genuinely tried a challenge. The point of a CTF is the struggle — the flag is just the receipt.
