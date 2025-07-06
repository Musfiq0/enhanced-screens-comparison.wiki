# ⌨️ Console Interface (Interactive CLI)

The Console Interface provides an interactive, user-friendly command-line experience with guided prompts and step-by-step configuration. Perfect for users who prefer the terminal but want assistance through the comparison process.

## 🚀 Console Interface Overview

The Console Interface (`comparev2.py`) offers:
- **Interactive prompts** with guided setup
- **Step-by-step configuration** for all options
- **Full feature access** through menu-driven interface
- **Beginner-friendly** with helpful explanations
- **Same powerful backend** as GUI and Advanced CLI

## 🚀 Launching the Console

### Quick Access Methods
```bash
# Option 1: Use the launcher (Recommended)
START_HERE.bat
# Choose: "2. ⌨️ Run Console Version"

# Option 2: Direct launch (Interactive mode)
python comparev2.py

# Option 3: Information commands
python comparev2.py --help      # Show usage information
python comparev2.py --demo      # Show detected backends
python comparev2.py --version   # Show version information
```

## 🎯 Console Interface Features

### Interactive Setup Process
The console guides you through:

1. **Backend Detection** - Automatically detects VapourSynth and other processing libraries
2. **Mode Selection** - Choose between Multiple Sources or Source vs Encode
3. **Video Selection** - Add videos with guided file path entry
4. **Configuration** - Interactive setup for each video's settings
5. **Processing** - Real-time progress updates and status
6. **Upload Options** - Optional slow.pics upload with collection naming

### Information Commands

#### System Information
```bash
# Check available backends and system capabilities
python comparev2.py --demo
```

**Example Output:**
```
[INFO] Detecting available video processing libraries...
[OK] VapourSynth detected and imported successfully
[OK] awsmfunc detected and imported successfully
[MODE] Using VapourSynth mode (high-quality video processing)

Available processing backends:
✅ VapourSynth - High-quality video processing (Recommended)
✅ OpenCV - Reliable fallback processing
✅ PIL - Basic image processing

System capabilities:
- Video formats: MP4, MKV, AVI, MOV, WMV, FLV, WEBM, M4V
- Processing: Crop, resize, trim, padding
- Upload: slow.pics integration
```

#### Version Information
```bash
# Show version and basic usage
python comparev2.py --version
```

#### Help Information
```bash
# Show complete usage information
python comparev2.py --help
```

## 🎮 Interactive Workflow

### Step-by-Step Process

#### 1. Launch and Mode Selection
```
[🎬] Enhanced Screenshot Comparison Tool - Console Mode
[INFO] Using VapourSynth processing backend

Choose comparison mode:
1. Multiple Sources (compare different releases)
2. Source vs Encode (compare original vs encoded)

Enter your choice (1-2): 1
```

#### 2. Video Selection
```
[📁] Multiple Sources Mode Selected

Enter video file path (or 'q' to finish): C:\Videos\netflix.mkv
[✅] Video added: netflix.mkv

Enter video file path (or 'q' to finish): C:\Videos\bluray.mkv  
[✅] Video added: bluray.mkv

Enter video file path (or 'q' to finish): q
[INFO] 2 videos added for comparison
```

#### 3. Video Configuration
```
[⚙️] Configuring video 1/2: netflix.mkv

Display name for this video [netflix]: Netflix
Available crop presets:
1. No crop
2. 2.35:1 letterbox
3. 1.85:1 letterbox
4. Streaming platform logos
5. Custom crop

Select crop preset (1-5): 4
Target resolution:
1. Keep original
2. 1080p
3. 720p
4. Custom

Select resolution (1-4): 2
```

#### 4. Frame Selection
```
[🎯] Frame Selection Options

1. Interval-based (automatically select frames at intervals)
2. Custom frames (specify exact frame numbers)

Choose method (1-2): 1

Interval in seconds [300]: 300
Number of screenshots [10]: 10

[INFO] Will capture frames every 300 seconds, total: 10 screenshots
```

