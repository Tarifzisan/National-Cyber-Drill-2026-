# Email-Security-2 — Identifying the Upstream IP and Timezone

## Challenge Information

- **Category:** Email Security / Email Header Analysis
- **Difficulty:** Easy
- **Target:** `http://114.130.119.18:10006/`
- **Objective:** Identify the earliest upstream IP address in `X-Forwarded-For` and the timezone offset in the sender workstation's `Received` header.

## Investigation

### Step 1: Download the email evidence

```bash
curl -s http://114.130.119.18:10006/artifact -o artifact.html
```

### Step 2: Extract relevant headers

```bash
grep -nE 'X-Forwarded-For|Received:' artifact.html
```

Relevant output:

```text
X-Forwarded-For: 192.0.2.88, 203.0.113.199
```

And:

```text
Received: from unknown (HELO DESKTOP-9K2L8P) (203.0.113.199)
        by api-worker-09.internal with ESMTPA id 102938475
        (Authenticated sender: svc_billing_api@vendor-billing.example.net);
        Mon, 30 Nov 2026 11:21:54 -0300
```

### Step 3: Analyze X-Forwarded-For

The `X-Forwarded-For` header contains two IP addresses:

```text
192.0.2.88, 203.0.113.199
```

The leftmost address is the earliest upstream IP recorded in this header.

Therefore:

```text
192.0.2.88
```

### Step 4: Identify the timezone offset

The sender workstation's `Received` line contains:

```text
Mon, 30 Nov 2026 11:21:54 -0300
```

The timezone offset is:

```text
-0300
```

## Final Answer

```text
NDC2026{192.0.2.88, -0300}
```

## Key Takeaways

- `X-Forwarded-For` can preserve upstream client IP information.
- The leftmost IP is generally the originating client IP in a trusted proxy chain, but the header can be spoofed if not sanitized.
- `Received` timestamps can reveal the sender-side timezone offset.
- Always correlate IP addresses with the complete mail delivery path.

**Tools Used:** Kali Linux, curl, grep, email header analysis.
