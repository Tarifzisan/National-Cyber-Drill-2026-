# Log Analysis — Reverse Engineering / Log Forensics Write-up

## Challenge Information

| Field | Details |
|---|---|
| Challenge | Log Analysis |
| Event | NCD2026 |
| Category | Reverse Engineering / Log Forensics |
| Binary | `Log Analysis.exe` |
| Log File | `access.log` |
| Architecture | PE32+ x86-64 |
| Compiler | MinGW-w64 GCC 8.1.0 |
| Symbols | Not Stripped |
| Debug Information | DWARF |
| Flag Format | `NCD2026{SHA1(salt+request)}` |

## 1. Challenge Overview

The challenge provides two files:

- `Log Analysis.exe` — A legacy Windows log analyser.
- `access.log` — A collection of 1,000 Apache-style access log entries.

The objective is to investigate the executable, understand its internal hash verification mechanism, recover the secret salt, and identify the malicious request hidden among otherwise normal-looking traffic.

Interestingly, the analyser does not explicitly report suspicious requests. Therefore, understanding its internal implementation is essential to solving the challenge.

## 2. Initial Reconnaissance

I started by inspecting the executable:

```bash
file "Log Analysis.exe"
```

The output identified it as a 64-bit Windows PE console executable compiled with MinGW-w64 GCC 8.1.0.

Next, I examined its strings:

```bash
strings "Log Analysis.exe"
```

Several interesting function names and source file references appeared:

```text
hashify
pbkdf2_hmac_sha256
generate_salt
constant_time_equal
collect_unique_ip_methods
extract_ip_method
hashify.c
sha256.c
```

These strings provided useful clues about the program's internal implementation.

The presence of `pbkdf2_hmac_sha256` and `constant_time_equal` suggested that the executable uses PBKDF2-derived hashes to verify extracted log entries.

I then inspected the disassembly:

```bash
objdump -d -M intel "Log Analysis.exe"
```

Because the executable contains symbols and DWARF debugging information, identifying the relevant functions was relatively straightforward.

## 3. Understanding the Program Flow

The main execution flow can be summarized as follows:

```text
                 access.log
                     |
                     v
          collect_unique_ip_methods()
                     |
                     v
             extract_ip_method()
                     |
                     v
           Unique IP-METHOD pairs
                     |
                     v
                  hashify()
                     |
                     v
             PBKDF2-HMAC-SHA256
                     |
                     v
           Compare against hash table
                     |
                     v
             constant_time_equal()
                     |
                     v
                    End
```

### 3.1. Understanding extract_ip_method()

The `extract_ip_method()` function extracts two pieces of information from each log entry:

1. The source IP address.
2. The HTTP request method.

It combines them using a hyphen.

For example, a log entry containing:

```text
162.44.11.225 - - [timestamp] "GET /index.html HTTP/1.1" 200
```

Produces:

```text
162.44.11.225-GET
```

The program then collects unique IP-method combinations rather than processing every individual log line independently.

### 3.2. Understanding hashify()

The `hashify()` function is the most important part of the executable.

It performs the following operations:

1. Takes an extracted IP-method string as input.
2. Derives a 32-byte key using PBKDF2-HMAC-SHA256.
3. Uses a hardcoded 16-byte salt.
4. Performs 100,000 PBKDF2 iterations.
5. Compares the derived key against a table of stored hashes.

The parameters recovered from the binary are:

| Parameter | Value |
|---|---|
| Password | Extracted IP-method string |
| Salt Length | 16 bytes |
| Iterations | 100,000 |
| Hash Algorithm | SHA-256 |
| Derived Key Length | 32 bytes |
| Stored Hash Entries | 19 |

The hash table contains 19 entries, each 32 bytes long, occupying a total of:

```text
19 × 32 = 608 bytes = 0x260 bytes
```

## 4. Recovering the Secret Salt

One of the most interesting findings was the salt pointer used by `hashify()`.

The disassembly showed that the salt is referenced from:

```text
.rdata + 0x5
```

Inspecting the relevant bytes revealed:

```text
%02x\0
1234567890asdfgh
```

The first bytes represent a hexadecimal formatting string, while the following 16 bytes contain the actual salt.

Therefore, the recovered secret salt is:

```text
1234567890asdfgh
```

### An Interesting Observation

The executable also contains a function named:

```text
generate_salt()
```

However, the actual hashing routine uses the hardcoded salt instead of generating a new one.

This suggests that the binary contains leftover or unused functionality from an earlier implementation.

## 5. Investigating the Hash Verification Mechanism

The next step was to understand how the analyser identifies suspicious entries.

The `hashify()` function performs PBKDF2-HMAC-SHA256 using the extracted IP-method string as the password and the recovered salt.

Conceptually:

```python
derived_key = hashlib.pbkdf2_hmac(
    "sha256",
    entry.encode(),
    salt,
    100000,
    32
)
```

The resulting 32-byte value is compared against the 19 hardcoded hashes stored in the executable.

I also discovered an unusual behavior in `main()`.

Although `hashify()` performs the comparisons, `main()` ignores its return value and only prints:

```text
End
```

As a result, the program does not visibly report whether an entry matches the embedded hash table.

This makes static analysis and offline hash verification necessary.