#### 5. Processing
```
[🔄] Starting screenshot generation...

Processing netflix.mkv:
[🔄] Applying crop preset: Streaming platform logos
[🔄] Resizing to 1920x1080
[🔄] Extracting frame 5000 (1/10) - 10.0%
[🔄] Extracting frame 10000 (2/10) - 20.0%
...
[✅] netflix.mkv complete

Processing bluray.mkv:
[🔄] Processing frame 5000 (1/10) - 10.0%
...
[✅] All videos processed successfully

[📊] Screenshot generation complete:
[✅] Successfully generated: 20/20 screenshots
[📁] Saved to: C:\Projects\Screenshots\
```

#### 6. Upload Options
```
[🌐] Upload Options

Would you like to upload to slow.pics? (y/n): y
Collection name: Netflix vs Blu-ray S01E01
Episode type:
1. Single episode
2. Season pack

Choose type (1-2): 1

[🔄] Uploading screenshots to slow.pics...
[✅] Upload successful!
[🌐] Collection URL: https://slow.pics/c/abc123
[INFO] Opening in browser...
```

## 🎛️ Available Features

### Processing Options
- **Crop Presets**: Extensive library for common scenarios
- **Custom Crop**: Precise coordinate control
- **Resolution Presets**: 480p to 4K options
- **Custom Resolution**: Specific width x height
- **Trim Support**: Start/end time adjustment
- **Padding**: Add frames before/after trim points

### Upload Integration
- **slow.pics Upload**: Direct integration with automatic naming
- **Collection Management**: Organized upload with proper titles
- **Episode Support**: Single episode or season pack options
- **Browser Integration**: Automatic opening of results

### Error Handling
- **File Validation**: Checks for valid video formats
- **Path Verification**: Ensures files exist and are accessible
- **Processing Validation**: Catches and reports processing errors
- **Upload Retry**: Handles network issues gracefully

## 🔧 Advanced Usage Tips

### Batch Processing
While the console is interactive, you can streamline repetitive tasks:
- **Prepare file paths** in advance
- **Use consistent naming** for easier organization
- **Group similar videos** for batch configuration

### Quality Settings
- **Use VapourSynth** when available for best quality
- **Choose appropriate resolution** based on source material
- **Apply crop presets** for consistent results

### Upload Strategy
- **Use descriptive collection names** for easy identification
- **Group related comparisons** in single uploads
- **Include episode/season information** for organization

## 🆚 Console vs Other Interfaces

### Console Interface Advantages
- **Guided process** with helpful prompts
- **No GUI required** - works over SSH/remote
- **Full feature access** without complexity
- **Great for learning** the tool's capabilities

### When to Use Console vs Others
- **Console**: Learning the tool, guided setup, remote access
- **GUI**: Visual interface preference, drag & drop workflow
- **Advanced CLI**: Automation, scripting, batch processing

## 🐛 Troubleshooting Console Issues

### Common Problems

#### Video Loading Errors
```bash
# Test video accessibility
python comparev2.py --demo
# Check if file path is correct and accessible
```

#### Processing Errors
```bash
# Verify VapourSynth installation
python -c "import vapoursynth; print('VapourSynth available')"
# Console automatically falls back to OpenCV if needed
```

#### Upload Failures
```bash
# Test network connectivity
python -c "import requests; print(requests.get('https://slow.pics').status_code)"
# Use retry option or upload manually later
```

### Performance Tips
- **Close other applications** during processing
- **Use SSD storage** for faster I/O
- **Ensure adequate RAM** for large videos
- **Install VapourSynth** for best performance

The Console Interface provides the perfect balance between ease of use and powerful functionality, making it ideal for users who want full control without the complexity of command-line arguments.


                       --frames 1000,5000,10000,15000

# Interval-based frame selection
python comp-cli.py --videos *.mkv \
                       --frames-interval 2000 \
                       --frames-count 10 \
                       --frames-offset 500

# Video trimming and processing
python comp-cli.py --videos source.mkv encode.mkv \
                       --trim-start 120 --trim-end 60 \
                       --pad-start 5 --pad-end 5 \
                       --upload --collection-name "Movie Comparison"
```

### Upload and Output Options

#### Short Form (Efficient)
```bash
# Automatic upload with metadata
python comp-cli.py -V episode.mkv encode.mkv \
                   -u \
                   -ser "Attack on Titan" \
                   -sea 1 -epi 5 \
                   -ct single

