# Video Editing Automation Rules (GoPro + iPhone)

When asked to edit, cut, or prepare a trip folder in this directory, follow these exact rules without modifying or deleting any original source files:

1. **Workspace & Output:**
   - Save all generated intermediate clips and final renders inside a subfolder named `_Codex_Edit`.

2. **iPhone Media Compatibility:**
   - Convert any `.MOV` files to `1920x1080`, `29.97` fps, 8-bit `yuv420p` H.264 `.mp4` (`-preset fast -crf 18`, AAC `192k`) so they play cleanly in Windows and DaVinci Resolve Free.
   - Convert any `.HEIC` photos to `.jpg` using `magick mogrify -format jpg`.

3. **GoPro Chronological Highlight Cutting (`GX*.MP4`):**
   - Sort files chronologically by GoPro recording number (`[4..7]`) and chapter (`[2..3]`).
   - Extract 3-second highlight clips every 25 seconds (starting at 2 seconds to skip initial camera shake).
   - Re-encode each snippet to `1920x1080`, `29.97` fps, 8-bit `yuv420p` H.264 (`-preset fast -crf 20`, AAC `192k`) so every clip starts on a clean keyframe.

4. **Automated Story Assembly (`Final_Auto_Edit.mp4`):**
   - **Track V1 (Sequence Order):** Requested intro `.mp4` clip first -> chronological GoPro highlight clips -> converted `.jpg` photos (3 seconds each, scaled/padded to `1920x1080` with subtle zoom).
   - **Track A1 (Original Audio):** Preserve original camera and live event audio at 100% volume.
   - **Track A2 (Background Music):** If an `.mp3` file is present, loop it to cover the full timeline with smooth crossfades, lower volume to `-18 dB` so it never overpowers live audio, and apply a 2-second fade-out at the end.
   - **Titles & Captions:** If requested in the prompt, burn in an opening title (`drawtext`) for the first 4 seconds or `.srt` captions.

5. **Execution & Safety:**
   - Always display the planned script or commands and ask for user approval before executing FFmpeg or ImageMagick.
