# Email-Security-1 — Identifying the Internal Relay Hostname

## Challenge Information

- **Category:** Email Security / Email Forensics
- **Difficulty:** Easy–Medium
- **Target:** `http://114.130.119.18:10006/`
- **Objective:** Identify the internal relay hostname where the attacker first authenticated.

## Investigation

The challenge provided a suspicious invoice email claiming to originate from a legitimate vendor billing portal.

The email passed SPF, DKIM, and DMARC authentication checks. However, successful authentication does not necessarily mean the sender's account is trustworthy. A compromised vendor account can send authenticated malicious emails.

### Step 1: Retrieve the email artifact

```bash
curl -s http://114.130.119.18:10006/artifact -o artifact.html
```

### Step 2: Inspect email headers

```bash
grep -nE 'Received:|Authentication-Results|Authenticated sender' artifact.html
```

Relevant output:

```text
Received: from mx-edge02.corp-target.example.com (10.24.18.9)

Received: from o4.mail.vendor-billing.example.net (198.51.100.44)

Received: from (helo=api-worker-09.internal)
        by o4.mail.vendor-billing.example.net

Received: from unknown (HELO DESKTOP-9K2L8P) (203.0.113.199)
        by api-worker-09.internal with ESMTPA id 102938475
        (Authenticated sender: svc_billing_api@vendor-billing.example.net);
```

### Step 3: Analyze the Received headers

Email servers append `Received` headers as messages travel through the mail infrastructure.

The important entry is:

```text
by api-worker-09.internal with ESMTPA
(Authenticated sender: svc_billing_api@vendor-billing.example.net)
```

This indicates that the sender authenticated through the internal relay named `api-worker-09.internal`.

The workstation hostname was `DESKTOP-9K2L8P`, but the question specifically asks for the internal relay hostname.

## Final Answer

```text
NDC2026{api-worker-09.internal}
```

## Key Takeaways

- Always inspect the complete email header.
- `Received` headers help reconstruct email delivery paths.
- `ESMTPA` indicates authenticated SMTP submission.
- SPF, DKIM, and DMARC passing does not rule out vendor account compromise.

**Tools Used:** Kali Linux, curl, grep, email header analysis.
