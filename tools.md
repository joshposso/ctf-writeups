# Tools

A running list of the tools I reach for during CTF challenges. Each one links to its homepage or repo so I can re-install on a fresh machine.

## General

- **Python 3** — go-to scripting language for one-offs, decoders, and exploit harnesses.
- **CyberChef** — https://gchq.github.io/CyberChef/ — browser-based "swiss army knife" for encoding/decoding, hashing, and quick transforms.
- **netcat (`nc`)** — banner grabbing, raw TCP I/O for service-based challenges.
- **`file`** — first thing I run on any unknown binary or blob to figure out what it actually is.

## Cryptography

- **hashcat** — GPU-accelerated password/hash cracking.
- **John the Ripper** — classic CPU-based cracker, handy for less common hash formats.
- **openssl** — RSA/AES primitives, key/cert inspection, base64.
- **RsaCtfTool** — https://github.com/RsaCtfTool/RsaCtfTool — automates common RSA attacks (small e, Wiener, Fermat, factordb lookups).
- **SageMath** — for number-theory-heavy challenges (discrete log, lattice attacks, polynomial work).

## Web Exploitation

- **Burp Suite Community** — proxy/intercept requests, fuzz parameters, replay with modifications.
- **curl** — fast for scripted request flows and inspecting headers/cookies.
- **Browser DevTools** — page source, network tab, cookie/storage inspection, JS console.
- **sqlmap** — automated SQL injection detection and exploitation.
- **ffuf / gobuster** — directory and parameter fuzzing.

## Forensics

- **Wireshark** — packet capture analysis (`.pcap` / `.pcapng`).
- **binwalk** — find and extract embedded files (zips, images, firmware) inside other files.
- **exiftool** — image and document metadata.
- **strings** — pull printable ASCII/UTF strings out of a binary or blob.
- **hexdump / xxd** — byte-level inspection of files.
- **Autopsy** — disk image and filesystem forensics GUI.
- **steghide / zsteg / stegsolve** — steganography in images and audio.

## Binary Exploitation / Reverse Engineering

- **Ghidra** — free decompiler and disassembler. Main static-analysis tool.
- **GDB + GEF/pwndbg** — dynamic analysis, debugging, exploit dev.
- **objdump** — quick disassembly without launching a full IDE.
- **ltrace / strace** — trace library and syscall activity during execution.
- **pwntools** — Python library for writing exploits (process I/O, ROP, shellcode helpers).
- **radare2 / rizin** — command-line reverse engineering framework.
- **checksec** — quickly inspect binary protections (NX, PIE, RELRO, canary).

## Misc

- **Docker** — for running challenge environments and disposable VMs without polluting my host.
- **Git** — version-control my solve scripts and notes.
- **tmux** — split-pane workflow when juggling a debugger, exploit script, and remote service at once.
