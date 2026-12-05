# Email-Security-5 — Detecting an HTML Smuggling Payload

## Challenge Information

- **Category:** Email Security / HTML Smuggling / Forensics
- **Difficulty:** Medium
- **Target:** `http://114.130.119.18:10006/`
- **Objective:** Investigate the suspicious HTML attachment and recover the hidden flag.

## Investigation

The email contained two attachments:

1. `INV-99281_Remittance.html`
2. `INV-99281_Invoice_Notice.pdf`

The HTML attachment contained a JavaScript variable holding a Base64-encoded payload.

### Step 1: Download the HTML attachment

```bash
curl -s \
http://114.130.119.18:10006/download/INV-99281_Remittance.html \
-o remittance.html
```

### Step 2: Inspect the HTML source

```bash
cat remittance.html
```

Relevant output:

```html
<script>
    // Simulated HTML Smuggling stub for CTF analysis
    const payloadB64 = "Q1RGe2h0bWxfc211Z2dsaW5nX3BheWxvYWRfZGV0ZWN0ZWR9";

    console.log("Initializing document blob assembly...");
</script>
```

The variable `payloadB64` contains an encoded string.

### Step 3: Decode the Base64 payload

Instead of executing the HTML file, decode the string directly.

```bash
echo 'Q1RGe2h0bWxfc211Z2dsaW5nX3BheWxvYWRfZGV0ZWN0ZWR9' | base64 -d
```

Decoded output:

```text
CTF{html_smuggling_payload_detected}
```

### Step 4: Understand the technique

HTML smuggling is a technique where malicious content can be reconstructed or delivered through browser-side JavaScript.

In this challenge, the attachment contains a simulated HTML smuggling stub with an encoded payload.

The important indicator was the Base64 variable:

```javascript
const payloadB64 = "...";
```

Decoding it revealed the hidden flag.

## Final Answer

```text
CTF{html_smuggling_payload_detected}
```

## Key Takeaways

- Always inspect suspicious HTML attachments as text.
- Search for Base64-encoded strings and JavaScript variables.
- Decode suspicious payloads without executing the original file.
- HTML smuggling can use browser-side JavaScript to reconstruct content.
- Static source analysis is often sufficient to identify suspicious payloads.

**Tools Used:** Kali Linux, curl, cat, base64.
