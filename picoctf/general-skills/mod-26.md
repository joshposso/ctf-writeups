# Mod 26

**Competition:** picoCTF 2024
**Category:** General Skills
**Points:** 10
**Difficulty:** Easy

## Description

> Cryptography can be easy, do you know what ROT13 is?
> `cvpbPGS{arkg_gvzr_gel_n_qvssrerag_pvcure_8675309}`

## Approach

The hint is right there in the title — "Mod 26" — and the challenge tells me outright that it's ROT13. ROT13 is just a Caesar cipher with a shift of 13. Because the alphabet has 26 letters, applying ROT13 twice gets you back to the original, which makes encoding and decoding the same operation.

First thing I noticed: the ciphertext starts with `cvpbPGS{` — exactly 4 lowercase letters, 3 uppercase, then a brace. picoCTF flags always look like `picoCTF{...}`. So if my decode is correct, `cvpb` should become `pico` and `PGS` should become `CTF`. Quick mental check:

- `c` + 13 → `p` ✓
- `v` + 13 → `i` ✓
- `p` + 13 → `c` ✓
- `b` + 13 → `o` ✓

Confirmed it's straight ROT13. From there I had two options: pipe it through `tr` on the command line, or just paste it into CyberChef. I went with `tr` because I wanted to get used to doing things in the terminal.

## Solution

```bash
echo 'cvpbPGS{arkg_gvzr_gel_n_qvssrerag_pvcure_8675309}' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

`tr` does a character-by-character translation — the first set maps to the second. Capital `A-Z` maps to `N-Z` followed by `A-M` (which is a 13-character rotation of the alphabet), and the same for lowercase. Digits and underscores aren't in the translation set, so they pass through unchanged.

I also double-checked it with a one-liner in Python because I wanted to be sure I had the `tr` ranges right:

```python
import codecs
print(codecs.decode('cvpbPGS{arkg_gvzr_gel_n_qvssrerag_pvcure_8675309}', 'rot_13'))
```

Both gave the same result.

## Flag

`picoCTF{next_time_try_a_different_cipher_8675309}`

## What I Learned

- ROT13 is its own inverse — encode and decode are the same function. That's a property of any Caesar cipher where the shift is exactly half the alphabet length.
- Python's `codecs` module has `rot_13` built in, which is a nice shortcut.
- `tr` is great when I want to do a character-class transform without writing any code at all. The trick is to remember the second set is a rotation of the first.
- The bigger lesson: any cipher that maps each letter to exactly one other letter is broken by frequency analysis the moment the ciphertext is more than a few words long. Caesar/ROT-anything is fine as an obfuscation puzzle but never as real crypto.
