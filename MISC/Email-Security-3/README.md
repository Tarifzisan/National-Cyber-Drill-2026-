# Email-Security-3 — Detecting a Lookalike Reply-To Domain

## Challenge Information

- **Category:** Email Security / Phishing Analysis
- **Difficulty:** Easy
- **Target:** `http://114.130.119.18:10006/`
- **Objective:** Identify the lookalike domain used in the Reply-To address.

## Investigation

The email appeared to originate from a vendor billing portal.

However, attackers can manipulate the Reply-To address to redirect victims' responses to an attacker-controlled mailbox.

### Step 1: Retrieve the email artifact

```bash
curl -s http://114.130.119.18:10006/artifact -o artifact.html
```

### Step 2: Search for Reply-To

```bash
grep -in 'Reply-To' artifact.html
```

Relevant output:

```text
Reply-To: "Vendor Billing Support"
<billing@vendor-bi1ling.example.net>
```

### Step 3: Compare the sender and Reply-To domains

Original sender:

```text
billing@vendor-billing.example.net
```

Reply-To:

```text
billing@vendor-bi1ling.example.net
```

The suspicious domain contains a number `1` in place of the letter `l`.

This is a lookalike domain technique, commonly used in phishing attacks to deceive recipients.

When a victim replies to the email, the response may go to the lookalike domain instead of the legitimate vendor address.

## Final Answer

```text
NDC2026{vendor-bi1ling.example.net}
```

## Key Takeaways

- Never trust the display name alone.
- Compare the From and Reply-To addresses.
- Watch for character substitutions in domain names.
- A valid SPF, DKIM, and DMARC result does not guarantee that an email is safe.

**Tools Used:** Kali Linux, curl, grep, email header analysis.
