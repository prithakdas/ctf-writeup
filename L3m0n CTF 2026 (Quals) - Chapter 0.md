# L3m0n CTF 2026 (Quals) — Chapter 0

**Author:** Prithak Das  
**Platform:** L3m0nCTF beginner labs  
**Scope:** Chapter 0 challenge collection

> Metadata such as author, points, and difficulty was not available for individual challenges in the retained conversation. Confirmed results are distinguished from unverified notes.

## Challenge Inventory

| Challenge | Topic | Evidence |
|---|---|---|
| Cookie Monster’s Jar | Web / cookies | Flag confirmed |
| Villain’s Login | Web / authentication | Flag confirmed |
| Strings Attached | Strings / reverse engineering | User terminal confirmed |
| Overflowing Ooze | Pwn / buffer overflow | Local behavior demonstrated; hosted flag not confirmed |
| Snapshot Secrets | Forensics / EXIF | Metadata output confirmed |
| Identity Crisis | Forensics / image repair | Earlier result, not independently confirmed |
| Wiretap Whiskers | Forensics / traffic analysis | Earlier result; transcript not retained |
| Magic Number | Pwn / memory overwrite | Hosted flag confirmed |
| Candy Shop Overflow | Misc / integer overflow | Hosted flag confirmed |
| Secret Decoder Ring | Crypto / decoding | Details not retained for verification |
| Layers of the Onion | Forensics | Details not retained for verification |
| XOR Hero | Crypto / XOR | Details not retained for verification |
| Behind the Curtain | Misc | Details not retained for verification |
| Snake Charmer | Misc / scripting or input logic | Details not retained for verification |
| Gadget’s Crackme | Reverse engineering | Details not retained for verification |

## Magic Number — Pwn / Memory Corruption

The challenge program used a 32-byte buffer followed by an unsigned integer field named `secret`. Unsafe `gets()` input could overflow the buffer and overwrite the adjacent field.

Relevant logic:

```c
struct {
    char spell[32];
    unsigned int secret;
} book;

book.secret = 0;
gets(book.spell);

if (book.secret == 0x6e306d33) {
    // print flag
}
```

The target was `0x6e306d33`. In little-endian byte order, the bytes are `33 6d 30 6e`, or ASCII `3m0n`.

Confirmed payload: 32 `A` characters followed by `3m0n`.

Local demonstration command shown in the conversation:

```bash
python3 -c 'print("A"*32 + "3m0n")' | ./magic
```

The hosted output confirmed the secret value and success branch. Local reproduction also worked, but the local flag file was absent.

**Confirmed flag:**

```
L3m0n{99211fb421de7faa767937a2451338ee}
```

**Lesson:** Unsafe input can overwrite adjacent structure fields. Buffer boundaries, structure layout, and endianness matter when targeting a numeric value.

## Candy Shop Overflow — Misc / Integer Overflow

The Golden Flag Bar cost 1,000,000 coins. The program multiplied price by quantity into a signed 32-bit `int`, then compared the calculated total against the wallet.

Relevant logic:

```c
int total = menu[choice - 1].price * qty;

if (total > wallet) {
    // insufficient funds
}

wallet -= total;

if (choice == 4) {
    // print flag
}
```

Confirmed hosted input:

```
Menu choice: 4
Quantity: 2148
```

Arithmetic:

```
1,000,000 × 2,148 = 2,148,000,000
```

That exceeds the maximum signed 32-bit integer (2,147,483,647). The challenge showed the wrapped value:

```
-2,146,967,296
```

The negative total passed the `total > wallet` check. Subtracting a negative value increased the wallet. The hosted lab showed the wallet as **2,146,967,396** and returned the flag.

**Confirmed flag:**

```
L3m0n{ce9a10a23c2e29a7a001d321d177f668}
```

**Lessons:** Validate quantity limits, use checked arithmetic or wider intermediate types, reject invalid negative totals, and never use an overflowed value for payment or authorization decisions.

## Other Challenge Notes

- **Cookie Monster’s Jar:** confirmed flag `L3m0n{ea00ae29b665dcc28b7168e55291c133}`. The full request sequence is not retained.
- **Villain’s Login:** confirmed flag `L3m0n{6decfe706de49799146a988b599e476a}`. Exact exploitation details are not retained.
- **Strings Attached:** user terminal output confirmed `L3m0n{a659f74d32b844aa086c18b1ecc30a71}`; detailed command transcript is not retained.
- **Overflowing Ooze:** local test showed 16 `A` characters plus `B` overwrote the adjacent `is_admin` value to 66 and reached the admin branch. The local flag file was missing; hosted flag is not confirmed.
- **Snapshot Secrets:** user-provided ExifTool output confirmed the flag in the EXIF User Comment: `L3m0n{d4a8428dbfbbc956e0203a634f14644f}`.
- **Identity Crisis:** PNG signature repair and a flag were previously reported, but the exact result is not independently confirmed in the retained evidence.
- **Wiretap Whiskers:** a plaintext HTTP traffic-analysis result was previously reported; packet evidence is not retained.
- **Secret Decoder Ring, Layers of the Onion, XOR Hero, Behind the Curtain, Snake Charmer, Gadget’s Crackme:** discussed as solved, but detailed evidence and exact accepted flags are not retained in this context. No commands or flags are fabricated here.

## Verified Flag Appendix

| Challenge | Flag |
|---|---|
| Cookie Monster’s Jar | `L3m0n{ea00ae29b665dcc28b7168e55291c133}` |
| Villain’s Login | `L3m0n{6decfe706de49799146a988b599e476a}` |
| Strings Attached | `L3m0n{a659f74d32b844aa086c18b1ecc30a71}` |
| Snapshot Secrets | `L3m0n{d4a8428dbfbbc956e0203a634f14644f}` |
| Magic Number | `L3m0n{99211fb421de7faa767937a2451338ee}` |
| Candy Shop Overflow | `L3m0n{ce9a10a23c2e29a7a001d321d177f668}` |

## Conclusion

Chapter 0 introduced practical fundamentals across web logic, metadata forensics, memory corruption, integer overflow, decoding, and reverse engineering. The central lesson is to verify evidence, understand how vulnerable operations affect program state, and distinguish confirmed hosted results from local demonstrations or unverified notes.
