# Email-Security-4 — MIME Boundary and Authentication Bypass

## Challenge Information

- **Category:** Email Security / MIME Forensics
- **Difficulty:** Medium
- **Target:** `http://114.130.119.18:10006/`
- **Objective:** Investigate the suspicious invoice email and identify the hidden forensic flag.

## Investigation

The email contained multiple MIME parts, including plain-text content, HTML content, and attachments.

The challenge required examining the raw MIME structure rather than relying only on the email's visual preview.

### Step 1: Download the raw email artifact

```bash
curl -s http://114.130.119.18:10006/artifact -o artifact.html
```

### Step 2: Identify MIME boundaries

```bash
grep -inE 'boundary|Content-Type|Content-Transfer-Encoding' artifact.html
```

Relevant output:

```text
Content-Type: multipart/mixed;
boundary="----=_OuterBoundary_9910283"

Content-Type: multipart/alternative;
boundary="----=_InnerBoundary_4829101"
```

The message uses nested MIME structures:

- Outer boundary: `----=_OuterBoundary_9910283`
- Inner boundary: `----=_InnerBoundary_4829101`

The outer multipart structure contains the email body and attachments. The inner multipart structure separates the plain-text and HTML versions of the message.

### Step 3: Inspect authentication results

```bash
grep -inE 'Authentication-Results|spf=|dkim=|dmarc=' artifact.html
```

The artifact reports:

```text
spf=pass
dkim=pass
dmarc=pass
```

These results indicate that the message passed the recorded authentication checks.

However, authentication validates aspects of the sending infrastructure and domain alignment. It does not establish that the sender's account or message content is benign.

The suspicious vendor-side authenticated submission is an important indicator of possible account compromise.

### Step 4: Inspect the complete MIME structure

```bash
less artifact.html
```

Inspect the boundaries, encoded body parts, and attachment declarations.

The investigation revealed suspicious MIME construction and authentication-related evidence.

## Final Answer

```text
CTF{m1m3_b0und4ry_4nd_4uth_byp4ss_2026}
```

## Key Takeaways

- Understand the difference between `multipart/mixed` and `multipart/alternative`.
- Inspect MIME boundaries to reconstruct email contents.
- Decode Base64 MIME sections when necessary.
- SPF, DKIM, and DMARC passing does not eliminate the possibility of account compromise.
- Never rely exclusively on the email's graphical preview.

**Tools Used:** Kali Linux, curl, grep, less, MIME analysis.
