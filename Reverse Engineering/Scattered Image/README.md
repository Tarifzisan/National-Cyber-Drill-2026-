# Scattered Image — Reverse Engineering 

## Challenge Information

| Field | Details |
|---|---|
| Challenge | Scattered Image |
| Event | NCD2026 |
| Category | Reverse Engineering / Forensics |
| Binary | `Scattered Image.exe` |
| Archive | `Scattered_Image.zip` |
| Architecture | PE32+ x86-64 |
| Compiler | MinGW-w64 GCC 8.1.0 |
| Analysis Method | Static Analysis |
| Flag Format | `NCD2026{...}` |

## 1. Challenge Overview

The challenge provides a ZIP archive containing a single executable:

```text
Scattered_Image.zip
└── Scattered Image.exe
```

The objective is to investigate the executable, understand its custom encryption mechanism, reconstruct the hidden image, and recover the flag.

The challenge name, *Scattered Image*, suggests that an image might have been divided into multiple pieces and hidden inside the executable.

All analysis was performed statically. The executable was never executed.

## 2. Initial Reconnaissance

First, I extracted the archive and inspected the executable.

```bash
unzip Scattered_Image.zip
```

Then I checked its file information:

```bash
file "Scattered Image.exe"
```

The output identified it as a 64-bit Windows PE console executable compiled with MinGW-w64 GCC 8.1.0.

Next, I inspected its strings:

```bash
strings "Scattered Image.exe"
```

Several interesting strings appeared:

```text
Enter string for encryption:
Segment 1:
Segment 2:
Segment 3:
Segment 4:
```

I also noticed:

- The standard Base64 alphabet.
- Four unusually long Base64 strings.
- Each Base64 string was approximately 884 characters long.

These observations suggested that the executable contained four encoded data segments.

The next step was to understand how the program processes these segments.

## 3. Reverse Engineering the Executable

I used `objdump` to inspect the executable's disassembly:

```bash
objdump -d -M intel "Scattered Image.exe"
```

By examining the C++ symbols and function implementations, I identified five relevant classes:

```text
Base64
Segment1
Segment2
Segment3
Segment4
```

The `main()` function reads a string from the user and passes it to the encryption function of each segment.

Each segment applies a different bit rotation to every input byte before encoding the transformed data using Base64.

### 3.1. Understanding the Encryption Functions

The four `encryptString()` implementations use different rotation amounts.

The operations recovered from the disassembly are:

| Segment | Encryption Operation | Effective Rotation | Inverse |
|---|---|---|---|
| 1 | `(x << 1) \| (x >> 7)` | Left 1 | Right 1 |
| 2 | `(x >> 2) \| (x << 6)` | Left 6 | Right 6 |
| 3 | `(x << 3) \| (x >> 5)` | Left 3 | Right 3 |
| 4 | `(x << 4) \| (x >> 4)` | Left 4 | Right 4 |

All operations are performed on 8-bit values.

For example, the first segment uses:

```c
result = (x << 1) | (x >> 7);
```

This is equivalent to an 8-bit circular left rotation by one bit.

To reverse it, we simply rotate the byte right by one bit.

### 3.2. Finding the Embedded Segments

The four segment constructors load hardcoded Base64 strings from the executable's `.rdata` section.

Their addresses are:

| Segment | Address |
|---|---|
| Segment 1 | `0x405060` |
| Segment 2 | `0x4053d8` |
| Segment 3 | `0x405750` |
| Segment 4 | `0x405ac8` |

The addresses appear in ascending order, matching the segment order from 1 to 4.

These embedded strings are the scattered pieces needed to reconstruct the original file.

## 4. Reconstructing the Hidden Image

The reconstruction process involves five steps:

1. Extract the four Base64 strings from the executable.
2. Decode each Base64 string into raw bytes.
3. Apply the inverse bit rotation corresponding to each segment.
4. Concatenate the recovered segments in the correct order.
5. Decode the resulting Base64 data again to recover the PNG image.

### 4.1. Extracting the Embedded Base64 Strings

I used Python's regular expression module to locate the long Base64 strings directly inside the executable.

```python
import re

data = open("Scattered Image.exe", "rb").read()

blobs = re.findall(
    rb'[A-Za-z0-9+/]{200,}={0,2}',
    data
)

print("Extracted blobs:", len(blobs))

for i, blob in enumerate(blobs, 1):
    print(f"Segment {i}: {len(blob)} characters")
```

The executable contains four relevant Base64 strings, each approximately 884 characters long.

### 4.2. Decoding and Reversing the Rotations