# Custom output directory
python comp-cli.py -V *.mkv \
                   -o D:\Comparisons\MyProject \
                   -nb

# Upload existing screenshots
python comp-cli.py -uo \
                   -sd ./Screenshots/comparison_20250706_143022/ \
                   -col "Existing Comparison"
```

#### Long Form (Explicit)
```bash
# Automatic upload with metadata
python comp-cli.py --videos episode.mkv encode.mkv \
                       --upload \
                       --series-name "Attack on Titan" \
                       --season 1 --episode 5 \
                       --collection-type single

# Custom output directory
python comp-cli.py --videos *.mkv \
                       --output-dir D:\Comparisons\MyProject \
                       --no-browser

# Upload existing screenshots
python comp-cli.py --upload-only \
                       --screenshots-dir ./Screenshots/comparison_20250706_143022/ \
                       --collection-name "Existing Comparison"
```

### Configuration and Batch Processing

#### Short Form (Efficient)
```bash
# Save configuration for reuse
python comp-cli.py -V *.mkv \
                   -cp netflix \
                   -r 1080p \
                   -scfg my_comparison.json

# Load from configuration file
python comp-cli.py -cfg my_comparison.json

# List available presets
python comp-cli.py -lp

# Check system capabilities
python comp-cli.py -d
```

#### Long Form (Explicit)
```bash
# Save configuration for reuse
python comp-cli.py --videos *.mkv \
                       --crop-preset netflix \
                       --resolution 1080p \
                       --save-config my_comparison.json

# Load from configuration file
python comp-cli.py --config my_comparison.json

# List available presets
python comp-cli.py --list-presets

# Check system capabilities
python comp-cli.py --demo
```

## 🔧 Command Line Options

### Short Command Quick Reference

| Feature | Short | Long | Short Choices | Long Choices |
|---------|-------|------|---------------|--------------|
| Videos | `-V` | `--videos` | | |
| Mode | `-m` | `--mode` | `ms`, `se` | `multiple-sources`, `source-encode` |
| Source/Encode | `-s` / `-e` | `--source` / `--encode` | | |
| Names | `-n` | `--names` | | |
| Crop | `-cp` / `-cc` | `--crop-preset` / `--crop-custom` | | |
| Resolution | `-r` / `-rc` | `--resolution` / `--resolution-custom` | | |
| Resize Method | `-rm` | `--resize-method` | `c`, `i`, `n` | `common`, `individual`, `none` |
| Processing Order | `-po` | `--processing-order` | `cf`, `rf` | `crop-first`, `resize-first` |
| Frames | `-f` / `-fi` / `-fc` / `-fo` | `--frames` / `--frames-interval` / `--frames-count` / `--frames-offset` | | |
| Upload | `-u` / `-col` / `-ct` | `--upload` / `--collection-name` / `--collection-type` | `s`, `ss` | `single`, `season` |
| Output | `-o` / `-q` / `-v` | `--output-dir` / `--quiet` / `--verbose` | | |
| Config | `-cfg` / `-scfg` | `--config` / `--save-config` | | |
| Info | `-h` / `-lp` / `-d` | `--help` / `--list-presets` / `--demo` | | |

### Advanced CLI Complete Reference

#### Information Commands
```bash
# Show comprehensive help with examples
python comp-cli.py -h                    # Short form
python comp-cli.py --help               # Long form

# List all available crop and resolution presets
python comp-cli.py -lp                   # Short form
python comp-cli.py --list-presets       # Long form

# Display system capabilities and available backends
python comp-cli.py -d                    # Short form
python comp-cli.py --demo               # Long form
```

#### Video Input Options
```bash
# Multiple videos mode
-V PATH1 PATH2 PATH3...          # Short: Video file paths
--videos PATH1 PATH2 PATH3...    # Long: Video file paths
-n NAME1 NAME2 NAME3...          # Short: Display names (optional)
--names NAME1 NAME2 NAME3...     # Long: Display names (optional)

