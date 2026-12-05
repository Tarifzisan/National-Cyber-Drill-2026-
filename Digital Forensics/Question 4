# Q4 — Partition Start Sector

![Status](https://img.shields.io/badge/status-solved-brightgreen?style=flat-square)
![Category](https://img.shields.io/badge/category-partitioning-blue?style=flat-square)

> **Challenge:** Determine the starting sector number of the allocated space.
>
> **Question:** At which sector does the evidence partition begin?
>
> **Flag Format:** `NCD2026{Sector number}`

---

## 🎯 Answer

```text
NCD2026{8064}
```

---

## 🔬 Methodology

To determine the starting sector of the allocated space, I examined the Master Boot Record (MBR) partition table using `mmls`, a tool from The Sleuth Kit.

### Step 1: Examine the Partition Table

I executed the following command:

```bash
mmls evidence.001
```

Output:

```text
Slot      Start        End          Length       Description
00:  0000000000   0000000000   0000000001   Unallocated
01:  0000008064   0003919871   0003911808   NTFS (0x07)
02:  0003919872   0003919872   0000000001   Unallocated
```

### Step 2: Identify the Starting Sector

From the partition table, the NTFS partition begins at sector:

```text
8064
```

This value represents the partition's starting Logical Block Address (LBA).

### Step 3: Calculate the Byte Offset

Using the previously identified sector size of 512 bytes:

```text
Byte Offset = Starting Sector × Sector Size

            = 8064 × 512

            = 4,128,768 bytes
```

In hexadecimal:

```text
4,128,768 = 0x3F0000
```

---

## 🧾 Evidence Summary

| Field | Value |
|---|---|
| Partition Type | `NTFS (0x07)` |
| Starting Sector (LBA) | `8064` |
| Starting Sector (Hex) | `0x1F80` |
| Sector Size | `512 bytes` |
| Partition Byte Offset | `4,128,768` (`0x3F0000`) |
| Partition Length | `3,911,808` sectors |

---

## 📌 Conclusion

By analyzing the MBR partition table with `mmls`, I identified that the allocated NTFS partition starts at **sector 8064**.

**Final Flag:**

```text
NCD2026{8064}
```
