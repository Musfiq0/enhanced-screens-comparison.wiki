# 🚀 Advanced CLI - Complete Command Reference (v3.0)

The Advanced CLI (`comp-cli.py`) provides complete command-line access to all Enhanced Screenshot Comparison Tool features with professional automation capabilities and comprehensive argument support.

## 🎯 Quick Start

### Basic Usage
```bash
# Simple comparison
python comp-cli.py video1.mkv video2.mkv

# With custom collection name and upload
python comp-cli.py source.mkv encode.mkv -cn "My Comparison" -u

# Custom frames
python comp-cli.py *.mkv -f 1000,5000,9000 -cn "Frame Test" -u
```

### Information Commands
```bash
python comp-cli.py -h           # Show complete help
python comp-cli.py --help       # Complete syntax reference
```

## 📝 Complete Syntax Reference

### Basic Command Structure
```bash
python comp-cli.py [videos] [global-options] [individual-processing]
```

### Positional Arguments
```bash
videos                          # Video file paths (space-separated)
```

### Global Options

#### Frame Selection
```bash
-f, --frames FRAMES            # Comma-separated frame numbers (e.g., 1000,5000,9000)
-rf, --random-frames COUNT     # Generate COUNT random frames
-fr, --frame-range START:END   # Frame range (e.g., 1000:5000)
-fi, --frame-interval SECONDS  # Frame interval in seconds (e.g., 300 for every 5 min)
```

#### Processing Options
```bash
-c, --crop PRESET              # Crop preset or custom values
-r, --resolution PRESET        # Resolution preset or custom values
-po, --processing-order ORDER  # Processing order (cf/rf for short)
-ts, --trim-start FRAMES       # Trim frames from start
-te, --trim-end FRAMES         # Trim frames from end
-ps, --pad-start FRAMES        # Add black frames at start
-pe, --pad-end FRAMES          # Add black frames at end
-rm, --resize-method METHOD    # Resize method (n/c/i for short)
```

#### Directories
```bash
-o, --output-dir DIR           # Output directory for comparisons
-sd, --screenshots-dir DIR     # Directory for screenshots (default: Screenshots)
```

#### Upload Options
```bash
-cn, --collection-name NAME    # Collection name for slow.pics (required for upload)
-u, --upload                  # Upload to slow.pics after generation
-uo, --upload-only            # Upload existing screenshots (skip generation)
-ct, --collection-type TYPE   # Collection type (s/ss for short)
-nb, --no-browser             # Don't open browser after upload
-dr, --dry-run                # Test without execution
```

#### Configuration
```bash
--config FILE                 # Load configuration from JSON file
-sc, --save-config FILE       # Save current configuration to JSON file
```

#### Processing Options
```bash
-nc, --no-collage             # Generate individual screenshots only
-q, --quiet                   # Suppress non-essential output
-v, --verbose                 # Enable verbose output
```

### Individual Video Processing

#### Crop Configuration
```bash
-vc, --video-crops "crop1;crop2;crop3"     # Crop coordinates per video (x1,y1,x2,y2)
```

#### Resize Configuration
```bash
-vr, --video-resolutions "res1;res2;res3"     # Target resolution per video (WIDTHxHEIGHT)
```

#### Processing Order
```bash
-vpo, --video-processing-orders "order1;order2"       # Processing order per video (cf/rf for short)
```

## 💡 Real-World Examples

### Basic Comparisons

#### Simple Two-Video Comparison
```bash
python comp-cli.py source.mkv encode.mkv \
  -cn "Source vs Encode Test" \
  -u
```

#### Multiple Videos with Custom Frames
```bash
python comp-cli.py netflix.mkv bluray.mkv webdl.mkv \
  -f 2000,6000,10000,14000 \
  -cn "Netflix vs Blu-ray vs Web-DL" \
  -u
```

#### Interval-Based Frame Selection
```bash
python comp-cli.py *.mkv \
  -i 300 \
  -cn "Season 1 Quality Comparison" \
  -u
```

### Advanced Processing

#### Individual Video Cropping
```bash
python comp-cli.py netflix.mkv bluray.mkv \
  -vc "0,138,1920,942;0,0,1920,1080" \
  -cn "Netflix vs Blu-ray Cropped" \
  -u
```

#### Individual Video Resizing
```bash
python comp-cli.py source.mkv encode1.mkv encode2.mkv \
  -vr "1920x1080;1920x1080;1280x720" \
  -cn "Multi-Resolution Comparison" \
  -u
```