After extracting the strings, I decoded each segment using Base64.

The resulting bytes were still rotated, so I applied the inverse rotation.

The inverse rotations are:

```text
Segment 1 → Rotate Right 1
Segment 2 → Rotate Right 6
Segment 3 → Rotate Right 3
Segment 4 → Rotate Right 4
```

An 8-bit rotate-right operation can be implemented as:

```python
def ror8(b, n):
    return ((b >> n) | (b << (8 - n))) & 0xFF
```

### 4.3. Complete Reconstruction Script

The following script automates the entire process:

```python
import re
import base64

# Read the executable
data = open("Scattered Image.exe", "rb").read()

# Extract embedded Base64 strings
blobs = re.findall(
    rb'[A-Za-z0-9+/]{200,}={0,2}',
    data
)

# Rotation helper
def ror8(b, n):
    return ((b >> n) | (b << (8 - n))) & 0xFF


# Rotation amounts for each segment
rotations = [1, 6, 3, 4]

parts = []

# Decode and reverse each segment
for i, (blob, rotation) in enumerate(
    zip(blobs, rotations), 1
):
    raw = base64.b64decode(
        blob + b'=' * (-len(blob) % 4)
    )

    decoded = bytes(
        ror8(byte, rotation)
        for byte in raw
    )

    parts.append(decoded)

    print(
        f"Segment {i}: "
        f"{len(decoded)} bytes recovered"
    )


# Combine the four segments
combined = b''.join(parts)

print("Combined length:", len(combined))
print("Combined preview:", combined[:30])


# Decode the second Base64 layer
png = base64.b64decode(
    combined + b'=' * (-len(combined) % 4)
)

# Save the recovered image
with open("flag.png", "wb") as f:
    f.write(png)

print("Image successfully reconstructed!")
print("PNG size:", len(png), "bytes")
```

### 4.4. Identifying the Second Base64 Layer

After reversing the rotations and concatenating all four segments, the resulting data contained 2,644 characters.

The beginning looked like this:

```text
iVBORw0KGgo
```

This was an important clue.

`iVBORw0KGgo` is a recognizable Base64 representation of the PNG file signature:

```text
89 50 4E 47 0D 0A 1A 0A
```

This indicated that the reconstructed data was itself Base64-encoded PNG content.

Therefore, I performed one additional Base64 decoding operation.

The result was a valid PNG file:

```text
File: flag.png
Size: 1983 bytes
Dimensions: 418 x 28
Color Mode: RGBA
```

## 5. Extracting the Flag from the Image

After reconstructing the PNG, I inspected the image.

The image was a narrow strip containing bold, monospaced text.

I also checked for additional hidden information:

- The alpha channel was fully opaque (`255`).
- No additional bytes were found after the PNG `IEND` chunk.
- No further hidden payload was identified.

The recovered image displayed the following text:

```text
asdsadqefwgspdsdigoiuguweguiwefvbewuvfewivfewiv
```

Although the text looks like random keyboard input, it is the intended flag content.

## 6. Final Flag

Combining the recovered text with the required flag format gives:

```text
NCD2026{asdsadqefwgspdsdigoiuguweguiwefvbewuvfewivfewiv}
```

## 7. Key Takeaways

This challenge involved several useful reverse engineering and digital forensics concepts:

- **Static Analysis:** Using `strings` and `objdump` to investigate a Windows executable without executing it.
- **Binary Analysis:** Identifying embedded Base64 strings inside the `.rdata` section.
- **Bitwise Operations:** Understanding and reversing 8-bit circular bit rotations.
- **Data Reconstruction:** Extracting and combining multiple encoded segments in the correct order.
- **Base64 Decoding:** Recognizing and reversing multiple layers of Base64 encoding.
- **File Signature Analysis:** Using the PNG signature to identify the reconstructed file format.

### Interesting Observations

The most important clue was the `iVBORw0KGgo` prefix appearing after the first decoding and rotation reversal.

Without recognizing this familiar PNG signature, it would have been easy to mistake the recovered data for meaningless text.

The encryption itself was relatively simple. The real challenge was understanding the segment order, reversing the rotations correctly, and recognizing that another Base64 layer remained.

## Conclusion

By analyzing the executable's C++ functions, extracting the four embedded Base64 strings, and reversing the individual byte rotations, I successfully reconstructed the hidden PNG image.

The image revealed the final flag.

**Final Flag:**

`NCD2026{asdsadqefwgspdsdigoiuguweguiwefvbewuvfewivfewiv}`
