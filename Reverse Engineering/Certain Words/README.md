# Certain Words — Reverse Engineering Write-up

## Challenge Information

| Field | Details |
|---|---|
| Challenge | Select certain words from a List |
| Category | Reverse Engineering |
| Difficulty | — |
| Binary | `Certain Words.exe` |
| Data File | `words.txt` |
| Architecture | PE32+ x86-64 |
| Compiler | MinGW-w64 GCC 8.1.0 |
| Symbols | Not Stripped |
| Flag Format | `NCD2026{SHA1(...)}` |

## 1. Challenge Overview

The challenge provides two files:

- `Certain Words.exe` — A 64-bit Windows executable.
- `words.txt` — A text file containing 1,999 lines, with one word per line.

The executable asks for a file path, reads specific words from the supplied file, rearranges them, and constructs a sentence.

However, the program never prints the final sentence. Our task is to reverse the executable's logic, recover the original sentence, and calculate its SHA1 hash using the correct line numbers.

## 2. Initial Reconnaissance

First, I checked the executable's file information:

```bash
file "Certain Words.exe"
```

The output identified it as a 64-bit Windows PE executable.

Next, I inspected its strings:

```bash
strings "Certain Words.exe"
```

Among the interesting strings, I found:

```text
Enter file location (e.g. D:/my folder/words.txt):
You entered: "%s"
```

Since the executable was not stripped, I could also identify its functions using `objdump`:

```bash
objdump -d -M intel "Certain Words.exe"
```

The important functions were:

```text
trim_newline             @ 0x401550
transformLineNumbers     @ 0x4015b8
join_specific_lines      @ 0x401611
rearrange_words          @ 0x4019fc
main                     @ 0x401e4f
```

These function names provided a useful starting point for understanding the program.

## 3. Reverse Engineering the Logic

### 3.1. Understanding main()

The `main()` function performs the following operations:

1. Reads the file path using `fgets()`.
2. Removes the trailing newline using `strcspn()`.
3. Calls `join_specific_lines(path, 15)`.
4. Creates a 15-element permutation array.
5. Calls `rearrange_words(joined, perm, 15)`.
6. Frees the resulting string without printing it.

The permutation array is:

```c
int perm[15] = {
    1, 9, 12, 4, 14,
    7, 10, 3, 11, 0,
    5, 13, 8, 2, 6
};
```

The missing output explains why the sentence must be reconstructed through static analysis.

### 3.2. Reversing transformLineNumbers()

The function `transformLineNumbers()` modifies an array of 15 unsigned 64-bit integers.

Its core operation is:

```c
arr[i] = arr[i] - i;
```

Therefore, each raw value must be reduced by its zero-based array index to obtain the actual line number.

The raw values recovered from `join_specific_lines()` were:

```text
0x5c5 0x1d6 0x69a 0x50a 0x35c
0x626 0x7c2 0x3f7 0x695 0x2d7
0x436 0x575 0x307 0x643 0x3b5
```

After applying the transformation:

```text
1477 469 1688 1287 856
1569 1980 1008 1677 718
1068 1386 763 1590 935
```

These are the 15 target line numbers in `words.txt`.

### 3.3. Understanding join_specific_lines()

This function reads the supplied text file line by line.

Important observations:

- The line counter is incremented before checking the target values, making it 1-indexed.
- `trim_newline()` removes both `\r` and `\n`.
- Only the lines matching the target numbers are selected.
- Selected words are appended to a buffer separated by spaces.
- Words are appended in ascending file-line order, not in the order of the target array.

The selected words are:

| Line Number | Word |
|---:|---|
| 469 | traveled |
| 718 | and |
| 763 | lot |
| 856 | cost |
| 935 | enjoyable |
| 1008 | as |
| 1068 | was |
| 1287 | it |
| 1386 | a |
| 1477 | She |
| 1569 | the |
| 1590 | more |
| 1677 | therapy |
| 1688 | because |
| 1980 | same |

At this stage, the selected words in file order are:

```text
traveled and lot cost enjoyable as was it a She the more therapy because same
```

This is not yet the final sentence.

