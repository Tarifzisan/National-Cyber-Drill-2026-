# Q9 — Concert Location

![Status](https://img.shields.io/badge/status-solved-brightgreen?style=flat-square)
![Category](https://img.shields.io/badge/category-digital--forensics-blue?style=flat-square)

> **Challenge:** Identify the location where Micki Free's concert took place.
>
> **Question:** Where did Micki Free perform the concert?
>
> **Flag Format:** `NCD2026{Place, City}`

---

## 🎯 Answer

```text
NCD2026{Hyde Park, London}
```

---

## 🔬 Methodology

To identify the concert location, I combined digital forensic artifact recovery with Open-Source Intelligence (OSINT) techniques.

### Step 1: Recover the Media File

During the examination of the forensic image, I identified a video file in the browser cache.

The relevant file was associated with inode `2881` and was extracted as:

```text
micki.mp4
```

### Step 2: Extract Video Frames

I used `ffmpeg` to extract frames from the recovered video at one frame per second.

```bash
mkdir -p frames

ffmpeg -i micki.mp4 -vf fps=1 frames/f_%03d.png
```

This generated individual frames that could be examined for visual clues.

### Step 3: Perform Optical Character Recognition (OCR)

I used Tesseract OCR to extract text from a representative video frame.

```bash
tesseract frames/f_005.png stdout
```

Output:

```text
HARD ROCK CALLING
LONDON - HYDE PARK
```

The on-screen text directly revealed the event name and concert location.

### Step 4: Correlate with OSINT Sources

To strengthen the finding, I cross-referenced the recovered video information with publicly available sources.

| Source | Supporting Information |
|---|---|
| Getty Images | Documents Bill Wyman and Micki Free performing during day 2 of Hard Rock Calling at Hyde Park on June 26, 2010. |
| setlist.fm | Contains Micki Free's performance listing for Hard Rock Calling 2010. |
| Mysterium Music | Provides background information about Micki Free's appearances at Hard Rock Calling. |

These sources support the identification of the event and venue.

---

## 🧾 Evidence Summary

| Field | Result |
|---|---|
| Artist | Micki Free |
| Event | Hard Rock Calling |
| Venue | Hyde Park |
| City | London |
| Video Artifact | `micki.mp4` |
| Original Inode | `2881` |
| Frame Extraction | `ffmpeg` |
| Text Extraction | `Tesseract OCR` |

---

## 📌 Conclusion

By recovering the video from the browser cache, extracting its frames, and analyzing the on-screen text, I identified the concert as a Hard Rock Calling performance at Hyde Park in London.

External OSINT sources provided additional corroboration.

**Final Flag:**

```text
NCD2026{Hyde Park, London}
```

---

## 🛠️ Tools Used

- The Sleuth Kit (TSK)
- FFmpeg
- Tesseract OCR
- Open-Source Intelligence (OSINT)
