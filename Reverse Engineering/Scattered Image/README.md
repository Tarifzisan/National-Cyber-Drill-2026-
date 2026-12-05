# Scattered Image — NCD2026 Write-up

**Category:** Reverse Engineering  
**Challenge:** Scattered Image  
**Files:** `Scattered Image.exe`, `scrambled.jpg`  
**Architecture:** PE32+ x86-64 (MinGW GCC 8.1.0)  
**Flag:** `NCD2026{b1ccf9cae788d8277693431f1a34f33fb1bd2c70}`

## 1. Overview

The challenge provides a scrambled 721×277 JPEG image and an executable that is supposed to restore it. However, the executable does not work correctly in the default environment.

The objective is to reverse-engineer the executable, understand its pixel-scrambling algorithm, recover the original image, and extract the flag.

## 2. Initial Triage

First, I inspected the executable:

```bash
file "Scattered Image.exe"
```

Output:

```text
PE32+ executable (console) x86-64, for MS Windows
```

Further inspection revealed:

- The binary was built with MinGW GCC 8.1.0.
- It imports `libstdc++` and `libgcc_s_seh`.
- It embeds `stb_image` for image loading and `stb_image_write` for JPEG writing.
- Symbols and DWARF debug information are available.
- The embedded source path is `D:\Cyber Drill\2026\Question_5\Scattered Image\main.cpp`.

Since the binary was not stripped, its symbols provided useful entry points for static analysis.

I used:

```bash
objdump -t "Scattered Image.exe"
objdump -d -M intel "Scattered Image.exe" > disassembly.txt
```

Important functions identified:

| Function | Address |
|---|---:|
| SplitMix lambda (`buildPermutation::operator()`) | `0x420a3a` |
| `buildPermutation(size_t n, uint64_t seed)` | `0x420ac3` |
| Scramble routine | `0x420bd6` |
| Unscramble routine | `0x420e5d` |
| `main` | `0x421045` |

## 3. Reversing the Permutation Generator

### 3.1 SplitMix64 RNG

At address `0x420a3a`, the executable implements the SplitMix64 pseudorandom number generator.

Its operations are:

```cpp
z = state += 0x9e3779b97f4a7c15;
z = (z ^ (z >> 30)) * 0xbf58476d1ce4e5b9;
z = (z ^ (z >> 27)) * 0x94d049bb133111eb;
return z ^ (z >> 31);
```

This generator produces deterministic pseudorandom values from a given seed.

### 3.2 Fisher–Yates Shuffle

The `buildPermutation` function initializes an array containing consecutive integers and shuffles it using the SplitMix64 generator.

The equivalent pseudocode is:

```cpp
perm[i] = i;  // i = 0 ... n-1

for (i = n; i > 1; i--) {
    j = rng() % i;
    swap(perm[i - 1], perm[j]);
}
```

This is the Fisher–Yates shuffle.

Because the generator is deterministic, using the same seed and array size always produces the same permutation.

## 4. Understanding the Scrambling Algorithm

Both the scramble and unscramble functions load the image using `stbi_load`.

They retrieve:

- `w`: Image width
- `h`: Image height
- `c`: Number of image channels

The number of elements being shuffled is:

```cpp
n = w * h;
```

Therefore, the algorithm shuffles complete pixels rather than individual bytes or image tiles.

### 4.1 Scramble Operation

The scrambling function performs:

```cpp
out[i * c + k] = in[perm[i] * c + k];
```

Each output pixel receives the pixel located at `perm[i]` in the input image.

### 4.2 Unscramble Operation

The inverse operation is:

```cpp
out[perm[i] * c + k] = in[i * c + k];
```

This places each pixel back into its original position.

The two operations are inverses of each other. Therefore, once the permutation and seed are known, the original image can be recovered.

## 5. Finding the Seed

The `main` function reveals how the executable invokes the unscrambling routine.

It:

1. Prompts the user to enter the input image path.
2. Reads the path and removes trailing newline characters.
3. Constructs the input path from the supplied value.
4. Uses a hardcoded output path:

```text
D:/Cyber Drill/2026/Question_5/solved.jpg
```

The relevant assembly instructions before the function call are:

```asm
mov r9d, 0x5f          ; JPEG quality = 95
mov r8d, 0x1337cafe    ; Seed
call 420e5d
```

This reveals the seed:

```text
0x1337cafe
```

### Why Does the Executable Fail?

The executable attempts to write the recovered image to a hardcoded Windows directory.

If that directory does not exist, the image-writing operation fails and displays:

```text
Failed to write scrambled JPEG
```

Thus, the problem is not necessarily with the unscrambling algorithm. It is caused by the hardcoded output path.

Creating the expected directory or patching the output path would allow the executable to write the recovered image.

## 6. Solution — Python Implementation

Instead of fixing the executable's output path, I reimplemented the algorithm in Python.

The script:

1. Loads the scrambled image.
2. Recreates the SplitMix64 generator.
3. Generates the Fisher–Yates permutation using the recovered seed.
4. Applies the inverse permutation to the pixels.
5. Saves the recovered image.

### Python Solver

Install the required dependencies:

```bash
pip install pillow numpy
```

Create `solve.py`:

```python
from PIL import Image
import numpy as np

M = (1 << 64) - 1

def build(n, seed):
    st = [seed]

    def rng():
        st[0] = (
            st[0] + 0x9e3779b97f4a7c15
        ) & M

        z = st[0]
        z = (
            (z ^ (z >> 30)) *
            0xbf58476d1ce4e5b9
        ) & M

        z = (
            (z ^ (z >> 27)) *
            0x94d049bb133111eb
        ) & M

        return z ^ (z >> 31)

    p = list(range(n))
    i = n

    while i > 1:
        j = rng() % i
        p[i - 1], p[j] = p[j], p[i - 1]
        i -= 1

    return p


# Load the scrambled image
im = Image.open("scrambled.jpg").convert("RGB")

w, h = im.size

# Convert pixels into a one-dimensional array
a = np.array(im).reshape(-1, 3)

# Recreate the permutation
p = np.array(build(w * h, 0x1337cafe))

# Apply the inverse permutation
out = np.empty_like(a)
out[p] = a

# Restore the original dimensions and save
Image.fromarray(
    out.reshape(h, w, 3)
).save("solved.jpg", quality=95)

print("[+] Image successfully recovered!")
print(f"[+] Output: solved.jpg ({w}x{h})")
```

Run:

```bash
python3 solve.py
```

The recovered image will be saved as:

```text
solved.jpg
```

## 7. Recovered Image and Flag

The recovered image reveals the **BGD e-GOV CIRT** logo.

At the bottom of the image, a hexadecimal string is displayed:

```text
b1ccf9cae788d8277693431f1a34f33fb1bd2c70
```

Combining this value with the challenge's flag format gives:

```text
NCD2026{b1ccf9cae788d8277693431f1a34f33fb1bd2c70}
```

**Final Flag:**

```text
NCD2026{b1ccf9cae788d8277693431f1a34f33fb1bd2c70}
```

## 8. Key Takeaways

- A deterministic pseudorandom generator can reproduce the same permutation when initialized with the same seed.
- Fisher–Yates shuffling is reversible when the generated permutation is known.
- Pixel-level scrambling can be reversed without reconstructing the original image format from scratch.
- Unstripped symbols and DWARF debug information can significantly simplify reverse engineering.
- Hardcoded file paths can make an otherwise functional executable fail in a different environment.

## 9. Conclusion

This challenge demonstrates how a seemingly corrupted image can be restored by understanding the transformation applied to its pixels.

By analyzing the executable, identifying the SplitMix64 RNG, reversing the Fisher–Yates permutation, and recovering the hardcoded seed, I successfully reconstructed the original image and extracted the flag.

**Challenge solved!**
