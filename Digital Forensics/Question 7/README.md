# Q7 — Hash-Based File Identification

![Status](https://img.shields.io/badge/status-solved-brightgreen?style=flat-square)
![Category](https://img.shields.io/badge/category-hash--analysis-blue?style=flat-square)

> **Challenge:** Identify a file by comparing its MD5 hash against a known hash value.
>
> **Question:** Identify the filename of the file matching the following MD5 hash:
>
> `36bf3bc401bd13278f18d4eafd876540`
>
> **Flag Format:** `NCD2026{filename.extension}`

---

## 🎯 Answer

```text
NCD2026{animals.jpg}
```

---

## 🔬 Methodology

To identify the file matching the provided MD5 hash, I examined the Outlook PST mailbox and its extracted attachments.

### Step 1: Export Outlook Attachments

I used `pffexport` from the `libpff` toolkit to extract the mailbox contents, including attachments.

```bash
pffexport -m all "Outlook .pst files/target1.pst" -d ./pst_export
```

### Step 2: Locate Extracted Files

Next, I listed the extracted files to identify potential attachments.

```bash
find ./pst_export -type f -printf '%p  %s bytes\n'
```

Among the extracted files, I identified the attachment:

```text
animals.jpg
```

### Step 3: Verify the File Type

To verify that the extracted attachment was a JPEG image, I examined its initial bytes using `xxd`.

```bash
xxd -l 4 ./pst_export/.../animals.jpg
```

Output:

```text
00000000: ffd8 ffe0                             ....
```

The byte sequence `FF D8 FF E0` is consistent with a JPEG/JFIF file signature.

### Step 4: Verify the MD5 Hash

Finally, I calculated the MD5 hash of the extracted attachment:

```bash
md5sum ./pst_export/.../animals.jpg
```

The resulting hash matched the provided value:

```text
36bf3bc401bd13278f18d4eafd876540
```

This confirmed that `animals.jpg` was the target file.

---

## 🧾 Evidence Summary

| Field | Result |
|---|---|
| Provided MD5 | `36bf3bc401bd13278f18d4eafd876540` |
| Identified Filename | `animals.jpg` |
| File Extension | `.jpg` |
| File Type | JPEG Image |
| Magic Bytes | `FF D8 FF E0` |
| Analysis Tool | `pffexport`, `md5sum`, `xxd` |

---

## 📌 Conclusion

By extracting the Outlook mailbox attachments, examining their file signatures, and comparing their MD5 hashes, I successfully identified the file matching the provided hash value.

**Final Flag:**

```text
NCD2026{animals.jpg}
```
