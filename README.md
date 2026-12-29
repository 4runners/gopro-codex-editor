# GoPro & iPhone Automated Video Editing Workflow

Automated batch-cutting, format conversion, and story assembly for GoPro (`GX*.MP4`) and iPhone (`.MOV`, `.HEIC`) trip footage on Windows 11 Pro using **OpenAI Codex CLI**, **FFmpeg**, **ImageMagick**, and **DaVinci Resolve Free**.

---

## Workflow Overview

```mermaid
flowchart TD
    subgraph Inputs ["1. Raw Media on External Drive (E:\Xiao_Backup\Videos\Trip_Folder)"]
        A1["GoPro Videos<br/>(GX*.MP4 - 8-bit HEVC)"]
        A2["iPhone Videos<br/>(*.MOV - 10-bit HDR)"]
        A3["iPhone Photos<br/>(*.HEIC)"]
        A4["Stock Music<br/>(*.mp3)"]
    end

    subgraph Agent ["2. Automated Processing (OpenAI Codex CLI + AGENTS.md)"]
        B1["Launch Windows Terminal<br/>codex --ask-for-approval on-request"]
        B2["FFmpeg: Chronological Cut<br/>3s clips every 25s -> 8-bit H.264"]
        B3["FFmpeg: Format Fix<br/>.MOV -> 1080p 29.97fps H.264 .mp4"]
        B4["ImageMagick: Photo Fix<br/>.HEIC -> .jpg"]
        B5["FFmpeg: Auto-Assembly<br/>Intro + Clips + Photos + Looped Music (-18 dB) + Title"]
    end

    subgraph Outputs ["3. Output & Optional Polish"]
        C1["_Codex_Edit\Final_Auto_Edit.mp4<br/>(Ready to watch & post)"]
        C2["DaVinci Resolve Free (Optional)<br/>Dynamic Zoom, Text+ Titles, Audio Ducking"]
        C3["GitHub Repo<br/>(AGENTS.md, README.md, .gitignore)"]
    end

    A1 & A2 & A3 & A4 --> B1
    B1 --> B2 & B3 & B4
    B2 & B3 & B4 --> B5
    B5 --> C1
    C1 -. "Need manual tweaks?" .-> C2
    C2 --> C1
    B1 -. "Version-controlled rules" .-> C3
```

---

## 1. One-Time Tool Setup (Windows PowerShell)

Run these commands once on a new Windows machine to install the required command-line tools:

```powershell
# Install FFmpeg (video cutting, H.264 transcoding, audio mixing)
winget install -e --id Gyan.FFmpeg

# Install ImageMagick (batch .HEIC to .JPG photo conversion)
winget install -e --id ImageMagick.ImageMagick

# Install OpenAI Codex CLI
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com | iex"
```

*(Also install **DaVinci Resolve Free** for Windows x86 from Blackmagic Design for optional manual timeline polish).*

---

## 2. How to Edit a New Trip Folder

1. **Create a trip folder** on your external drive (e.g., `E:\Xiao_Backup\Videos\2027_01_Trip`).
2. **Place `AGENTS.md`** in the parent `E:\Xiao_Backup\Videos\` directory (or inside the trip folder) so Codex reads your rules automatically.
3. **Copy your raw files** into the trip folder:
   - GoPro `.MP4` files (`GX*.MP4`)
   - iPhone `.MOV` videos and `.HEIC` photos
   - One background music `.mp3` file
4. **Open Windows Terminal** inside the trip folder and launch Codex with command approvals enabled:

```powershell
cd "E:\Xiao_Backup\Videos\2027_01_Trip"
codex --ask-for-approval on-request
```

5. **Paste your editing prompt** into Codex:

```text
Follow AGENTS.md to cut and assemble this trip. Put IMG_1234.MOV at the very front as the intro, add an opening title "Winter Trip 2027" for the first 4 seconds, and render Final_Auto_Edit.mp4.
```

6. **Approve execution** when Codex prompts you to run the FFmpeg/ImageMagick script.

---

## 3. Manual Fallback Commands (Without Codex)

If you ever want to run individual conversion or cutting steps directly in Windows Terminal:

### Convert iPhone `.MOV` (10-bit HDR) to DaVinci-Ready `.MP4` (8-bit H.264)
```powershell
New-Item -ItemType Directory -Force -Path "05_iPhone_Converted" | Out-Null
Get-ChildItem -File -Filter "*.MOV" | ForEach-Object {
    $outPath = Join-Path "05_iPhone_Converted" ($_.BaseName + ".mp4")
    ffmpeg -y -v error -i $_.FullName -c:v libx264 -preset fast -crf 18 -pix_fmt yuv420p -r 29.97 -c:a aac -b:a 192k $outPath
}
```

### Convert iPhone `.HEIC` Photos to `.JPG`
```powershell
New-Item -ItemType Directory -Force -Path "06_iPhone_Photos" | Out-Null
magick mogrify -path "06_iPhone_Photos" -format jpg *.HEIC
```

### Extract 3-Second GoPro Highlights Every 25 Seconds
```powershell
New-Item -ItemType Directory -Force -Path "04_Montage_Clips" | Out-Null
$clips = Get-ChildItem -File -Filter "GX*.MP4" | Sort-Object { $_.Name.Substring(4,4) }, { $_.Name.Substring(2,2) }
$clipIndex = 1
foreach ($file in $clips) {
    $dur = [double](ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 $file.FullName)
    for ($t = 2; $t + 3 -le $dur; $t += 25) {
        $outName = ("Clip_{0:D3}_{1}" -f $clipIndex, $file.Name)
        ffmpeg -y -v error -ss $t -i $file.FullName -t 3 -c:v libx264 -preset fast -crf 20 -pix_fmt yuv420p -c:a aac -b:a 192k (Join-Path "04_Montage_Clips" $outName)
        $clipIndex++
    }
}
```

---

## 4. DaVinci Resolve Quick Reference (Optional Polish)

- **Project Settings:** `1920 x 1080 HD`, `29.97 fps`
- **Track Layout:**
  - `V2`: Opening `Text+` title overlay (3–5 seconds, white font with Drop Shadow)
  - `V1`: Video clips and `.jpg` photos (set photos to **2.5–3s** and turn on **Dynamic Zoom** in Inspector)
  - `A1`: Original camera / live event audio (`0 dB`)
  - `A2`: Looped `.mp3` background music (`-18 dB` to `-22 dB`, `24 Frame Cross Fade` at loop seams, 2s fade-out at end)
- **Export (`Deliver` Tab):** Preset **YouTube** or **H.264 Master** -> `MP4`, `1920x1080`, `29.97 fps`
