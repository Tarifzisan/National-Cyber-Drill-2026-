# Q3 — Sector Size Identification

![Status](https://img.shields.io/badge/status-solved-brightgreen?style=flat-square)
![Category](https://img.shields.io/badge/category-file--system-blue?style=flat-square)

> **Challenge:** Determine the sector size of the file system in bytes.
>
> **Question:** What is the sector size of the file system?
>
> **Flag Format:** `NCD2026{Sector size in bytes}`

---

## 🎯 Answer

```text
NCD2026{512}
```

---

## 🔬 Methodology

To determine the sector size of the NTFS file system, I used The Sleuth Kit (`fsstat`) and verified the result by examining the NTFS BIOS Parameter Block (BPB).

### Step 1: Identify the Sector Size Using fsstat

I used the following command to retrieve the file system metadata:

```bash
fsstat -o 8064 evidence.001 | grep -i "sector size"
```

Output:

```text
Sector Size: 512
```

The output indicates that each sector contains **512 bytes**.

### Step 2: Verify Using the NTFS Boot Sector

The NTFS BIOS Parameter Block stores the bytes-per-sector value at offset `0x0B` (11) within the volume boot sector.

Since the partition starts at sector `8064`, its byte offset is:

```text
8064 × 512 = 4,128,768
```

I used `xxd` to examine the two-byte BPB field:

```bash
xxd -s $((8064*512 + 11)) -l 2 evidence.001
```

Output:

```text
... 0002
```

The bytes are stored in little-endian format:

```text
00 02  →  0x0200  →  512 bytes
```

This independently confirms the sector size reported by `fsstat`.

---

## 🧾 Evidence Summary

| Examination | Result |
|---|---|
| Partition Start Sector | `8064` |
| BPB Bytes Per Sector Offset | `0x0B` |
| BPB Value (Little-Endian) | `0x0200` |
| Sector Size | `512 bytes` |

---

## 📌 Conclusion

The sector size was identified using `fsstat` and independently verified by examining the Bytes Per Sector field in the NTFS BIOS Parameter Block.

The file system uses **512 bytes per sector**.

**Final Flag:**

```text
NCD2026{512}
```