### 3.4. Understanding rearrange_words()

The `rearrange_words()` function performs the final reconstruction.

Its logic is:

1. Splits the joined string into tokens using `strtok()`.
2. Allocates a 15-element pointer array using `calloc()`.
3. Places each token at the index specified by the permutation array.
4. Checks for duplicate positions.
5. Joins the reordered words using single spaces.

The essential operation is:

```c
result[perm[i]] = token[i];
```

This means the i-th token from the file-order selection is placed at position `perm[i]` in the final sentence.

## 4. Reproducing the Logic in Python

Instead of manually rearranging the words, I reproduced the executable's behavior in Python.

```python
raw = [
    0x5c5, 0x1d6, 0x69a, 0x50a, 0x35c,
    0x626, 0x7c2, 0x3f7, 0x695, 0x2d7,
    0x436, 0x575, 0x307, 0x643, 0x3b5
]

# Recover the actual line numbers
lines_target = [
    value - i
    for i, value in enumerate(raw)
]

# Recovered permutation
perm = [
    1, 9, 12, 4, 14,
    7, 10, 3, 11, 0,
    5, 13, 8, 2, 6
]

# Read the file while preserving CRLF handling
with open("words.txt", "r", newline="") as f:
    lines = [line.rstrip("\r\n") for line in f]

# Select matching lines in ascending file order
sel = [
    (n, lines[n - 1])
    for n in range(1, len(lines) + 1)
    if n in lines_target
]

# Reconstruct the sentence
out_w = [None] * 15
out_n = [None] * 15

for i, p in enumerate(perm):
    out_n[p], out_w[p] = sel[i]

sentence = " ".join(out_w)

print("Sentence:", sentence)
print("Line numbers:", ",".join(map(str, out_n)))
```

### Recovered Sentence

```text
She traveled because it cost the same as therapy and was a lot more enjoyable
```

### Line Numbers in Sentence Order

```text
1477,469,1688,1287,856,1569,1980,1008,1677,718,1068,1386,763,1590,935
```

The reconstructed sentence is grammatically coherent, and the permutation contains no duplicate positions, confirming that the decoding logic is correct.

## 5. Generating the Flag

The challenge requires the SHA1 hash of the following string:

```text
line_numbers+sentence
```

The exact input is:

```text
1477,469,1688,1287,856,1569,1980,1008,1677,718,1068,1386,763,1590,935+She traveled because it cost the same as therapy and was a lot more enjoyable
```

I used Python to calculate the hash:

```python
import hashlib

line_numbers = "1477,469,1688,1287,856,1569,1980,1008,1677,718,1068,1386,763,1590,935"

sentence = "She traveled because it cost the same as therapy and was a lot more enjoyable"

flag_input = line_numbers + "+" + sentence

sha1_hash = hashlib.sha1(
    flag_input.encode()
).hexdigest()

print(f"NCD2026{{{sha1_hash}}}")
```

### Final Flag

```text
NCD2026{902b03a0c737deee7ebbcb77cd2d3faadd6493c3}
```

## 6. Key Takeaways

This challenge involved several important reverse engineering concepts:

- **Static Analysis:** Using `objdump` to inspect an unstripped PE executable and identify its functions.
- **Data Transformation:** Reversing the `value - index` operation to recover the actual line numbers.
- **File Parsing:** Understanding 1-indexed line counting and CRLF newline handling.
- **Permutation Logic:** Recognizing that words were selected in file order and rearranged afterward.
- **Hash Generation:** Reproducing the exact input format required for SHA1.

### Challenges and Tricky Parts

The two main traps were:

1. The raw line numbers were transformed by subtracting the array index.
2. The words were collected in ascending file order before being rearranged using a separate permutation array.

Incorrectly assuming that the target array directly represented sentence order would result in an incorrect reconstruction.

## Conclusion

By analyzing the executable's functions and reproducing its internal logic in Python, I successfully recovered the hidden sentence and generated the correct SHA1-based flag.

**Final Flag:**

`NCD2026{902b03a0c737deee7ebbcb77cd2d3faadd6493c3}`
