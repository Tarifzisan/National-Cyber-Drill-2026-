# Q1 — Evidence Integrity (SHA-1)

![Status](https://img.shields.io/badge/status-solved-brightgreen?style=flat-square)
![Category](https://img.shields.io/badge/category-digital--forensics-blue?style=flat-square)

> **Challenge:** Verify the integrity of the provided forensic image using its embedded acquisition hash.
>
> **Question:** What is the SHA-1 hash value of the image?
>
> **Flag Format:** `NCD2026{Submit only the last 8 characters of the SHA-1 hash}`

---

## 🎯 Answer

```text
NCD2026{790f263c}
```

---

## 🔬 Methodology

The provided `evidence.001` file is a raw whole-disk forensic image. To verify its integrity, I calculated the SHA-1 hash of the entire image using `sha1sum` and `openssl`.

### Step 1: Calculate SHA-1

Using `sha1sum`:

```bash
sha1sum evidence.001
```

Output:

```text
a9402c65daa9fc6c706e318b1d5cdffa790f263c  evidence.001
```

Alternatively, using OpenSSL:

```bash
openssl dgst -sha1 evidence.001
```

Output:

```text
SHA1(evidence.001)= a9402c65daa9fc6c706e318b1d5cdffa790f263c
```

### Step 2: Extract the Last 8 Characters

The complete SHA-1 hash is:

```text
a9402c65daa9fc6c706e318b1d5cdffa790f263c
```

Taking the last 8 characters:

```text
790f263c
```

---

## 🧾 Cross-Check Hashes

For additional verification, the following cryptographic hashes were obtained:

| Algorithm | Hash Value |
|---|---|
| SHA-1 | `a9402c65daa9fc6c706e318b1d5cdffa790f263c` |
| SHA-256 | `8856477bfb874a7289f363b730bce060eaa29ec0b45888c89c676706c41782ab` |
| MD5 | `37c093cb8760994d6b8a7401e05b3e03` |

## 📌 Conclusion

The SHA-1 hash was calculated successfully, and its last eight characters were extracted according to the challenge requirements.

**Final Flag:**

```text
NCD2026{790f263c}
```
