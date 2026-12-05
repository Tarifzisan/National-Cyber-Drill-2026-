# Q5 — User Account Attribution

![Status](https://img.shields.io/badge/status-solved-brightgreen?style=flat-square)
![Category](https://img.shields.io/badge/category-digital--forensics-blue?style=flat-square)

> **Challenge:** Identify the full name and email address associated with the user account named `Smith`.
>
> **Question:** What are the full name and email address associated with the account?
>
> **Flag Format:** `NCD2026{Full Name, Email Address}`

---

## 🎯 Answer

```text
NCD2026{Martin Smith, martinsmith61725@gmail.com}
```

---

## 🔬 Methodology

To identify the user account information, I examined the Outlook-related artifacts stored in the forensic image. The evidence partition contained Outlook data files, including a Personal Storage Table (PST) mailbox.

### Step 1: Locate Outlook Artifacts

The relevant directory structure was:

```text
/Outlook Files/
├── Email Headers.docx
├── Outlook .dbx files/
└── Outlook .pst files/
    └── target1.pst
```

The `target1.pst` file was selected for further examination.

### Step 2: Examine the PST File

I used `libpff` utilities to inspect and export the mailbox contents.

First, I examined the PST metadata:

```bash
pffinfo target1.pst
```

Then, I exported the mailbox data:

```bash
pffexport -m all target1.pst -d ./pst_export
```

### Step 3: Extract Account Information

After examining the exported mailbox data and associated contact/message metadata, I identified the account information associated with the user named `Smith`.

The extracted details were:

- **Full Name:** Martin Smith
- **Email Address:** martinsmith61725@gmail.com

---

## 🧾 Evidence Summary

| Field | Extracted Information |
|---|---|
| Account Name | `Smith` |
| Full Name | `Martin Smith` |
| Email Address | `martinsmith61725@gmail.com` |
| Evidence Source | `target1.pst` |
| Analysis Tool | `libpff` |

---

## 📌 Conclusion

By analyzing the Outlook PST mailbox using `libpff` and examining its associated metadata, I successfully identified the full name and email address linked to the account named `Smith`.

**Final Flag:**

```text
NCD2026{Martin Smith, martinsmith61725@gmail.com}
```