# Source vs encode mode
-m source-encode                 # Short: Enable source-encode comparison
--mode source-encode             # Long: Enable source-encode comparison
-s PATH                          # Short: Source video file
--source PATH                    # Long: Source video file
-e PATH                          # Short: Encoded video file
--encode PATH                    # Long: Encoded video file
```

#### Processing Configuration
```bash
# Crop options (choose one)
-cp PRESET                       # Short: Use predefined crop (2.40:1, netflix, etc.)
--crop-preset PRESET            # Long: Use predefined crop (2.40:1, netflix, etc.)
-cc L,T,R,B                      # Short: Custom crop: left,top,right,bottom pixels
--crop-custom L,T,R,B           # Long: Custom crop: left,top,right,bottom pixels

# Resolution options (choose one)
-r PRESET                        # Short: Use preset (480p, 720p, 1080p, 1440p, 4k)
--resolution PRESET             # Long: Use preset (480p, 720p, 1080p, 1440p, 4k)
-rc WxH                          # Short: Custom resolution (e.g., 1920x1080)
--resolution-custom WxH         # Long: Custom resolution (e.g., 1920x1080)
-rm METHOD                       # Short: Resize method: c/i/n (common/individual/none)
--resize-method METHOD          # Long: Resize method: common, individual, none

# Frame selection (choose one)
-f F1,F2,F3...                   # Short: Specific frame numbers
--frames F1,F2,F3...            # Long: Specific frame numbers
-fi N                            # Short: Automatic interval-based selection
--frames-interval N             # Long: Automatic interval-based selection
-fc N                            # Short: Number of frames (default: 5)
--frames-count N                # Long: Number of frames (default: 5)
-fo N                            # Short: Starting frame offset (default: 100)
--frames-offset N               # Long: Starting frame offset (default: 100)
```

#### Video Processing
```bash
# Trimming options
-ts SECONDS                      # Short: Trim from start (default: 0)
--trim-start SECONDS            # Long: Trim from start (default: 0)
-te SECONDS                      # Short: Trim from end (default: 0)
--trim-end SECONDS              # Long: Trim from end (default: 0)
-ps SECONDS                      # Short: Pad at start (default: 0)
--pad-start SECONDS             # Long: Pad at start (default: 0)
-pe SECONDS                      # Short: Pad at end (default: 0)
--pad-end SECONDS               # Long: Pad at end (default: 0)
```

#### Upload and Output
```bash
# Upload options
-u                               # Short: Enable slow.pics upload
--upload                        # Long: Enable slow.pics upload
-col NAME                        # Short: Custom collection name
--collection-name NAME          # Long: Custom collection name
-ct TYPE                         # Short: s/ss (single/season)
--collection-type TYPE          # Long: single or season
-ser NAME                        # Short: Auto-generate collection name
--series-name NAME              # Long: Auto-generate collection name
-sea N                           # Short: Season number for auto-naming
--season N                      # Long: Season number for auto-naming
-epi N                           # Short: Episode number for auto-naming
--episode N                     # Long: Episode number for auto-naming
-nb                              # Short: Don't open browser after upload
--no-browser                    # Long: Don't open browser after upload

# Output options
-o PATH                          # Short: Custom output directory
--output-dir PATH               # Long: Custom output directory
-sd PATH                         # Short: For upload-only mode
--screenshots-dir PATH          # Long: For upload-only mode
-q                               # Short: Minimal output
--quiet                         # Long: Minimal output
-v                               # Short: Detailed output
--verbose                       # Long: Detailed output
```

#### Configuration Management
```bash
# Configuration files
-cfg PATH                        # Short: Load settings from JSON file
--config PATH                   # Long: Load settings from JSON file
-scfg PATH                       # Short: Save current settings to JSON file
--save-config PATH              # Long: Save current settings to JSON file

