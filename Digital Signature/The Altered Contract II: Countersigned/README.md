# The Altered Contract II: Countersigned

**Category:** Digital Forensics  
**Flag:** `NCD2026{byterange_beats_the_eye}`

## Challenge Overview

The challenge provided a ZIP archive containing a digitally signed PDF and a certificate authority file.

The objective was to investigate the PDF, identify modifications made after the original signature, and recover the authorization reference hidden in the original document revision.

## 1. Inspect the Archive

The ZIP archive contained:

- `Notification_of_Award_v2.pdf`
- `issuing_CA.pem`

The PDF was the primary artifact for investigation.

## 2. Identify PDF Revisions and Signatures

First, I searched for PDF end-of-file markers and digital signature ByteRange entries.

```bash
grep -abo '%%EOF' Notification_of_Award_v2.pdf
grep -abo 'ByteRange *\[[^]]*\]' Notification_of_Award_v2.pdf
```

The PDF contained **5 `%%EOF` markers**, indicating multiple incremental updates.

Two digital signatures were identified.

**Signature 1 — CPTU Deputy Director**

```text
ByteRange [0 3185 10929 618]
```

The signature covered:

- First range: `0–3184`
- Second range: `10929–11546`

Therefore, the signed revision ended at:

```text
10929 + 618 = 11547
```

**Signature 2 — Contractor MD**

```text
ByteRange [0 13670 21418 555]
```

Its signed revision ended at:

```text
21418 + 555 = 21973
```

The second signature covered a later revision, including modifications introduced after the officer had signed the document.

## 3. Recover the Original Signed Revision

To inspect exactly what the CPTU Deputy Director approved, I extracted the PDF up to the end of the first signature's ByteRange.

```bash
head -c 11547 Notification_of_Award_v2.pdf > r1.pdf
```

Next, I extracted the document's text:

```bash
pdftotext -layout r1.pdf -
```

The recovered revision revealed:

- **Awarded to:** PADMA CONSTRUCTION LTD.
- **Contract Value:** BDT 4,85,00,000
- **Authorization Reference (Part 1 of 2):**

```text
NCD2026{byterange_beats_
```

A note in the document indicated that the second part was stored in the PDF's Subject property.

## 4. Recover the Original Subject Metadata

Later incremental updates had replaced the `/Subject` metadata with different values, such as:

- `Contractor acceptance copy`
- `Notification of Award`

However, the original officer-signed revision still contained the original Subject value.

It was stored as UTF-16BE hexadecimal data with a `feff` BOM.

I decoded the extracted hexadecimal string using Python:

```python
bytes.fromhex(hexstr).decode('utf-16-be')
```

The decoded metadata was:

```text
Authorization reference part 2 of 2: the_eye}
```

Therefore, the second part of the flag was:

```text
the_eye}
```

## 5. Reconstruct the Flag

Combining both recovered parts:

```text
Part 1: NCD2026{byterange_beats_
Part 2: the_eye}
```

**Final Flag:**

```text
NCD2026{byterange_beats_the_eye}
```

## Key Takeaways

- **PDF ByteRange Analysis:** Digital signatures authenticate specific byte ranges rather than automatically guaranteeing the integrity of every subsequent revision.
- **Incremental Updates:** PDF documents can be modified by appending new revisions while preserving previously signed content.
- **Signature Validation:** A later valid signature does not prove that an earlier signer's approved document remained unchanged.
- **Metadata Forensics:** PDF metadata can preserve valuable evidence even when later revisions overwrite its visible values.
- **Revision Recovery:** Extracting a PDF up to the end of a particular signature's ByteRange helps recover the corresponding signed revision.

## Conclusion

This challenge demonstrated how incremental PDF updates can be used to alter a document after it has been digitally signed.

By analyzing signature ByteRanges, recovering the original PDF revision, and decoding its metadata, I successfully identified the modifications and recovered the hidden authorization reference.

**The key lesson: A valid digital signature does not necessarily mean the document currently displayed is the document originally approved.**
