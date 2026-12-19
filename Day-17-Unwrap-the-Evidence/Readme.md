# Day 17 — Unwrap the Evidence: File Carving and Steganography Basics

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 17 |
| **Room** | `Unwrap the Evidence: File Carving and Steganography Basics` |
| **Type** | Digital Forensics Walkthrough |
| **Estimated Time** | 60 minutes |
| **Date Completed** | 2026-12-18 |
| **Tags** | `digital-forensics` `magic-bytes` `exif` `steganography` `binwalk` `aoc2026` |

> **Disclaimer:** This writeup covers concepts and investigation methodology only. The restored EXIF timestamp, operation name, hidden password, C2 IP address, and exact phrase required to restore power are intentionally redacted.

---

## Overview

In Day 17 of Advent of Cyber 2026, the GET Bandits left behind a damaged file named `grid_dump` after cutting Wareville's power.

The file had no extension and could not be opened normally. The investigation involved recovering the file, examining its metadata, and discovering hidden information embedded inside it.

This room introduced three important digital forensics techniques:

1. **File repair:** Recovering a damaged file signature using magic bytes.
2. **Metadata analysis:** Extracting timestamps and GPS coordinates using ExifTool.
3. **File carving and steganography:** Detecting and extracting a hidden archive using `strings`, `binwalk`, and `unzip`.

## Learning Objectives

- Understand how file signatures identify file types.
- Identify and repair corrupted magic bytes.
- Examine EXIF metadata and GPS information.
- Discover readable information hidden inside binary files.
- Detect and extract embedded archives.
- Understand how digital evidence can reveal useful investigation clues.

## Lab Environment

- TryHackMe lab machine
- Linux terminal
- Evidence file: `grid_dump`
- Tools: `file`, `xxd`, `hexedit`, `exiftool`, `strings`, `binwalk`, and `unzip`

---

## Task 1 — Understanding the Evidence

The investigation started with a suspicious file named:

```bash
grid_dump
```

The file had no extension and could not be opened normally.

Instead of assuming that the file was unusable, I investigated its contents using Linux forensic utilities.

## Task 2 — Bringing the Evidence Back to Life

### Understanding Magic Bytes

A file extension is only a label. Renaming a file does not change its actual format.

Operating systems and forensic tools can identify file types through **magic bytes**, also known as file signatures. These bytes are usually located at the beginning of a file.

Some common file signatures are:

| File Type | Magic Bytes (Hex) | Readable Marker |
|---|---|---|
| JPEG | `FF D8 FF` | JFIF / Exif |
| PNG | `89 50 4E 47` | PNG |
| PDF | `25 50 44 46` | %PDF |
| ZIP | `50 4B 03 04` | PK |

If these bytes are damaged or removed, a file may become unrecognisable even when its underlying data remains intact.

### Inspecting the Evidence

First, I navigated to the Desktop and listed the available files.

```bash
cd Desktop
ls
file grid_dump
```

**Observation:** The `file` command returned:

```text
grid_dump: data
```

This indicated that the utility could not identify the file's format.

### Examining Raw Bytes

I used `xxd` to inspect the hexadecimal and readable ASCII representation of the file.

```bash
xxd grid_dump | head -2
```

Then I opened the file in a hexadecimal editor:

```bash
hexedit grid_dump
```

The investigation showed that the entire original file signature had been wiped. However, a readable marker remained in the ASCII representation, which helped identify the actual file type as JPEG.

### Repairing the File Signature

Using `hexedit`:

1. Moved the cursor to the beginning of the file.
2. Entered the correct JPEG magic bytes.
3. Saved the changes using `Ctrl + X`.
4. Confirmed the save using `Y`.

![Terminal sequence showing file identification, xxd output, and hexedit](images/day17-file-xxd-hexedit.png)

![Hex editor showing the repaired file signature](images/day17-hexeditor-repaired.png)

### Verifying the Repair

```bash
file grid_dump
```

The output now identified the file as JPEG image data.

The repaired image could then be opened normally.

![Repaired power plant image in the image viewer](images/day17-image-viewer.png)

**Observation:** The image showed an illustrated power plant and substation, along with an overlaid caption that provided an additional investigation clue. The caption is intentionally redacted.

---

## Task 3 — What the File Remembers

### Understanding Metadata and EXIF

Metadata is information stored within a file that describes details about the file itself.

For photographs, EXIF (Exchangeable Image File Format) metadata can contain:

- Date and time when the photo was captured.
- Camera or device information.
- GPS coordinates.
- Other technical image details.

This information can reveal details that are not immediately visible in the image.

### Extracting EXIF Information