#### Combined Crop and Resize
```bash
python comp-cli.py source.mkv encode.mkv \
  -vc "0,20,1920,1060;0,20,1920,1060" \
  -vr "1920x1080;1920x1080" \
  -f 1000,5000,9000 \
  -cn "Source vs Encode Processed" \
  -u
```

#### Complex Processing Order
```bash
python comp-cli.py source.mkv encode.mkv \
  -vc "0,138,1920,942;0,138,1920,942" \
  -vr "1920x1080;1920x1080" \
  -vpo "cf;rf" \
  -cn "Processing Order Test" \
  -u
```

### Batch Processing

#### Process Entire Season
```bash
python comp-cli.py source_s01e*.mkv \
  -fi 300 \
  -vr "1920x1080" \
  -cn "Season 1 Source Quality" \
  -u
```

#### Compare Multiple Encodes
```bash
python comp-cli.py source.mkv x264.mkv x265.mkv av1.mkv \
  -vc "0,138,1920,942;0,138,1920,942;0,138,1920,942;0,138,1920,942" \
  -f 2000,6000,10000 \
  -cn "Codec Comparison Test" \
  -u
```

### Upload-Only Mode

#### Upload Existing Screenshots
```bash
python comp-cli.py -uo \
  -cn "Previous Comparison Results" \
  -sd "./Screenshots/comparison_20250706_143022"
```

#### Upload from Custom Directory
```bash
python comp-cli.py -uo \
  -cn "Archive Comparison" \
  -sd "D:\Archive\Screenshots\old_comparison"
```

## 🎛️ Processing Configuration Details

### Crop Coordinates
Crop format: `x1,y1,x2,y2` where:
- `x1,y1` = top-left corner coordinates
- `x2,y2` = bottom-right corner coordinates

```bash
# Remove letterboxing (2.35:1 content)
--crop "0,138,1920,942"

# Remove Netflix logo area
--crop "0,0,1920,970"

# Remove streaming platform watermarks
--crop "0,50,1920,1030"
```

### Resolution Formats
Resolution format: `WIDTHxHEIGHT`

```bash
# Common resolutions
--resize "1920x1080"    # 1080p
--resize "1280x720"     # 720p
--resize "3840x2160"    # 4K
--resize "2560x1440"    # 1440p
```

### Time Formats
Time can be specified as:
- **Seconds**: `120` (2 minutes)
- **MM:SS**: `02:30` (2 minutes 30 seconds)
- **HH:MM:SS**: `01:30:45` (1 hour 30 minutes 45 seconds)

```bash
# Skip opening credits
--trim "120;120"

# Skip opening and ending
--trim "00:02:00;00:02:00"

# Different trim times per video
--trim "120;90;150"
```

### Processing Order Options
- `crop,resize` - Crop first, then resize
- `resize,crop` - Resize first, then crop
- `encode` - Use video's processing order
- `resize` - Resize only
- `crop` - Crop only

```bash
# Different processing per video
--order "crop,resize;resize,crop;encode"
```

## 🔧 Advanced Features

### Multiple File Processing
```bash
# Wildcard patterns
python comp-cli.py *.mkv -cn "All MKV Files"

# Specific file selection
python comp-cli.py episode01.mkv episode02.mkv episode03.mkv

# Mixed formats
python comp-cli.py source.mkv encode.mp4 web.avi
```

### Semi-Automated Workflows
```bash
# Process with consistent settings
python comp-cli.py source_*.mkv \
  --crop "0,138,1920,942" \
  --resize "1920x1080" \
  -i 300 \
  -cn "Batch Processing Test"
```

### Error Recovery
```bash
# Process with individual configurations
python comp-cli.py video1.mkv video2.mkv video3.mkv \
  --crop "0,138,1920,942;0,0,1920,1080;" \
  --resize "1920x1080;;" \
  -cn "Partial Configuration Test"
# Note: Empty values use defaults
```

## 📊 Integration with Other Modes

### Compatible Output
- **Screenshots**: Work with GUI upload feature
- **Folder Structure**: Same as GUI/Console output
- **Naming**: Compatible with all upload methods

### Workflow Combinations
```bash
# CLI generation + GUI upload retry
python comp-cli.py source.mkv encode.mkv -f 1000,5000
# Then use GUI "Upload Existing" if upload fails

# Console setup + CLI execution
# Use console mode to test settings, then CLI for batch
```

## 🎯 Professional Workflows

### Release Comparison Workflow
```bash
# Compare streaming vs physical media
python comp-cli.py \
  "Netflix.S01E01.mkv" \
  "BluRay.S01E01.mkv" \
  "WebDL.S01E01.mkv" \
  -vc "0,138,1920,942;0,0,1920,1080;0,100,1920,980" \
  -vr "1920x1080;1920x1080;1920x1080" \
  -f 1500,4000,8000,12000,16000 \
  -cn "Show S01E01 Release Comparison" \
  -u
```

