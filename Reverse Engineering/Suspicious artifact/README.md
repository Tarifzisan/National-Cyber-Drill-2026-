# Suspicious Artifact

**Category:** Reverse Engineering / Forensics  
**Challenge:** Suspicious Artifact  
**Archive:** `Scattered_Image.zip`  
**Binary:** `Scattered Image.exe`  
**Architecture:** PE32+ x86-64 (MinGW-w64 GCC 8.1.0)  
**Analysis:** Static Analysis  
**Flag:** `NCD2026{asdsadqefwgspdsdigoiuguweguiwefvbewuvfewivfewiv}`

## 1. Overview

The challenge provides a ZIP archive containing a Windows executable named `Scattered Image.exe`.

The objective is to investigate the executable, reconstruct a hidden file from data embedded inside it, and recover the flag.

The executable contains four long Base64 strings. By reverse-engineering the encryption routines, I discovered that these strings represent four separately obfuscated segments of a Base64-encoded PNG.

The complete recovery process involves:

1. Extracting four embedded Base64 strings.
2. Decoding each segment.
3. Reversing the byte rotations.
4. Concatenating the recovered segments.
5. Applying another Base64 decode to reconstruct the PNG.

## 2. Initial Triage

First, I extracted the archive and inspected the executable.

```bash
unzip Scattered_Image.zip
file "Scattered Image.exe"
```

The file identification showed:

```text
PE32+ executable (console) x86-64, for MS Windows
```

The binary was built with MinGW-w64 GCC 8.1.0.

I also inspected its strings:

```bash
strings "Scattered Image.exe" | less
```

Some interesting strings appeared:

```text
Enter string for encryption:
Segment 1:
Segment 2:
Segment 3:
Segment 4:
```

The binary also contained:

- The standard Base64 alphabet.
- Four long Base64 strings, each 884 characters long.
- References to classes named `Base64`, `Segment1`, `Segment2`, `Segment3`, and `Segment4`.

These findings suggested that the executable processes data through four separate encoding routines.

## 3. Reverse Engineering the Executable

I used `objdump` to inspect the executable's disassembly and C++ symbols.

```bash
objdump -t "Scattered Image.exe"
objdump -d -M intel "Scattered Image.exe" > disassembly.txt
```

The symbol names revealed five relevant classes:

- `Base64`
- `Segment1`
- `Segment2`
- `Segment3`
- `Segment4`

The `main` function reads a string from the user, passes it to each `SegmentN::encryptString` function, and prints the resulting segments.

### 3.1 Understanding the Encryption Routine

Each `encryptString` function processes the input byte by byte.

Before Base64 encoding, it applies a bitwise rotation to every byte.

The rotation operations were identified from the shift instructions in the disassembly.

| Segment | Encryption operation | Inverse operation |
|---|---|---|
| 1 | Rotate left by 1 | Rotate right by 1 |
| 2 | Rotate left by 6 | Rotate right by 6 |
| 3 | Rotate left by 3 | Rotate right by 3 |
| 4 | Rotate left by 4 | Rotate right by 4 |

The equivalent encryption expressions are:

**Segment 1:**

```cpp
(x << 1) | (x >> 7)
```

**Segment 2:**

```cpp
(x >> 2) | (x << 6)
```

**Segment 3:**

```cpp
(x << 3) | (x >> 5)
```

**Segment 4:**

```cpp
(x << 4) | (x >> 4)
```

All operations are performed on 8-bit values.

### 3.2 Locating the Embedded Segments

The constructors of the four segment classes load their respective 884-character Base64 strings.

The strings are located in the `.rdata` section at these virtual addresses:

| Segment | Virtual Address |
|---|---:|
| Segment 1 | `0x405060` |
| Segment 2 | `0x4053d8` |
| Segment 3 | `0x405750` |
| Segment 4 | `0x405ac8` |

Their memory order matches the intended segment order:

```text
Segment 1 → Segment 2 → Segment 3 → Segment 4
```

These embedded strings are the four pieces needed to reconstruct the hidden file.

## 4. Reconstructing the Hidden File

The recovery process requires reversing the transformations applied by the executable.

### Step 1: Extract the Base64 Strings

I used Python's regular expression module to locate the four long Base64 strings.

```python
import re

data = open("Scattered Image.exe", "rb").read()

blobs = re.findall(
    rb'[A-Za-z0-9+/]{200,}={0,2}',
    data
)

print("Extracted blobs:", len(blobs))
```

The expected result is four strings, each 884 characters long.

### Step 2: Decode Each Segment

Each embedded string is Base64-decoded.

The resulting data contains 661 bytes per segment.

```python
import base64

raw = base64.b64decode(blob)
```

However, these bytes are still rotated and cannot yet be concatenated into the original file.