# Special modes
-uo                              # Short: Upload existing screenshots only
--upload-only                   # Long: Upload existing screenshots only
```

### Interactive CLI Reference (comparev2.py)

#### Information Commands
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

### Complete Preset Library

#### Crop Presets (`--crop-preset`)
```bash
none            # No crop applied
2.40:1          # Ultra-wide cinema (0,138,0,138)
2.35:1          # Wide cinema (0,125,0,125)  
1.85:1          # Standard cinema (0,68,0,68)
netflix         # Netflix logo removal (0,0,0,110)
amazon          # Amazon Prime logo (0,0,0,90)
disney          # Disney+ interface (0,50,0,120)
hulu            # Hulu interface (0,40,0,100)
dirty-lines     # Remove encoding artifacts (0,2,0,2)
pillarbox       # 4:3 content on 16:9 (240,0,240,0)
overscan        # Overscan correction (10,10,10,10)
streaming       # Generic streaming logo (0,0,0,80)
cinema          # Cinema scope (0,150,0,150)
academy         # Academy ratio (0,100,0,100)
```

#### Resolution Presets (`--resolution`)
```bash
480p            # 854×480 (SD)
720p            # 1280×720 (HD Ready)
1080p           # 1920×1080 (Full HD) [Recommended]
1440p           # 2560×1440 (QHD)
4k              # 3840×2160 (Ultra HD)
```

### Professional Workflow Examples

#### Release Comparison Workflow
```bash
# Compare multiple releases with professional settings
python comp-cli.py \
    --videos "Netflix.S01E01.mkv" "BluRay.S01E01.mkv" "WebDL.S01E01.mkv" \
    --names "Netflix" "Blu-ray" "Web-DL" \
    --crop-preset 2.40:1 \
    --resolution 1080p \
    --frames 1500,4000,8000,12000,16000 \
    --upload \
    --series-name "Attack on Titan" \
    --season 1 --episode 1 \
    --verbose
```

#### Encoding Validation Workflow
```bash
# Validate encode quality against source
python comp-cli.py \
    --mode source-encode \
    --source "original.mkv" \
    --encode "x264_encode.mkv" \
    --crop-custom 0,138,0,138 \
    --resolution 1080p \
    --frames-interval 3000 \
    --frames-count 8 \
    --trim-start 300 \
    --upload \
    --collection-name "X264 Quality Test" \
    --output-dir "./quality_tests/"
```

#### Batch Processing with Configuration
```bash
# Step 1: Create reusable configuration
python comp-cli.py \
    --videos dummy1.mkv dummy2.mkv \
    --crop-preset netflix \
    --resolution 1080p \
    --frames-interval 2500 \
    --frames-count 6 \
    --save-config series_template.json

# Step 2: Process multiple episodes
for episode in S01E*.mkv; do
    python comp-cli.py \
        --config series_template.json \
        --videos "$episode" "encoded_$episode" \
        --names "Original" "Encoded" \
        --upload \
        --collection-name "Episode $(basename $episode .mkv) Comparison"
done
```

#### Streaming Service Analysis
```bash
# Compare streaming services with specific optimizations
python comp-cli.py \
    --videos netflix.mkv amazon.mkv disney.mkv hulu.mkv \
    --names "Netflix" "Amazon Prime" "Disney+" "Hulu" \
    --crop-preset streaming \
    --resolution 1080p \
    --frames 2000,6000,10000,14000,18000,22000 \
    --resize-method individual \
    --upload \
    --collection-name "Streaming Service Quality Comparison" \
    --collection-type season
```

### Advanced Frame Selection Strategies

#### Precise Scene Selection
```bash
# Target specific scenes for analysis
python comp-cli.py \
    --videos source.mkv encode.mkv \
    --frames 1450,2890,5670,8920,12340,16780 \
    --names "Source" "H.264 Encode"
# Frames chosen for: intro, action, dialogue, dark scene, bright scene, credits
```

#### Interval-Based Comprehensive Analysis
```bash
# Systematic sampling across entire video
python comp-cli.py \
    --videos original.mkv compressed.mkv \
    --frames-interval 1800 \
    --frames-count 15 \
    --frames-offset 600 \
    --names "Original" "Compressed"
# Results in frames: 600, 2400, 4200, 6000, 7800, ... (every 30 seconds at 30fps)
```

#### Quality-Focused Selection
```bash
# Focus on challenging content for encoders
python comp-cli.py \
    --videos source.mkv av1_encode.mkv x265_encode.mkv \
    --frames 3450,7890,12340,18760,24580 \
    --names "Source" "AV1" "x265" \
    --crop-preset 2.35:1