I used ExifTool to retrieve the original timestamp and GPS position.

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```

To convert GPS coordinates into decimal format:

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

![ExifTool output showing timestamp and GPS coordinates](day17-exiftool-output.png)

### Understanding GPS Coordinate Formats

GPS coordinates can appear in Degrees, Minutes, and Seconds (DMS) format.

Most online mapping services accept decimal coordinates more conveniently.

The `-c "%.6f"` option requests decimal coordinate formatting with six decimal places.

Important points:

- North (N) and East (E) coordinates remain positive.
- South (S) and West (W) coordinates require negative values.
- Coordinates should be entered in latitude, longitude order.

### Verifying the Location

I copied the converted coordinates and entered them into Google Maps.

![Google Maps showing the location identified through EXIF coordinates](day17-google-maps.png)

**Result:** The coordinates identified a recognisable central location, providing another clue about where the GET Bandits were operating.

---

## Task 4 — The Bandits' Hidden Stash

### Understanding Hidden Data

Files are ultimately collections of bytes. Additional information, including text and entire files, can sometimes be embedded within another file.

This is related to steganography: concealing information within an apparently ordinary file.

### Searching for Readable Text with `strings`

I used `strings` to extract readable character sequences from the recovered image.

```bash
strings grid_dump
```

![Strings output showing readable fragments and a hidden filename](day17-strings-output.png)

**Observation:** Most of the output consisted of unreadable binary data. However, two details stood out:

- A filename, `orders.txt`, appeared within the output.
- A short internal note contained a clue related to the archive's password.

The presence of another filename inside an image suggested that additional data might be embedded within it.

### Detecting Embedded Files with Binwalk

I used `binwalk` to identify embedded file signatures and their offsets.

```bash
binwalk grid_dump
```

The output revealed the following:

| Offset | Description |
|---|---|
| `30` / `0x1E` | TIFF image data belonging to the image's normal metadata |
| `600587` / `0x92A0B` | Encrypted ZIP archive containing `orders.txt` |
| `600837` / `0x92B05` | End of ZIP archive |

![Binwalk output and archive extraction process](day17-binwalk-unzip-cat.png)

**Important observation:** The hidden content was a ZIP archive embedded inside the JPEG image. The filename `orders.txt` referred to the file stored inside that archive.

Always examine Binwalk's description column rather than making assumptions based only on filenames.

### Extracting the Encrypted Archive

Because the archive was password-protected, I needed the password hint discovered earlier in the `strings` output.

The extraction command was:

```bash
unzip -P <password> grid_dump
```

After extraction, I read the contents:

```bash
cat orders.txt
```

The extracted file contained the GET Bandits' instructions, including their command-and-control (C2) server information and the action required to restore Wareville's power.

Sensitive values and exact answers are intentionally redacted.

**Note:** The extraction process may display a warning about extra bytes at the beginning of the archive. This is expected because the ZIP archive is embedded after the image data.

---

## Full Investigation Chain

```text
grid_dump
   |
   v
file grid_dump
   |
   v
File identified as unknown data
   |
   v
xxd grid_dump
   |
   v
Readable marker identifies JPEG format
   |
   v
hexedit grid_dump
   |
   v
Restore JPEG magic bytes
   |
   v
file grid_dump
   |
   v
Open repaired image
   |
   v
Inspect image for visual clues
   |
   v
exiftool
   |
   v
Extract timestamp and GPS coordinates
   |
   v
Convert coordinates and verify location
   |
   v
strings grid_dump
   |
   v
Discover hidden filename and password hint
   |
   v
binwalk grid_dump
   |
   v
Identify embedded encrypted ZIP archive
   |
   v
unzip -P <password> grid_dump
   |
   v
cat orders.txt
   |
   v
Review extracted investigation evidence
```

---

## Mistakes and Lessons Learned

| What Happened | What I Learned |
|---|---|
| Initially used `cd desktop` and received a directory error. | Linux paths are case-sensitive. The correct directory was `Desktop`. |
| Expected to find surviving magic bytes, as shown in the room's example. | The actual evidence had its entire signature removed, so I had to rely on the readable marker. |
| The image initially appeared unusable. | A damaged file signature does not necessarily mean the underlying data is lost. |
| The embedded ZIP archive produced an extra-bytes warning. | This is expected when extracting an archive embedded inside another file. |

---

## Tools and Commands Used

```bash
# Navigate to the evidence
cd Desktop
ls

# Identify the file type
file grid_dump

# Inspect hexadecimal and ASCII data
xxd grid_dump | head -2

# Edit the file signature
hexedit grid_dump

# Extract timestamp and GPS metadata
exiftool -DateTimeOriginal -GPSPosition grid_dump

# Convert GPS coordinates to decimal format
exiftool -c "%.6f" -GPSPosition grid_dump

# Search for readable strings
strings grid_dump

# Detect embedded files
binwalk grid_dump

# Extract the password-protected archive
unzip -P <password> grid_dump

# Read the extracted file
cat orders.txt
```

### Tool Summary

| Tool | Purpose |
|---|---|
| `file` | Identifies file types using file contents |
| `xxd` | Displays hexadecimal and ASCII representations |
| `hexedit` | Allows direct editing of file bytes |
| `exiftool` | Extracts EXIF metadata and GPS information |
| `strings` | Finds readable text inside binary files |
| `binwalk` | Detects embedded files and signatures |
| `unzip` | Extracts ZIP archives, including encrypted archives |

---

## Defender's View

This room also highlighted several important defensive lessons:

- **Remove sensitive metadata before sharing images.** EXIF timestamps and GPS coordinates can expose private information and locations.
- **Do not rely on file extensions for security.** File signatures provide better information about the actual file format.
- **Treat corrupted files as potential forensic evidence.** A file that cannot open may still contain recoverable information.
- **Inspect suspicious files for embedded content.** Tools such as Binwalk can help identify unexpected archives and embedded data.
- **Use strong archive passwords.** Password protection provides little benefit if the password is stored in a readable note alongside the archive.
- **Monitor suspicious outbound connections.** Unfamiliar external destinations, especially possible C2 infrastructure, should be investigated.
- **Handle digital evidence carefully.** Preserve original evidence and perform recovery and analysis on working copies whenever possible.

---

## Key Takeaways

- Magic bytes identify a file's actual format, regardless of its extension.
- A damaged signature can make an otherwise intact file appear unusable.
- `xxd` helps inspect raw bytes and readable markers.
- `hexedit` can repair corrupted file signatures.
- EXIF metadata may reveal timestamps, device details, and GPS coordinates.
- `strings` can expose readable clues hidden inside binary files.
- `binwalk` identifies embedded archives and other file signatures.
- An encrypted archive embedded inside an image can be extracted when the correct password is available.
- Digital forensics combines technical inspection with careful interpretation of evidence.

---


**Written by: Maha Fatima**

Cybersecurity Enthusiast | Aspiring Application Security Analyst

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
