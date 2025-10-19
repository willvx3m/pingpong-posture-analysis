# Simple Guide to Crop and Convert Videos on Using ffmpeg on Ubuntu

This guide explains how to crop videos (by time and size) and convert MP4 to AVI on Ubuntu using **FFmpeg**, a powerful command-line tool. It includes simple steps and examples for beginners.

## Prerequisites
1. **Install FFmpeg**:
   Open a terminal (`Ctrl + Alt + T`) and run:
   ```bash
   sudo apt update
   sudo apt install ffmpeg
   ```
   Verify installation:
   ```bash
   ffmpeg -version
   ```

2. **Backup**: Always keep a copy of your original video files before editing.

---

## 1. Crop Video by Time (Trimming)
Trimming cuts a specific portion of a video based on start and end times.

### Command
```bash
ffmpeg -i input.mp4 -ss start_time -t duration output.mp4
```
- `-i input.mp4`: Input video file.
- `-ss start_time`: Start time (e.g., `10` for 10 seconds, or `00:00:10`).
- `-t duration`: Length of the output clip (e.g., `30` for 30 seconds).
- Alternatively, use `-to end_time` to specify the end time instead of duration.

### Example
Trim a video from 10 seconds to 40 seconds:
```bash
ffmpeg -i input.mp4 -ss 10 -t 30 trimmed_output.mp4
```
or
```bash
ffmpeg -i input.mp4 -ss 00:00:10 -to 00:00:40 trimmed_output.mp4
```

### Tip
- To find the video’s duration:
  ```bash
  ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 input.mp4
  ```
- For faster trimming (no re-encoding), add `-c:v copy -c:a copy` (may not always work):
  ```bash
  ffmpeg -i input.mp4 -ss 10 -t 30 -c:v copy -c:a copy trimmed_output.mp4
  ```

---

## 2. Crop Video by Size (Spatial Cropping)
Spatial cropping extracts a rectangular portion of the video frame.

### Command
```bash
ffmpeg -i input.mp4 -vf "crop=w:h:x:y" output.mp4
```
- `w`: Width of the cropped area (in pixels).
- `h`: Height of the cropped area (in pixels).
- `x`: X-coordinate of the top-left corner.
- `y`: Y-coordinate of the top-left corner.

### Example
Crop a 1280x720 video to a 640x480 area starting at position (100, 50):
```bash
ffmpeg -i input.mp4 -vf "crop=640:480:100:50" cropped_output.mp4
```

### Tip
- To find the video’s dimensions:
  ```bash
  ffprobe -v error -show_entries format=width,height -of default=noprint_wrappers=1 input.mp4
  ```
- Use a video player (e.g., VLC) to visually determine crop coordinates.

---

## 3. Convert MP4 to AVI
Convert an MP4 video to AVI format.

### Command
```bash
ffmpeg -i input.mp4 output.avi
```

### Example
Convert `input.mp4` to `output.avi`:
```bash
ffmpeg -i input.mp4 -c:v mpeg4 -c:a mp3 output.avi
```
- `-c:v mpeg4`: Uses MPEG-4 video codec.
- `-c:a mp3`: Uses MP3 audio codec.

### Tip
- For faster conversion (no re-encoding), use `-c:v copy -c:a copy` (may not work if codecs are incompatible):
  ```bash
  ffmpeg -i input.mp4 -c:v copy -c:a copy output.avi
  ```

---

## 4. Combine Cropping (Time and Size) and Conversion
You can trim, crop spatially, and convert to AVI in one command.

### Command
```bash
ffmpeg -i input.mp4 -ss start_time -t duration -vf "crop=w:h:x:y" -c:v mpeg4 -c:a mp3 output.avi
```

### Example
Trim from 10 to 40 seconds, crop to 640x480 at (100,50), and convert to AVI:
```bash
ffmpeg -i input.mp4 -ss 10 -t 30 -vf "crop=640:480:100:50" -c:v mpeg4 -c:a mp3 cropped_trimmed_output.avi
```

---

## 5. GUI Alternative
If you prefer a graphical interface:
- **Kdenlive**: A video editor for trimming and cropping.
  ```bash
  sudo apt install kdenlive
  ```
  - Import video, use timeline to trim, apply crop effect, and export as AVI.
- **WinFF**: A simple FFmpeg GUI for trimming and converting.
  ```bash
  sudo apt install winff
  ```
  - Add video, set start/duration, choose AVI, and convert.

---

## Additional Tips
- **Preview**: Use VLC to check video duration or crop coordinates before processing.
- **Documentation**: Run `man ffmpeg` or visit the [FFmpeg website](https://ffmpeg.org/documentation.html) for more details.
- **Disk Space**: Video processing can create large files; ensure you have enough space.

</xaiArtifact>