# Hand-picked frames with high detail, motion, gradients, dark scenes
```

### Configuration File Management

#### Sample Configuration File (comparison_config.json)
```json
{
  "comparison_type": "multiple_sources",
  "videos": [
    {
      "path": "netflix.mkv",
      "name": "Netflix",
      "trim_start": 0,
      "trim_end": 0,
      "crop": [0, 0, 0, 110],
      "is_source": true
    },
    {
      "path": "bluray.mkv", 
      "name": "Blu-ray",
      "trim_start": 0,
      "trim_end": 0,
      "crop": [0, 138, 0, 138],
      "is_source": true
    }
  ],
  "frames": [1000, 5000, 10000, 15000],
  "resize_config": {
    "resize_method": "common",
    "common_resolution": {"width": 1920, "height": 1080}
  },
  "upload_to_slowpics": true,
  "collection_name": "Netflix vs Blu-ray Comparison",
  "collection_type": "single"
}
```

#### Using Configuration Files
```bash
# Load and execute configuration
python comp-cli.py --config comparison_config.json

# Override specific settings
python comp-cli.py --config comparison_config.json \
                       --frames 2000,6000,12000 \
                       --collection-name "Modified Comparison"

# Save current settings for reuse
python comp-cli.py --videos *.mkv \
                       --crop-preset 2.40:1 \
                       --save-config my_workflow.json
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

### Advanced CLI Complete Command Reference
```bash
# Basic usage patterns
python comp-cli.py --videos FILE1 FILE2 [OPTIONS]
python comp-cli.py --mode source-encode --source FILE --encode FILE [OPTIONS]
python comp-cli.py --config CONFIG.json [OVERRIDES]
python comp-cli.py --upload-only --screenshots-dir PATH [OPTIONS]

# Information commands
python comp-cli.py --help              # Show complete help
python comp-cli.py --list-presets     # List all presets
python comp-cli.py --demo             # Show system capabilities

# Complete parameter list
--videos PATH [PATH ...]               # Input video files
--source PATH                          # Source video (source-encode mode)
--encode PATH                          # Encode video (source-encode mode) 
--names NAME [NAME ...]               # Display names for videos
--mode {multiple-sources,source-encode} # Comparison mode
--crop-preset PRESET                  # Predefined crop preset
--crop-custom L,T,R,B                 # Custom crop (left,top,right,bottom)
--resolution PRESET                   # Resolution preset
--resolution-custom WxH               # Custom resolution
--resize-method {common,individual,none} # Resize method
--frames FRAME1,FRAME2,...            # Specific frame numbers
--frames-interval N                   # Frame interval
--frames-count N                      # Number of frames (default: 5)
--frames-offset N                     # Starting frame (default: 100)
--trim-start SECONDS                  # Trim start (default: 0)
--trim-end SECONDS                    # Trim end (default: 0)
--pad-start SECONDS                   # Pad start (default: 0)
--pad-end SECONDS                     # Pad end (default: 0)
--upload                              # Enable slow.pics upload
--collection-name NAME                # Upload collection name
--collection-type {single,season}     # Collection type
--series-name NAME                    # Series name for auto-naming
--season N                            # Season number
--episode N                           # Episode number
--output-dir PATH                     # Output directory
--screenshots-dir PATH                # Screenshots directory (upload-only)
--no-browser                          # Don't open browser
--quiet                               # Minimal output
--verbose                             # Detailed output
--config PATH                         # Load configuration file
--save-config PATH                    # Save configuration file
--upload-only                         # Upload existing screenshots
```

### Interactive CLI Quick Commands (comparev2.py)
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
# Windows
set SCREENSHOTS_DIR=D:\MyComparisons
set DEBUG=1
python comp-cli.py --videos *.mkv

# PowerShell
$env:SCREENSHOTS_DIR = "D:\MyComparisons"
$env:DEBUG = "1"
python comp-cli.py --videos *.mkv