### Encoding Validation Workflow
```bash
# Validate encode quality against source
python comp-cli.py \
  "source.mkv" \
  "x264_encode.mkv" \
  "x265_encode.mkv" \
  "av1_encode.mkv" \
  -vc "0,138,1920,942;0,138,1920,942;0,138,1920,942;0,138,1920,942" \
  -ts 300 \
  -f 1000,3000,5000,7000,9000 \
  -cn "Codec Quality Comparison" \
  -u
```

### Quality Control Workflow
```bash
# Frame-accurate comparison for critical scenes
python comp-cli.py \
  original.mkv compressed.mkv \
  -vc "0,0,1920,1080;0,0,1920,1080" \
  -f 2450,7890,12340,18760,24580 \
  -ps 2 \
  -cn "Critical Scene Analysis" \
  -u
```

## 🐛 Troubleshooting and Error Handling

### Common Error Messages

#### File Not Found
```bash
Error: Video file not found: missing.mkv
Solution: Check file path and ensure file exists
```

#### Invalid Crop Format
```bash
Error: Invalid crop format for video 1: "invalid"
Expected: x1,y1,x2,y2 (four integers)
Solution: Use format like "0,138,1920,942"
```

#### Invalid Resolution Format
```bash
Error: Invalid resize format for video 2: "invalid"
Expected: WIDTHxHEIGHT
Solution: Use format like "1920x1080"
```

#### Mismatched Video Count
```bash
Error: Crop values provided for 3 videos but only 2 videos specified
Solution: Match the number of semicolon-separated values to video count
```

### Validation Examples
```bash
# Correct: 2 videos, 2 crop values
python comp-cli.py video1.mkv video2.mkv --crop "0,138,1920,942;0,0,1920,1080"

# Correct: 3 videos, 3 resize values
python comp-cli.py v1.mkv v2.mkv v3.mkv --resize "1920x1080;1280x720;1920x1080"

# Correct: Partial configuration (empty values use defaults)
python comp-cli.py v1.mkv v2.mkv --crop "0,138,1920,942;"
```

## 🔍 Debugging and Verbose Output

### Debug Information
The CLI provides clear feedback for all operations:

```bash
$ python comp-cli.py source.mkv encode.mkv -cn "Test" -u

[INFO] Enhanced Screenshot Comparison Tool - CLI Mode
[INFO] Processing 2 videos with default frames
[INFO] Using frames: [100, 500, 1000, 5000, 10000]
[INFO] Output directory: Screenshots/comparison_20250707_102030

[PROCESS] Processing video 1/2: source.mkv
[PROCESS] Processing video 2/2: encode.mkv

[SUCCESS] Screenshots generated successfully
[UPLOAD] Uploading to slow.pics with collection: "Test"
[SUCCESS] Upload complete: https://slow.pics/c/abc123
[INFO] Process completed successfully
```

### Error Recovery
The CLI continues processing even if individual operations fail:

```bash
[WARNING] Frame 15000 not available in video 2, using frame 10000
[WARNING] Crop coordinates adjusted for video resolution
[SUCCESS] Processing completed with warnings
```

## 💻 Automation and Scripting

### PowerShell Integration
```powershell
# Batch process multiple comparisons
$videos = @(
    @("source1.mkv", "encode1.mkv"),
    @("source2.mkv", "encode2.mkv"),
    @("source3.mkv", "encode3.mkv")
)

foreach ($pair in $videos) {
    $name = [System.IO.Path]::GetFileNameWithoutExtension($pair[0])
    & python comp-cli.py $pair[0] $pair[1] `
        --crop "0,138,1920,942;0,138,1920,942" `
        --resize "1920x1080;1920x1080" `
        -f 1000,5000,9000 `
        -cn "$name Comparison" `
        -u
}
```

### Batch File Examples
```batch
@echo off
REM Automated season comparison

set SEASON_DIR=C:\Videos\Season1
set OUTPUT_BASE=C:\Comparisons\Season1

for %%f in ("%SEASON_DIR%\source_*.mkv") do (
    set EPISODE=%%~nf
    python comp-cli.py "%%f" "%SEASON_DIR%\encode_%EPISODE%.mkv" ^
        --crop "0,138,1920,942;0,138,1920,942" ^
        -i 300 ^
        -cn "%EPISODE% Quality Check" ^
        -u
)
```

### Unix/Linux Shell Scripts
```bash
#!/bin/bash
# Automated encoding validation

