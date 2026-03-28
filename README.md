# crackmes.one

Solutions to reverse engineering challenges from [crackmes.one](https://crackmes.one/), demonstrating binary analysis and patching techniques.

![x86](https://img.shields.io/badge/Arch-x86-red)
![Linux](https://img.shields.io/badge/Platform-Linux-yellow)
![Reverse Engineering](https://img.shields.io/badge/Category-Reverse%20Engineering-blueviolet)

## Solved Challenges

### XORcist

**Challenge:** [XORcist on crackmes.one](https://crackmes.one/crackme/684f47bd2b84be7ea774390e)

**Technique:** Binary patching with NOP instructions

The solution patches two locations in the ELF binary, replacing conditional jump instructions with `NOP` (`0x90`) bytes to bypass the validation logic:

| Offset | Patch | Effect |
|--------|-------|--------|
| `0x1596` (5526) | `0x90 0x90` | NOP out first conditional check |
| `0x159D` (5533) | `0x90 0x90` | NOP out second conditional check |

**Applying the patch:**

```bash
chmod +x XORcist/solution_1/patch.sh
./XORcist/solution_1/patch.sh
```

The patch script uses `dd` with `conv=notrunc` to overwrite specific bytes in the binary without truncation.

## Tools Used

| Tool | Purpose |
|------|---------|
| `dd` | Binary patching at specific offsets |
| Disassembler (e.g., Ghidra, radare2) | Static analysis of the binary |

## Project Structure

```
crackmes.one/
├── README.md
└── XORcist/
    └── solution_1/
        └── patch.sh    # NOP patch script using dd
```

## License

This project is provided as-is for educational purposes. The original crackme binaries are the property of their respective authors on crackmes.one.