# Linux/Mac
export SCREENSHOTS_DIR="/home/user/comparisons"
export DEBUG=1
python comp-cli.py --videos *.mkv
```

## 🚀 Automation and Scripting

### PowerShell Automation
```powershell
# PowerShell batch processing script
$videos = Get-ChildItem "C:\Videos\Season1\" -Filter "*.mkv"
$outputBase = "C:\Comparisons\Season1"

foreach ($video in $videos) {
    $episodeName = $video.BaseName
    $outputDir = Join-Path $outputBase $episodeName
    
    Write-Host "Processing $episodeName..."
    
    & python comp-cli.py `
        --videos $video.FullName "encoded\$($video.Name)" `
        --names "Original" "Encoded" `
        --mode source-encode `
        --crop-preset 2.35:1 `
        --resolution 1080p `
        --frames-interval 2000 `
        --frames-count 8 `
        --output-dir $outputDir `
        --upload `
        --series-name "My Series" `
        --season 1 `
        --episode ($videos.IndexOf($video) + 1)
}
```

### Batch File Workflows
```batch
@echo off
REM Automated encoding validation workflow

echo Starting batch comparison workflow...

REM Set base paths
set SOURCE_DIR=C:\Videos\Sources
set ENCODE_DIR=C:\Videos\Encodes
set OUTPUT_DIR=C:\Comparisons\%date:~-4,4%%date:~-10,2%%date:~-7,2%

REM Create output directory
mkdir "%OUTPUT_DIR%" 2>nul

REM Process each video pair
for %%f in ("%SOURCE_DIR%\*.mkv") do (
    echo Processing %%~nf...
    
    python comp-cli.py ^
        --mode source-encode ^
        --source "%%f" ^
        --encode "%ENCODE_DIR%\%%~nf.mkv" ^
        --crop-preset 2.40:1 ^
        --resolution 1080p ^
        --frames-interval 3000 ^
        --frames-count 6 ^
        --output-dir "%OUTPUT_DIR%\%%~nf" ^
        --upload ^
        --collection-name "%%~nf Quality Test" ^
        --verbose
        
    if errorlevel 1 (
        echo ERROR: Failed to process %%~nf
    ) else (
        echo SUCCESS: %%~nf processed successfully
    )
)

echo Batch processing complete!
pause
```

### CI/CD Integration
```yaml
# GitHub Actions example for automated quality checking
name: Video Quality Check
on:
  push:
    paths: ['videos/encoded/*.mkv']

jobs:
  quality-check:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
          
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          
      - name: Run quality comparison
        run: |
          python comp-cli.py \
            --mode source-encode \
            --source videos/source/episode.mkv \
            --encode videos/encoded/episode.mkv \
            --frames 1000,5000,10000 \
            --output-dir ./quality-check-results \
            --save-config quality-check.json
            
      - name: Upload results
        uses: actions/upload-artifact@v3
        with:
          name: quality-check-results
          path: ./quality-check-results/
```

### Environment Variables
```bash
# Customize default behavior with environment variables
export SCREENSHOTS_DIR="D:\MyComparisons"
export COMPARISON_DEFAULT_CROP="2.40:1"
export COMPARISON_DEFAULT_RESOLUTION="1080p"
export COMPARISON_UPLOAD_AUTO="true"

# Use in scripts
python comp-cli.py --videos *.mkv --crop-preset $COMPARISON_DEFAULT_CROP
```

## 📊 Advanced Processing Output

### Verbose Mode Information
```bash
$ python comp-cli.py --videos source.mkv encode.mkv --verbose

[🔧] Verbose mode enabled
[🔧] Configuration: {
  "comparison_type": "multiple_sources",
  "videos": [
    {"path": "source.mkv", "name": "source", "crop": null},
    {"path": "encode.mkv", "name": "encode", "crop": null}
  ],
  "frames": [100, 500, 1000, 5000, 10000],
  "resize_config": {"resize_method": "none"}
}

[🎬] Starting Multiple Sources processing...
[INFO] Using VapourSynth for high-quality processing
[📹] Video 1: source.mkv (1920x1080, 23.976 fps, 25000 frames)
[📹] Video 2: encode.mkv (1920x1080, 23.976 fps, 25000 frames)