SOURCE_DIR="/media/sources"
ENCODE_DIR="/media/encodes"

for source_file in "$SOURCE_DIR"/*.mkv; do
    basename=$(basename "$source_file" .mkv)
    encode_file="$ENCODE_DIR/${basename}_encoded.mkv"
    
    if [[ -f "$encode_file" ]]; then
        python comp-cli.py "$source_file" "$encode_file" \
            --crop "0,138,1920,942;0,138,1920,942" \
            --resize "1920x1080;1920x1080" \
            -f 2000,6000,10000 \
            -cn "$basename Encode Validation" \
            -u
    fi
done
```

## 🎯 Best Practices

### Efficient Workflows
- **Test with fewer frames first**: Use 2-3 frames before large batches
- **Use consistent crop/resize**: Maintain same settings across series
- **Organize by collection**: Use descriptive collection names
- **Validate settings**: Test individual processing before automation

### Quality Guidelines
- **Choose representative frames**: Include action, dialogue, and detail scenes
- **Match video characteristics**: Use same crop/resize for similar content
- **Consider source quality**: Don't upscale beyond source resolution
- **Use appropriate intervals**: 300 seconds (5 minutes) for most content

### Performance Optimization
- **Process in batches**: Group similar videos together
- **Use appropriate resolution**: Balance quality vs processing time
- **Monitor system resources**: Ensure adequate RAM and storage
- **Close other applications**: Free up system resources

### Error Prevention
- **Validate file paths**: Ensure all videos exist before processing
- **Check video properties**: Verify resolution and frame count
- **Use consistent formatting**: Follow semicolon-separated value rules
- **Test configurations**: Run small tests before large batches

---

*The Advanced CLI v3.0 provides maximum power and flexibility for professional video comparison workflows with robust automation capabilities!* 🚀
| `-rm` | `--resize-method` | Resize method: `common`/`c`, `individual`/`i`, `none`/`n` |
| `-po` | `--processing-order` | Global processing order: `crop-first`/`cf`, `resize-first`/`rf` |

### Individual Video Processing
| Short | Long | Description |
|-------|------|-------------|
| `-vc` | `--video-crops` | Individual crop for each video: `"preset"`, `"L,T,R,B"`, `"none"` |
| `-vr` | `--video-resolutions` | Individual resolution: `"preset"`, `"WxH"`, `"none"` |
| `-vpo` | `--video-processing-orders` | Individual processing order: `"crop-first"`/`"cf"`, `"resize-first"`/`"rf"` |

### Frame Selection
| Short | Long | Description |
|-------|------|-------------|
| `-f` | `--frames` | Specific frame numbers: `FRAME1,FRAME2,...` |
| `-fi` | `--frames-interval` | Frame interval for automatic selection |
| `-fc` | `--frames-count` | Number of frames to generate (default: 5) |
| `-fo` | `--frames-offset` | Starting frame offset (default: 100) |

### Video Trimming
| Short | Long | Description |
|-------|------|-------------|
| `-ts` | `--trim-start` | Trim start time in seconds |
| `-te` | `--trim-end` | Trim end time in seconds |
| `-ps` | `--pad-start` | Pad start time in seconds |
| `-pe` | `--pad-end` | Pad end time in seconds |

### Upload Options
| Short | Long | Description |
|-------|------|-------------|
| `-u` | `--upload` | Upload to slow.pics after generation |
| `-col` | `--collection-name` | Collection name for slow.pics upload |
| `-ct` | `--collection-type` | Collection type: `single`/`s`, `season`/`ss` |
| `-ser` | `--series-name` | Series/show name for auto-naming |
| `-sea` | `--season` | Season number for auto-naming |
| `-epi` | `--episode` | Episode number for auto-naming |

### Output Options
| Short | Long | Description |
|-------|------|-------------|
| `-o` | `--output-dir` | Output directory for screenshots |
| `-sd` | `--screenshots-dir` | Existing screenshots directory for upload-only |
| `-nb` | `--no-browser` | Don't open browser after upload |
| `-q` | `--quiet` | Quiet mode - minimal output |
| `-v` | `--verbose` | Verbose mode - detailed output |

### Configuration
| Short | Long | Description |
|-------|------|-------------|
| `-cfg` | `--config` | Load configuration from JSON file |
| `-scfg` | `--save-config` | Save current configuration to JSON file |

## Practical Examples

### Quick Operations (Short Form)
```bash
# Basic comparison
python comp-cli.py -V movie_a.mkv movie_b.mkv -n "Version A" "Version B"

# Source vs encode with crop
python comp-cli.py -m source-encode -s source.mkv -e encode.mkv -cp 2.35:1

# Quick upload
python comp-cli.py -V file1.mkv file2.mkv -cp streaming -r 1080p -u

# Multiple frames with interval
python comp-cli.py -V source.mkv -fi 3000 -fc 6 -fo 500

# Custom crop and trim
python comp-cli.py -V video.mkv -cc 0,138,0,138 -ts 120 -te 60
```

### Professional Workflows (Mixed Form)
```bash
# Streaming service comparison
python comp-cli.py -V netflix.mkv amazon.mkv disney.mkv \\
                   -n "Netflix" "Prime" "Disney+" \\
                   -vc "netflix" "amazon" "disney" \\
                   -r 1080p -u -ser "Your Show" -sea 1 -epi 1

# Individual video processing
python comp-cli.py -V 4k_source.mkv encode.mkv 1080p_ref.mkv \\
                   -n "4K Source" "Encode" "1080p Ref" \\
                   -vc "dirty-lines" "none" "0,138,0,138" \\
                   -vr "1920x1080" "none" "none" \\
                   -vpo "crop-first" "resize-first" "crop-first"

# Encoding validation pipeline
python comp-cli.py -m source-encode -s master.mkv -e x264_out.mkv \\
                   -cp 2.40:1 -r 1080p -f 1500,4500,8500,12500 \\
                   -u -col "x264 Quality Test" -v

# Batch with configuration
python comp-cli.py -cfg episode_template.json \\
                   -V "S01E02_netflix.mkv" "S01E02_bluray.mkv" \\
                   -n "Netflix S01E02" "Blu-ray S01E02" \\
                   -u -ser "Attack on Titan" -sea 1 -epi 2
```

### Advanced Use Cases
```bash
# Quality issue handling
python comp-cli.py -V dirty.mkv pillarbox.mkv clean.mkv \\
                   -vc "dirty-lines" "pillarbox" "none" \\
                   -vpo "crop-first" "crop-first" "resize-first" \\
                   -r 1080p -u

# Time-based processing
python comp-cli.py -V long_video.mkv \\
                   -ts 600 -te 120 -ps 30 -pe 30 \\
                   -fi 2400 -fc 10

# Upload existing with custom settings
python comp-cli.py -uo -sd ./Screenshots/old_comparison/ \\
                   -col "Previous Results" -nb

# Save configuration template
python comp-cli.py -V template.mkv -cp 2.35:1 -r 1080p \\
                   -fi 1800 -fc 6 -scfg template.json
```

## Key Features & Capabilities

### Command Efficiency
- **Short aliases** for all major commands (single/double/triple letters)
- **Long descriptive names** for clarity and documentation
- **Mixed usage** - combine short and long forms in same command
- **Intuitive abbreviations** - logical letter combinations

### Individual Video Processing
The Advanced CLI supports **individual processing settings** for each video:

#### Key Features
- **Per-video cropping**: Different crop settings for each video (`-vc`)
- **Per-video resizing**: Individual resolution targets (`-vr`)
- **Dynamic processing order**: Choose crop-first or resize-first per video (`-vpo`)
- **Mix and match**: Use presets for some videos, custom values for others

#### Why Individual Processing?
- **Different sources need different crops**: 4K sources vs 1080p sources
- **Encoding artifacts**: Some encodes don't need cropping
- **Processing order matters**: Prevents over-cropping or under-cropping

```bash
# Individual processing example (short form)
python comp-cli.py -V 4k_source.mkv encode.mkv 1080p_source.mkv \\
                   -n "4K WEB-DL" "Encode" "1080p WEB-DL" \\
                   -vc "0,138,0,138" "none" "0,138,0,138" \\
                   -vr "1920x1080" "none" "none" \\
                   -vpo "resize-first" "none" "crop-first"
```

## Common Use Cases

### Encoding Quality Validation
```bash
# Long form
python comp-cli.py --mode source-encode \\
                   --source "master.mkv" --encode "x264_output.mkv" \\
                   --crop-preset 2.35:1 --resolution 1080p \\
                   --frames 1500,4500,8500,12500 \\
                   --upload --collection-name "x264 Quality Test"

# Short form equivalent  
python comp-cli.py -m source-encode -s master.mkv -e x264_output.mkv \\
                   -cp 2.35:1 -r 1080p -f 1500,4500,8500,12500 \\
                   -u -col "x264 Quality Test"
```

### Release Comparison
```bash
# Long form
python comp-cli.py --videos netflix.mkv bluray.mkv webdl.mkv \\
                   --names "Netflix" "Blu-ray" "Web-DL" \\
                   --crop-preset streaming --resolution 1080p \\
                   --frames-interval 2000 --frames-count 6 \\
                   --upload --series-name "Attack on Titan" \\
                   --season 1 --episode 1

# Short form equivalent
python comp-cli.py -V netflix.mkv bluray.mkv webdl.mkv \\
                   -n "Netflix" "Blu-ray" "Web-DL" \\
                   -cp streaming -r 1080p -fi 2000 -fc 6 \\
                   -u -ser "Attack on Titan" -sea 1 -epi 1
```
# Source vs multiple encodes with different requirements
python comp-cli.py \
    --videos "source_4k.mkv" "x264_encode.mkv" "x265_encode.mkv" "av1_encode.mkv" \
    --names "4K Source" "x264" "x265" "AV1" \
    --video-crops "0,150,0,150" "none" "none" "none" \
    --video-resolutions "1920x1080" "none" "none" "none" \
    --video-processing-orders "resize-first" "none" "none" "none" \
    --frames 1000,5000,10000,20000 \
    --upload \
    --collection-name "Codec Comparison Test"
```

### Custom Aspect Ratio Handling
```bash
# Handle different aspect ratios with individual processing
python comp-cli.py \
    --videos "movie_235.mkv" "movie_240.mkv" "movie_185.mkv" \
    --names "2.35:1 Version" "2.40:1 Version" "1.85:1 Version" \
    --video-crops "2.35:1" "2.40:1" "1.85:1" \
    --video-resolutions "1920x1080" "1920x1080" "1920x1080" \
    --processing-order crop-first \
    --frames-interval 3000 \
    --frames-count 8
```

### Advanced Processing Order Examples
```bash
# Demonstrate different processing orders
python comp-cli.py \
    --videos "dirty_4k.mkv" "clean_1080p.mkv" \
    --names "Dirty 4K" "Clean 1080p" \
    --video-crops "dirty-lines" "none" \
    --video-resolutions "1920x1080" "none" \
    --video-processing-orders "crop-first" "none" \
    --upload

# Crop-first: Remove dirty lines, THEN resize (preserves clean edges)
# Resize-first: Would resize dirty lines, making them harder to crop
```

## Configuration Files

### Processing Order Explained

The Advanced CLI supports **dynamic processing order** to prevent quality loss:

#### `resize-first` (Default)
```
Input → Resize → Crop → Output
```
**When to use:**
- High-resolution sources that need significant downscaling
- When crop values are calculated for target resolution
- Most common use case

**Example:**
```bash
# 4K source → 1080p → crop letterbox
--video-resolutions "1920x1080" --video-crops "0,138,0,138" --processing-order resize-first
```

#### `crop-first`
```
Input → Crop → Resize → Output
```
**When to use:**
- Removing dirty lines or artifacts before scaling
- When crop values are calculated for source resolution
- Preserving clean edges during scaling

**Example:**
```bash
# Remove dirty lines → then resize
--video-crops "dirty-lines" --video-resolutions "1920x1080" --processing-order crop-first
```

#### Individual Processing Orders
Each video can have its own processing order:

```bash
python comp-cli.py \
    --videos "4k_dirty.mkv" "1080p_clean.mkv" "encode.mkv" \
    --video-crops "dirty-lines" "0,138,0,138" "none" \
    --video-resolutions "1920x1080" "none" "none" \
    --video-processing-orders "crop-first" "crop-first" "none"
```

### Command-Line Options Reference

#### Individual Video Processing
- `--video-crops`: Per-video crop settings (`"preset"`, `"L,T,R,B"`, or `"none"`)
- `--video-resolutions`: Per-video resolution (`"preset"`, `"WxH"`, or `"none"`)
- `--video-processing-orders`: Per-video processing order (`"crop-first"` or `"resize-first"`)

#### Global Settings (Fallbacks)
- `--crop-preset` / `--crop-custom`: Applied to all videos without individual crop
- `--resolution` / `--resolution-custom`: Applied to all videos without individual resolution
- `--processing-order`: Default processing order for all videos

The Advanced CLI supports JSON configuration files for complex setups and batch processing:

```json
{
  "comparison_type": "source_encode",
  "videos": [
    {
      "path": "source.mkv",
      "name": "Source",
      "crop": [0, 138, 0, 138],
      "is_source": true
    },
    {
      "path": "encode.mkv", 
      "name": "x265 Encode",
      "crop": [0, 138, 0, 138],
      "is_source": false
    }
  ],
  "frames": [1000, 5000, 10000, 15000],
  "resize_config": {
    "resize_method": "common",
    "common_resolution": {"width": 1920, "height": 1080}
  },
  "upload_to_slowpics": true,
  "collection_name": "Quality Comparison"
}
```

## Available Presets

### Crop Presets (`--crop-preset`)
- `2.40:1` - Ultra-wide cinema letterbox
- `2.35:1` - Wide cinema letterbox  
- `1.85:1` - Standard cinema letterbox
- `netflix` - Netflix logo removal
- `amazon` - Amazon Prime logo
- `disney` - Disney+ interface
- `hulu` - Hulu interface
- `streaming` - Generic streaming logo
- `dirty-lines` - Remove encoding artifacts
- `pillarbox` - 4:3 content on 16:9
- `overscan` - Overscan correction
- `cinema` - Cinema scope
- `academy` - Academy ratio

### Resolution Presets (`--resolution`)
- `480p` - 854×480 (SD)
- `720p` - 1280×720 (HD Ready)
- `1080p` - 1920×1080 (Full HD) [Recommended]
- `1440p` - 2560×1440 (QHD)
- `4k` - 3840×2160 (Ultra HD)

## Integration Examples

### PowerShell Batch Processing
```powershell
$episodes = Get-ChildItem "*.mkv"
foreach ($episode in $episodes) {
    & python comp-cli.py `
        --videos $episode.FullName "encoded\$($episode.Name)" `
        --mode source-encode `
        --crop-preset 2.35:1 `
        --upload `
        --collection-name "$($episode.BaseName) Quality Check"
}
```

### GitHub Actions CI/CD
```yaml
- name: Quality Check
  run: |
    python comp-cli.py \
      --mode source-encode \
      --source source.mkv \
      --encode encoded.mkv \
      --frames 1000,5000,10000 \
      --output-dir ./results
```

### Bash Scripting
```bash
for video in *.mkv; do
    python comp-cli.py \
        --videos "$video" "encoded/${video}" \
        --crop-preset netflix \
        --upload \
        --collection-name "$(basename "$video" .mkv) Comparison"
done
```

## Error Handling

The Advanced CLI provides comprehensive error handling:

- **File validation**: Checks video file existence
- **Frame range validation**: Ensures frames exist in videos
- **Configuration validation**: Validates JSON config files
- **Graceful fallbacks**: Automatic frame adjustment
- **Detailed logging**: Verbose mode for debugging

## Troubleshooting Common Issues

### Individual Video Processing

#### Mismatched Argument Counts
```
Error: Number of video-crops (3) doesn't match number of videos (2)
```
**Solution**: Ensure argument counts match video count or use global settings:
```bash
# Fix: Match counts
--videos a.mkv b.mkv --video-crops "netflix" "amazon"

# Alternative: Use global setting
--videos a.mkv b.mkv --crop-preset streaming
```

#### Processing Order Issues
```
Warning: Invalid processing order 'invalid-order', using default 'resize-first'
```
**Valid processing orders**: `crop-first`, `resize-first`, `none`

#### Mixed Settings
```bash
# Combine individual and global settings
--videos a.mkv b.mkv c.mkv \
--video-crops "netflix" "none" "amazon" \
--resolution 1080p  # Applied to all videos
```

### Frame Selection Issues
```
Error: Frame 50000 not found in video (max: 25000)
```
**Solution**: Use `--verbose` to check video frame counts first
```bash
python comp-cli.py --videos video.mkv --verbose --frames 1000
```

### Configuration File Problems
```
Error: Invalid JSON in config file
```
**Solutions**:
- Validate JSON syntax: Use online JSON validator
- Check quotes: Use double quotes, not single quotes
- Check commas: No trailing commas in JSON
- Use `--save-config` to generate valid templates

### Upload Issues
```
Error: Upload failed - connection timeout
```
**Solutions**:
- Check internet connection
- Try `--upload-timeout 300` for slower connections
- Use `--no-upload` for local-only processing
- Retry with `--upload-only` later

### Processing Quality Issues

#### Over-cropping
```bash
# Problem: Too much cropped
--video-crops "0,200,0,200"  # Too aggressive

# Solution: Check with smaller values
--video-crops "0,138,0,138"  # Standard letterbox
```

#### Under-cropping
```bash
# Problem: Black bars still visible
--video-crops "0,100,0,100"  # Not enough

# Solution: Use presets or measure manually
--video-crops "2.35:1"  # Use preset
```

#### Quality Loss from Wrong Processing Order
```bash
# Problem: Quality loss from resize-then-crop
--processing-order resize-first

# Solution: For dirty sources, crop first
--processing-order crop-first
```

## Performance Tips

- **Test with fewer frames first**: Use 2-3 frames for initial testing
- **Use appropriate resolution**: Don't upscale unnecessarily
- **Batch similar videos**: Group videos with similar characteristics
- **Save configurations**: Reuse successful setups
- **Monitor resources**: Check available RAM and CPU
- **Use global settings when possible**: Reduces argument complexity
- **Profile with `--verbose`**: Identify bottlenecks

## Getting Help

- `-h` / `--help` - Complete parameter reference
- `-lp` / `--list-presets` - Show all available presets
- `-d` / `--demo` - Check system capabilities and backends
- `-v` / `--verbose` - Detailed processing information
- Sample config: `sample_config.json` included

## Short Command Cheat Sheet

### Most Common Commands
```bash
# Essential shortcuts for daily use
-V    --videos           # Video files
-s    --source           # Source video
-e    --encode           # Encode video
-n    --names            # Display names
-u    --upload           # Upload to slow.pics
-f    --frames           # Frame numbers
-r    --resolution       # Resolution preset
-cp   --crop-preset      # Crop preset
-o    --output-dir       # Output directory
-q    --quiet            # Quiet mode
-v    --verbose          # Verbose mode
```

### Processing Commands
```bash
# Processing control
-cc   --crop-custom      # Custom crop values
-rc   --resolution-custom # Custom resolution
-rm   --resize-method    # Resize method
-po   --processing-order # Processing order
-fi   --frames-interval  # Frame interval
-fc   --frames-count     # Number of frames
-fo   --frames-offset    # Frame offset
```

### Individual Video Processing
```bash
# Per-video settings
-vc   --video-crops      # Individual crops
-vr   --video-resolutions # Individual resolutions
-vpo  --video-processing-orders # Individual processing orders
```

### Upload & Metadata
```bash
# Upload configuration
-col  --collection-name  # Collection name
-ct   --collection-type  # Collection type
-ser  --series-name      # Series name
-sea  --season           # Season number
-epi  --episode          # Episode number
-nb   --no-browser       # No browser opening
```

### Time & Trimming
```bash
# Time control
-ts   --trim-start       # Trim start seconds
-te   --trim-end         # Trim end seconds
-ps   --pad-start        # Pad start seconds
-pe   --pad-end          # Pad end seconds
```

### Configuration & Modes
```bash
# Configuration
-m    --mode             # Comparison mode
-cfg  --config           # Load config file
-scfg --save-config      # Save config file
-uo   --upload-only      # Upload only mode
-sd   --screenshots-dir  # Screenshots directory
-lp   --list-presets     # List presets
-d    --demo             # Demo/system info
```

### Short Choice Values
```bash
# Mode choices
ms    multiple-sources   # Multiple video comparison
se    source-encode      # Source vs encode comparison

# Processing order choices  
cf    crop-first         # Crop then resize
rf    resize-first       # Resize then crop

# Resize method choices
c     common            # Common resolution for all
i     individual        # Individual resolution per video
n     none              # No resizing

# Collection type choices
s     single            # Single episode/movie
ss    season            # Season pack
```

## Quick Reference Examples

```bash
# Ultra-short form with short choices
python comp-cli.py -V a.mkv b.mkv -n "A" "B" -cp 2.35:1 -r 1080p -po cf -u

# Source-encode with short choices
python comp-cli.py -m se -s master.mkv -e encode.mkv -po rf -rm c -ct s -u

# Individual processing with short choices
python comp-cli.py -V a.mkv b.mkv c.mkv \\
                   -vc "netflix" "amazon" "2.35:1" \\
                   -vpo "cf" "rf" "cf" -u

# Professional workflow with mixed choices
python comp-cli.py -m source-encode -s master.mkv -e x264.mkv -cp 2.35:1 \\
                   -r 1080p -f 1000,5000,10000 -po cf -u -col "Quality Test" -v

# Season upload with short choices
python comp-cli.py -V ep1.mkv ep2.mkv -ct ss -ser "Show Name" -sea 1 -rm i
```

**Short Choice Values:**
- **Mode**: `ms` (multiple-sources), `se` (source-encode)
- **Processing Order**: `cf` (crop-first), `rf` (resize-first)  
- **Resize Method**: `c` (common), `i` (individual), `n` (none)
- **Collection Type**: `s` (single), `ss` (season)

The Advanced CLI brings professional-grade video comparison capabilities to the command line with maximum efficiency through comprehensive short command aliases and choice values.
