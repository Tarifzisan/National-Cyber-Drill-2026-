# Q2 — File System Identification

![Status](https://img.shields.io/badge/status-solved-brightgreen?style=flat-square)
![Category](https://img.shields.io/badge/category-file--system-blue?style=flat-square)

> **Challenge:** Identify the file system type used in the allocated space of the forensic image.
>
> **Question:** Identify the file system type used in the forensic image.
>
> **Flag Format:** `NCD2026{File system name}`

---

## 🎯 Answer

```text
NCD2026{NTFS}
```

---

## 🔬 Methodology

To identify the file system, I examined the partition table and the file system metadata of the provided forensic image using The Sleuth Kit (TSK).

### Step 1: Examine the Partition Table

First, I used `mmls` to inspect the partition layout:

```bash
mmls evidence.001
```

Output:

```text
Slot      Start        End          Length       Description
01:  0000008064   0003919871   0003911808   NTFS (0x07)
```

The partition type `0x07` indicates an NTFS-compatible partition type.

### Step 2: Identify the File System

Next, I used `fsstat` to examine the file system metadata:

```bash
fsstat -o 8064 evidence.001 | head -n 5
```

Output:

```text
FILE SYSTEM INFORMATION
--------------------------------------------
File System Type: NTFS
```

The output explicitly identifies the file system as **NTFS (New Technology File System)**.

### Step 3: Verify the Boot Sector Signature

The NTFS volume boot sector contains the ASCII signature:

```text
NTFS
```

This provides additional confirmation of the file system identification.

---

## 🧾 Evidence Summary

| Examination | Result |
|---|---|
| MBR Partition Type | `0x07` |
| Partition Description | NTFS |
| File System Signature | `NTFS    ` |
| TSK `fsstat` Result | `NTFS` |

---

## 📌 Conclusion

By examining the partition table, volume boot sector signature, and file system metadata using The Sleuth Kit, I successfully identified the file system as **NTFS**.

**Final Flag:**

```text
NCD2026{NTFS}
```