### Step 3: Reverse the Byte Rotations

Since the executable rotates each byte to the left, recovery requires rotating each byte to the right by the corresponding amount.

The inverse rotations are:

| Segment | Inverse rotation |
|---|---|
| 1 | Right 1 |
| 2 | Right 6 |
| 3 | Right 3 |
| 4 | Right 4 |

A byte rotation helper:

```python
def ror8(x, n):
    return ((x >> n) | (x << (8 - n))) & 0xff
```

After reversing the rotations, each segment contains part of the original encoded data.

### Step 4: Concatenate the Segments

The recovered segments must be concatenated in their original order:

```python
combined = segment1 + segment2 + segment3 + segment4
```

The resulting data is 2644 characters long and starts with:

```text
iVBORw0KGgo
```

This is a recognizable Base64 prefix for a PNG file.

This discovery indicates that the reconstructed data is itself Base64-encoded.

### Step 5: Apply the Second Base64 Decode

Decoding the concatenated data one more time produces the actual PNG file.

The recovered file has the following properties:

| Property | Value |
|---|---|
| Format | PNG |
| Size | 1983 bytes |
| Dimensions | 418 × 28 |
| Color mode | RGBA |
| Alpha channel | Fully opaque |

## 5. Complete Python Solver

Instead of running the executable, I wrote a Python script to automate the entire recovery process.

```python
import re
import base64

# Read executable
data = open("Scattered Image.exe", "rb").read()

# Extract embedded Base64 strings
blobs = re.findall(
    rb'[A-Za-z0-9+/]{200,}={0,2}',
    data
)

if len(blobs) != 4:
    raise ValueError(
        f"Expected 4 Base64 segments, found {len(blobs)}"
    )

# Rotate a byte left
def rol8(x, n):
    return ((x << n) | (x >> (8 - n))) & 0xff

# Reverse the rotations:
# Right n = Left (8 - n)
rotation_amounts = [1, 6, 3, 4]

parts = []

for index, (blob, n) in enumerate(
    zip(blobs, rotation_amounts), 1
):
    # Decode the embedded Base64 string
    raw = base64.b64decode(blob)

    # Reverse the byte rotation
    decoded = bytes(
        rol8(x, 8 - n) for x in raw
    )

    parts.append(decoded)

    print(
        f"[+] Segment {index} recovered: "
        f"{len(decoded)} bytes"
    )

# Reassemble the original Base64 text
combined = b"".join(parts)

print("[+] Combined length:", len(combined))
print("[+] Combined prefix:", combined[:16])

# Decode the second Base64 layer
png = base64.b64decode(combined)

# Save recovered image
with open("flag.png", "wb") as f:
    f.write(png)

print("[+] PNG successfully recovered!")
print("[+] Output: flag.png")
print("[+] File size:", len(png), "bytes")
```

Run the script:

```bash
python3 solve.py
```

The recovered image will be saved as:

```text
flag.png
```

## 6. Inspecting the Recovered Image

I inspected the recovered PNG and checked for additional hidden data.

The image is a narrow strip measuring 418 × 28 pixels.

It contains bold, monospaced text.

After enlarging the image, the following string becomes readable:

```text
asdsadqefwgspdsdigoiuguweguiwefvbewuvfewivfewiv
```

Although the string looks like random keyboard input, it is the intended flag content.

I also checked the PNG structure:

- The alpha channel is fully opaque (255).
- There are no additional bytes after the `IEND` chunk.
- No further hidden payload was identified.

## 7. Flag

The recovered string is:

```text
asdsadqefwgspdsdigoiuguweguiwefvbewuvfewivfewiv
```

Combining it with the challenge flag format gives:

```text
NCD2026{asdsadqefwgspdsdigoiuguweguiwefvbewuvfewivfewiv}
```

**Final Flag:**

```text
NCD2026{asdsadqefwgspdsdigoiuguweguiwefvbewuvfewivfewiv}
```

## 8. Key Takeaways

- Static analysis can reveal the complete logic of an executable without running it.
- C++ symbol names can make reverse engineering significantly easier.
- Bit rotations are reversible when the rotation amounts are known.
- Base64-encoded data may contain another layer of Base64 encoding.
- Recognizing file signatures and familiar Base64 prefixes is useful when investigating suspicious artifacts.
- Extracting embedded data directly from a binary can be more efficient than interacting with the original program.

## 9. Conclusion

The executable contained four embedded Base64 strings, each protected by a different byte-rotation operation.

By examining the C++ symbols and disassembly, I recovered the four rotation amounts and reconstructed the original data.

After reversing the rotations, concatenating the segments, and applying a second Base64 decode, I successfully recovered the PNG image containing the flag.

**Challenge solved!**