## 6. Extracting the Embedded Hash Table

The binary contains a table of 19 expected hashes.

According to the disassembly, the table begins at:

```text
VA: 0x405020
```

The relevant data occupies:

```text
0x260 bytes
```

I used the file offset corresponding to the table location to extract the entries.

The extraction logic is:

```python
import hashlib

exe = open("Log Analysis.exe", "rb").read()

# Extract the 19 stored SHA-256-derived hashes
off = 0x3a00 + 0x20

table = [
    exe[off + i * 32: off + i * 32 + 32]
    for i in range(19)
]

print("Extracted hashes:", len(table))
```

Each entry represents a 32-byte PBKDF2-derived value.

## 7. Identifying the Malicious Request

The log file contains 1,000 entries originating from 10 different IP addresses.

After extracting unique IP-method combinations, I found 20 unique entries:

- 10 unique IP addresses.
- 2 HTTP methods per IP: GET and POST.

The embedded hash table contains only 19 expected hashes.

This difference is important.

Since the table represents expected traffic, I reproduced the PBKDF2 operation for all 20 unique entries and checked whether each derived hash existed in the embedded table.

### 7.1. Recomputing the Hashes

I used Python's built-in `hashlib` library:

```python
import hashlib

exe = open("Log Analysis.exe", "rb").read()

# Extract the embedded hash table
off = 0x3a00 + 0x20

table = {
    exe[off + i * 32: off + i * 32 + 32]
    for i in range(19)
}

# Recovered salt
salt = b"1234567890asdfgh"

# unique_ip_method_pairs should contain the
# 20 extracted IP-method combinations.

for key in unique_ip_method_pairs:
    derived = hashlib.pbkdf2_hmac(
        "sha256",
        key.encode(),
        salt,
        100000,
        32
    )

    if derived in table:
        print("MATCH:", key)
    else:
        print("NO MATCH:", key)
```

### 7.2. Finding the Anomaly

The verification results showed:

- 19 entries matched the embedded hash table.
- Exactly 1 entry did not match.

The unmatched entry was:

```text
122.252.225.208-POST
```

This was the suspicious IP-method combination.

Another interesting observation was that this IP appeared 101 times in the log, while every other IP appeared exactly 100 times.

The rest of the log was relatively uniform, with consistent protocols, referrers, and user agents.

Therefore, the embedded hash table provided the decisive evidence for identifying the anomalous request.

## 8. Generating the Final Flag

The challenge specifies the following flag-generation format:

```text
NCD2026{SHA1(secret_salt + malicious_request)}
```

The recovered values are:

**Secret Salt:**

```text
1234567890asdfgh
```

**Malicious Request:**

```text
122.252.225.208-POST
```

The exact input to SHA1 is:

```text
1234567890asdfgh122.252.225.208-POST
```

I calculated the hash using Python:

```python
import hashlib

salt = b"1234567890asdfgh"
malicious_request = b"122.252.225.208-POST"

flag_hash = hashlib.sha1(
    salt + malicious_request
).hexdigest()

print(f"NCD2026{{{flag_hash}}}")
```

### Final Flag

```text
NCD2026{5eda63865e37fc06e5a10d527bac35787a976d2d}
```

## 9. Important Observations and Caveats

There are a few interesting implementation details worth noting.

### 9.1. Hardcoded Salt

The executable contains a `generate_salt()` function, but the hashing routine uses a fixed salt.

This makes it possible to reproduce the hash calculations offline.

### 9.2. Silent Hash Verification

The `main()` function ignores the return value of `hashify()`.

Consequently, the analyser performs its internal comparisons without displaying the results.

### 9.3. The Extra Log Entry

The suspicious IP has 101 entries, while the other IPs have 100 each.

This is a useful supporting clue, but the unmatched PBKDF2 result is the stronger indicator.

### 9.4. Flag Input Representation

The malicious request is represented exactly as the analyser constructs it:

```text
IP-METHOD
```

It is not the complete Apache access log line.

Using a different representation, such as the full request line or an underscore separator, would produce a different SHA1 hash.

## 10. Key Takeaways

This challenge demonstrated several useful reverse engineering and digital forensics concepts:

- **Static Analysis:** Using `strings` and `objdump` to investigate a Windows executable.
- **Function Analysis:** Understanding the relationship between `main()`, `hashify()`, and the extraction functions.
- **Cryptographic Analysis:** Reproducing PBKDF2-HMAC-SHA256 with the correct parameters.
- **Salt Recovery:** Identifying a hardcoded salt inside the executable's read-only data.
- **Binary Data Extraction:** Recovering an embedded table of 32-byte hashes.
- **Log Forensics:** Extracting unique IP-method combinations and identifying anomalous traffic.
- **Offline Verification:** Reimplementing the executable's hash verification logic in Python.

## Conclusion

By reverse engineering the legacy analyser, recovering its hardcoded salt, and extracting the embedded hash table, I was able to reproduce its verification mechanism independently.

Testing all 20 unique IP-method combinations revealed exactly one unmatched entry:

```text
122.252.225.208-POST
```

Using the recovered salt and this malicious request, I generated the final SHA1-based flag.

**Final Flag:**

`NCD2026{5eda63865e37fc06e5a10d527bac35787a976d2d}`