[🔄] Processing frame 100 (1/5) - 20.0%
[🔄] Frame 100: source.mkv -> crop: none, resize: none
[🔄] Frame 100: encode.mkv -> crop: none, resize: none
[✅] Frame 100 complete

[🔄] Processing frame 500 (2/5) - 40.0%
[🔄] Frame 500: source.mkv -> crop: none, resize: none  
[🔄] Frame 500: encode.mkv -> crop: none, resize: none
[✅] Frame 500 complete

...

[📊] Screenshot generation complete:
[✅] Successfully generated: 10/10
[📁] Output directory: C:\Screenshots\comparison_20250706_143022\
[🌐] Upload URL: https://slow.pics/c/abc123def
[✅] All operations completed successfully!
```

### Error Handling Examples
```bash
# Missing video file
$ python comp-cli.py --videos missing.mkv existing.mkv
[❌] Video not found: missing.mkv

# Invalid crop format  
$ python comp-cli.py --videos test.mkv --crop-custom "invalid"
[❌] Invalid crop format: Crop values must be 4 integers: left,top,right,bottom

# Invalid resolution
$ python comp-cli.py --videos test.mkv --resolution-custom "invalid"
[❌] Invalid resolution format: Resolution must be in WIDTHxHEIGHT format

# Frame out of range (with recovery)
[⚠️] Warning: Frame 25000 not found in video (max: 20000)
[🔄] Auto-adjusting to frame 20000
[✅] Processing continues with adjusted frames
```

## 💡 CLI Tips and Best Practices

### Workflow Efficiency
- **Use meaningful display names**: Makes results easier to interpret
- **Consistent frame selection**: Use same frames for series comparisons
- **Batch similar videos**: Group videos with similar characteristics
- **Save successful configurations**: Document working setups with `--save-config`
- **Test with fewer frames first**: Use 2-3 frames before large batches
- **Use configuration files**: Store complex setups for reuse

### Performance Optimization
- **Start with fewer frames**: Test with 2-3 frames before large batches
- **Use appropriate resolution**: Don't upscale unnecessarily  
- **Monitor system resources**: Check available RAM and CPU
- **Close other applications**: Free up resources for processing
- **Use VapourSynth**: Install for professional-quality results
- **Batch processing**: Process multiple comparisons in sequence

### Quality Guidelines
- **Choose representative frames**: Select scenes with detail and motion
- **Use proper crops**: Remove letterboxes and logos for fair comparison
- **Match source quality**: Don't exceed source resolution
- **Install VapourSynth**: For professional-quality results
- **Validate frame ranges**: Ensure frames exist in all videos
- **Use consistent settings**: Maintain same crop/resolution across series

### Advanced CLI Specific Tips
- **Use `--verbose` for debugging**: Get detailed processing information
- **Save configurations**: Use `--save-config` for complex setups
- **Test with `--list-presets`**: Review available options before processing
- **Combine with `--quiet`**: For automated/scripted workflows
- **Use `--demo` first**: Check system capabilities before processing
- **Configuration files**: JSON configs enable complex automation

### Troubleshooting Strategy
1. **Start with `--demo`**: Check backend availability
2. **Test with simple setup**: Use 2 videos, no crops, 1080p
3. **Add complexity gradually**: Introduce crops, custom frames, etc.
4. **Check error messages**: CLI provides detailed diagnostic information
5. **Use `--verbose` mode**: Get detailed processing information
6. **Verify file paths**: Ensure all videos exist and are accessible
7. **Check frame ranges**: Verify frames exist in all videos
8. **Use fallback options**: GUI upload retry for failed CLI uploads

### Common Error Solutions
```bash
# File not found errors
ls -la *.mkv                    # Verify files exist
python comp-cli.py --demo   # Check system setup

# Frame range errors  
ffprobe -v quiet -show_entries format=duration video.mkv
# Calculate max frames before processing

# Memory issues
python comp-cli.py --videos *.mkv --resolution 720p --frames-count 3
# Reduce resolution and frame count

# Upload failures
python comp-cli.py --upload-only --screenshots-dir ./Screenshots/folder/
# Retry upload separately
```

---

*The Advanced CLI provides maximum power and flexibility for professional video comparison workflows!* ⚡
