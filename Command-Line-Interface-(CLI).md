# ⌨️ Command-Line Interface (CLI)

The CLI provides powerful, scriptable access to all comparison features with comprehensive options for power users and automation workflows.

## 🚀 Launching the CLI

### Quick Access Methods
```bash
# Option 1: Use the launcher
START_HERE.bat
# Choose: "2. ⌨️ Run Console Version"

# Option 2: Direct launch (Interactive mode)
python comparev2.py

# Option 3: Command-line help
python comparev2.py --help
```

## 🔧 Command Line Options

### Information Commands
```bash
# Show detailed help and usage information
python comparev2.py --help

# Display available video processing backends
python comparev2.py --demo

# Show version information
python comparev2.py --version
```

### Demo Mode Output Example
```bash
$ python comparev2.py --demo

[INFO] Detecting available video processing libraries...
[OK] VapourSynth detected and imported successfully
[OK] awsmfunc detected and imported successfully
[MODE] Using VapourSynth mode (high-quality video processing)

Available backends:
✅ VapourSynth (Professional quality)
✅ OpenCV (Reliable default)
✅ PIL (Universal fallback)

System ready for video processing!
```

## 📋 Interactive Mode Workflow

### Starting Interactive Mode
```bash
python comparev2.py
```

The interactive mode guides you through a complete comparison setup with intuitive prompts and intelligent defaults.

### Step 1: Comparison Mode Selection
```bash
[?] Choose comparison mode:
  > Multiple Sources    # Compare different releases
    Source vs Encode    # Compare original vs encode
```

**Multiple Sources**: Compare Netflix vs Blu-ray vs Web-DL
**Source vs Encode**: Validate your encoding against the original

### Step 2: Video Count Selection
```bash
[?] How many videos would you like to compare?
Enter number (2-10): 3
```

Supports 2-10 videos per comparison for comprehensive analysis.

### Step 3: Video Configuration
For each video, the CLI prompts for complete configuration:

```bash
[Video 1 of 3] Configuration:
[📁] Select video file: C:\Videos\source.mkv
[🏷️] Display name (e.g., "Netflix", "Blu-ray"): Source Material
[📐] Crop preset:
    1. No Crop
    2. 2.40:1 Letterbox
    3. 2.35:1 Letterbox
    4. Netflix Logo
    5. Custom Crop
    ... (see full list)
Choice (1-15): 1

[📺] Target resolution:
    1. 480p (854×480)
    2. 720p (1280×720)  
    3. 1080p (1920×1080) [Recommended]
    4. 1440p (2560×1440)
    5. 4K (3840×2160)
Choice (1-5): 3

[✂️] Trim video? (y/n): n
```

### Step 4: Frame Selection Method
```bash
[?] Frame selection method:
    1. Interval (evenly spaced)
  > 2. Custom frames (specific timestamps)

[📋] Enter frame numbers (comma-separated): 1000,5000,10000,15000
```

**Interval Mode**: Automatically spaces screenshots across video duration
**Custom Frames**: Precise control over comparison points

### Step 5: Processing Execution
```bash
[🎬] Starting Multiple Sources processing...
[🔄] Processing frame 1000 (1/4) - 25.0%
[🔄] Processing source.mkv - Cropping and resizing...
[🔄] Processing netflix.mkv - Cropping and resizing...
[🔄] Processing bluray.mkv - Cropping and resizing...
[📊] Screenshot generation complete: 12/12 successful
[✅] All screenshots generated successfully!
```

### Step 6: Upload Options
```bash
[?] Upload to slow.pics? (y/n): y
[?] Episode type:
    1. Single Episode
    2. Season Pack
Choice (1-2): 1

[🌐] Uploading to slow.pics...
[✅] Upload complete: https://slow.pics/c/example123
[🌐] Opening in browser...
```

## 🎛️ Advanced CLI Features

### Crop Preset Library
The CLI provides access to the complete crop preset library:

```bash
[📐] Available crop presets:
    1. No Crop
    2. 2.40:1 Letterbox (Ultra-wide cinema)
    3. 2.35:1 Letterbox (Wide cinema)
    4. 1.85:1 Letterbox (Standard cinema)
    5. Netflix Logo Removal
    6. Amazon Prime Logo
    7. Disney+ Interface
    8. Hulu Interface
    9. Dirty Lines (Top/Bottom)
    10. Pillarbox (4:3 on 16:9)
    11. Custom Crop
    12. Overscan Correction
    13. Streaming Generic
    14. Cinema Scope
    15. Academy Ratio
```

### Custom Crop Configuration
When selecting "Custom Crop":
```bash
[✂️] Custom crop configuration:
Enter crop values in pixels:
Left: 0
Right: 0  
Top: 138
Bottom: 138

[ℹ️] This will remove 138 pixels from top and bottom
Continue? (y/n): y
```

### Trim Configuration
For videos with intro/outro content:
```bash
[✂️] Trim configuration:
Start time (seconds, 0 for beginning): 120
End time (seconds, 0 for end): 0

[ℹ️] Will skip first 2 minutes
Continue? (y/n): y
```

## 📊 Processing Output

### Real-Time Progress
The CLI provides detailed progress information:

```bash
[🎬] Starting Multiple Sources processing...
[INFO] Using VapourSynth for high-quality processing
[📹] Video 1: source.mkv (1920x1080, 23.976 fps)
[📹] Video 2: netflix.mkv (1920x1080, 23.976 fps)  
[📹] Video 3: bluray.mkv (1920x1080, 23.976 fps)

[🔄] Processing frame 1000 (1/4) - 25.0%
[🔄] Processing frame 5000 (2/4) - 50.0%
[🔄] Processing frame 10000 (3/4) - 75.0%
[🔄] Processing frame 15000 (4/4) - 100.0%

[📊] Screenshot generation complete:
[✅] Successfully generated: 12/12
[📁] Output directory: C:\Screenshots\comparison_20250706_143022\
```

### Error Handling
Comprehensive error reporting with suggested solutions:

```bash
[❌] Error processing video: netflix.mkv
[📋] Issue: Could not read frame 15000
[💡] Suggestion: Frame might not exist, using fallback frame 10000
[✅] Continuing with available frames...

[⚠️] Warning: Custom frames not available in video 2
[🔄] Falling back to default frames: 100, 500, 1000
[✅] Processing continues...
```

## 🌐 Upload Integration

### Automatic Upload Configuration
```bash
[🌐] Upload configuration:
[?] Upload to slow.pics automatically? (y/n): y
[?] Collection type:
    1. Single Episode (ShowName S01E01 format)
    2. Season Pack (ShowName Season 1 format)
Choice: 1

[📝] Collection name format: "ShowName S01E01 source vs encode"
[?] Show/Series name: Attack on Titan
[?] Season number (1-99): 1  
[?] Episode number (1-999): 1

[📋] Final collection name: "Attack on Titan S01E01 source vs encode"
Continue? (y/n): y
```

### Upload Progress
```bash
[🌐] Uploading to slow.pics...
[📤] Uploading screenshot 1/12...
[📤] Uploading screenshot 2/12...
...
[✅] Upload complete!
[🔗] Comparison URL: https://slow.pics/c/abc123def
[🌐] Opening in default browser...
```

### Upload Error Handling
```bash
[❌] Upload failed: Network error
[💾] Screenshots saved locally: C:\Screenshots\comparison_20250706_143022\
[💡] Use "Upload Existing" feature in GUI to retry later
[📋] Or manually upload from the screenshots folder
```

## 🔧 Troubleshooting and Debugging

### Backend Detection Issues
```bash
# Check available backends
python comparev2.py --demo

# If VapourSynth issues:
[⚠️] VapourSynth import failed, falling back to OpenCV
[INFO] This is normal if VapourSynth isn't installed
[INFO] Install VapourSynth for higher quality processing
```

### Video Processing Errors
```bash
[❌] Error: Could not open video file
[📋] File: C:\Videos\problematic.mkv
[💡] Suggestions:
    - Check file exists and is accessible
    - Verify file isn't corrupted
    - Try moving to simpler path (no special characters)
    - Check file permissions
```

### Frame Selection Issues
```bash
[⚠️] Warning: Frame 25000 not found in video (max: 20000)
[🔄] Auto-adjusting to frame 20000
[✅] Processing continues with adjusted frames
```

## 📜 Command Reference

### Quick Commands
```bash
# Interactive mode (recommended for first-time users)
python comparev2.py

# Show help
python comparev2.py --help

# Show system info
python comparev2.py --demo

# Version info
python comparev2.py --version
```

### Environment Variables
```bash
# Set custom output directory
set SCREENSHOTS_DIR=D:\MyComparisons
python comparev2.py

# Enable debug output
set DEBUG=1
python comparev2.py
```

## 🚀 Automation and Scripting

### Batch File Integration
Create custom batch files for repeated workflows:

```batch
@echo off
echo Starting video comparison workflow...
cd /d "C:\path\to\enhanced-screens-comparison"
python comparev2.py
pause
```

### PowerShell Scripting
```powershell
# PowerShell automation example
$videos = @("source.mkv", "encode.mkv")
$outputDir = "C:\Comparisons\$(Get-Date -Format 'yyyyMMdd_HHmmss')"

Write-Host "Starting comparison of $($videos.Count) videos..."
& python comparev2.py
```

### Integration with Other Tools
The CLI's structured output makes it easy to integrate with:
- **Build systems**: Automated quality checking
- **CI/CD pipelines**: Encoding validation
- **Batch processing**: Multiple comparison workflows
- **File monitoring**: Automatic comparison on new files

## 💡 CLI Tips and Best Practices

### Workflow Efficiency
- **Use meaningful display names**: Makes results easier to interpret
- **Consistent frame selection**: Use same frames for series comparisons
- **Batch similar videos**: Group videos with similar characteristics
- **Save successful configurations**: Document working setups

### Performance Optimization
- **Start with fewer frames**: Test with 2-3 frames before large batches
- **Use appropriate resolution**: Don't upscale unnecessarily
- **Monitor system resources**: Check available RAM and CPU
- **Close other applications**: Free up resources for processing

### Quality Guidelines
- **Choose representative frames**: Select scenes with detail and motion
- **Use proper crops**: Remove letterboxes and logos for fair comparison
- **Match source quality**: Don't exceed source resolution
- **Install VapourSynth**: For professional-quality results

### Troubleshooting Strategy
1. **Start with `--demo`**: Check backend availability
2. **Test with simple setup**: Use 2 videos, no crops, 1080p
3. **Add complexity gradually**: Introduce crops, custom frames, etc.
4. **Check error messages**: CLI provides detailed diagnostic information
5. **Use fallback options**: GUI upload retry for failed CLI uploads

---

*The CLI provides maximum power and flexibility for video comparison workflows!* ⚡
