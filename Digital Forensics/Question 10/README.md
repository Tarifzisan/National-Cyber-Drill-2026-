# Q10 — Concert Name

![Status](https://img.shields.io/badge/status-solved-brightgreen?style=flat-square)
![Category](https://img.shields.io/badge/category-digital--forensics-blue?style=flat-square)

> **Challenge:** Identify the name of the concert attended by Micki Free.
>
> **Question:** What was the name of the concert?
>
> **Flag Format:** `NCD2026{Concert name}`

---

## 🎯 Answer

```text
NCD2026{Hard Rock Calling}
```

---

## 🔬 Methodology

To identify the concert name, I revisited the recovered video artifact from Question 9 and examined its visual content.

### Step 1: Analyze the Recovered Video

The video was previously recovered from the browser cache of the forensic image.

```text
Filename: micki.mp4
Original Inode: 2881
```

### Step 2: Extract Video Frames

I used `ffmpeg` to extract frames from the video at one frame per second.

```bash
ffmpeg -i micki.mp4 -vf fps=1 frames/f_%03d.png
```

### Step 3: Extract On-Screen Text Using OCR

Using Tesseract OCR, I analyzed the extracted frames:

```bash
tesseract frames/f_005.png stdout
```

Output:

```text
HARD ROCK CALLING
LONDON - HYDE PARK
```

The video clearly displays the concert name:

**HARD ROCK CALLING**

Additional frames were also examined to confirm the visual identification.

### Step 4: Correlate with OSINT Sources

I cross-referenced the recovered video information with publicly available sources.

| Source | Supporting Evidence |
|---|---|
| Getty Images | Identifies Micki Free performing at the Hard Rock Calling festival in Hyde Park. |
| setlist.fm | Lists Micki Free's performance at Hard Rock Calling 2010. |
| Mysterium Music | Provides historical information about Micki Free's appearances at Hard Rock Calling. |

The sources corroborate the event name as **Hard Rock Calling**, specifically its 2010 edition.

---

## 🧾 Evidence Summary

| Field | Result |
|---|---|
| Artist | Micki Free |
| Concert Name | Hard Rock Calling |
| Edition | 2010 |
| Venue | Hyde Park |
| City | London |
| Recovered Video | `micki.mp4` |
| Original Inode | `2881` |
| Analysis Tools | FFmpeg, Tesseract OCR |

---

## 📌 Conclusion

By analyzing the recovered video, extracting individual frames, and applying OCR, I identified the concert name displayed in the video as **Hard Rock Calling**.

External OSINT sources further corroborated the identification.

**Final Flag:**

```text
NCD2026{Hard Rock Calling}
```

**Alternative format if required by the challenge grader:**

```text
NCD2026{Hard Rock Calling 2010}
```
