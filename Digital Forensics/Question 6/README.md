# Q6 — Document Author Email Identification

![Status](https://img.shields.io/badge/status-solved-brightgreen?style=flat-square)
![Category](https://img.shields.io/badge/category-email--forensics-blue?style=flat-square)

> **Challenge:** Identify the email address of the first author of the document titled `Measuring the Impact of Globalization`.
>
> **Question:** What is the email address associated with the first author?
>
> **Flag Format:** `NCD2026{Email address}`

---

## 🎯 Answer

```text
NCD2026{broadech@nhc.edu}
```

---

## 🔬 Methodology

To identify the email address associated with the document's first author, I examined the Outlook mailbox artifacts and the exported email headers available in the forensic image.

### Step 1: Export Outlook Mailbox Data

I used `pffexport` from the `libpff` toolkit to extract the contents of the Outlook PST file.

```bash
pffexport -m all "Outlook .pst files/target1.pst" -d ./pst_export
```

This extracted the mailbox contents and associated message information for further analysis.

### Step 2: Search Email Headers

Next, I searched the exported files for email header fields such as `From`, `To`, and `Reply-To`.

```bash
grep -RaiE '^(From|To|Reply-To):' ./pst_export | head
```

These fields help identify the email addresses associated with the relevant correspondence.

### Step 3: Examine Supporting Evidence

I also identified a supporting artifact:

```text
/Outlook Files/Email Headers.docx
```

The document contains an exported email header block associated with the relevant message.

Upon examining the header information, I identified the following email address:

```text
broadech@nhc.edu
```

---

## 🧾 Evidence Summary

| Field | Result |
|---|---|
| Target Document | `Measuring the Impact of Globalization` |
| First Author Email | `broadech@nhc.edu` |
| Supporting Artifact | `Email Headers.docx` |
| Additional Evidence | Outlook PST mailbox |
| Analysis Tool | `libpff` / `pffexport` |

---

## 📌 Conclusion

By examining the exported Outlook mailbox data and supporting email header artifacts, I identified the email address associated with the first author of the target document.

**Final Flag:**

```text
NCD2026{broadech@nhc.edu}
```
