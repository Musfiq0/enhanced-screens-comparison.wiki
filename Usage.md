# 📋 Usage

Learn how to effectively use Enhanced Screens Comparison for all your video comparison needs.

## 🚀 Quick Start Workflow

### Basic Process
1. **Launch the application** using your preferred method
2. **Choose comparison mode** (Multiple Sources or Source vs Encode)
3. **Add videos** using drag & drop or file browser
4. **Configure settings** for each video (crop, resolution, etc.)
5. **Generate screenshots** and wait for processing
6. **Review results** locally or via automatic upload

## 🎮 Getting Started

### Using the Launcher (Recommended)
```bash
# Double-click or run:
START_HERE.bat

# Choose from the menu:
# 1. 🖼️ Launch GUI Application (Easiest)
# 2. ⌨️ Run Console Version (Power users)
```

### Direct Launch
```bash
# GUI Mode (Visual interface)
python gui_app.py

# CLI Mode (Command line)
python comparev2.py

# CLI Help
python comparev2.py --help
```

## 🖱️ GUI Usage (Recommended for Beginners)

### Main Interface Overview
The GUI provides an intuitive interface with three main tabs:
- **Main Tab**: Video selection and comparison setup
- **Settings Tab**: Global configuration options
- **Upload Tab**: Manage uploads and results

### Adding Videos

#### 🆕 Drag & Drop Method (Easiest)
1. **Drag video files** from Windows Explorer directly into the application
2. **Drop onto the designated area** when it highlights
3. **Configuration dialog opens** automatically for each video
4. **Repeat** for multiple videos

**Supported formats**: MP4, MKV, AVI, MOV, WMV, FLV, WEBM, M4V

#### Classic Method
1. Click **"Add Video"** button
2. **Browse** for your video file
3. **Configure** the video settings in the dialog
4. **Repeat** for additional videos

### Video Configuration Dialog
For each video, configure:

- **Display Name**: How the video appears in comparisons (e.g., "Netflix", "Blu-ray")
- **Crop Preset**: Choose from extensive preset library or custom crop
- **Target Resolution**: Output resolution (480p to 4K)
- **Trim Options**: Start/end time adjustment if needed

### Comparison Modes

#### Multiple Sources
Compare different releases/sources of the same content:
- Multiple video sources (Netflix vs Blu-ray vs Web-DL)
- Same content, different quality/processing
- Ideal for release comparisons

#### Source vs Encode
Compare original vs encoded version:
- Validate encoding quality
- Compare before/after processing
- Perfect for encoder validation

### Processing Options

#### Frame Selection
- **Interval Mode**: Specify number of screenshots and interval
- **Custom Frames**: Choose specific timestamps (frame numbers)
- **Default Fallback**: Uses frames 100, 500, 1000 if custom frames unavailable

#### Settings Tab Configuration
- **File Management**: Auto-clear screenshots before/after generation
- **Upload Options**: Enable slow.pics integration
- **Episode Support**: Single episode vs season pack uploads

### Running the Comparison
1. **Configure all videos** with appropriate settings
2. **Click "Generate Screenshots"** to start processing
3. **Monitor progress** via the progress bar and status updates
4. **Stop anytime** using the "Stop Processing" button if needed

### Results
- **Local storage**: Screenshots saved in organized folders
- **Automatic upload**: (If enabled) Uploaded to slow.pics with proper naming
- **Browser opening**: Results automatically open in your browser
- **Folder access**: Direct access to output directories

## ⌨️ CLI Usage (Power Users)

### Interactive Mode
```bash
python comparev2.py
```

The interactive mode will guide you through:
1. **Comparison mode selection**
2. **Video file selection**
3. **Configuration for each video**
4. **Processing parameters**
5. **Upload options**

### Command Line Options
```bash
# Show help
python comparev2.py --help

# Show available backends
python comparev2.py --demo

# Show version information
python comparev2.py --version
```

### CLI Workflow Example
```bash
# Start interactive mode
python comparev2.py

# Follow the prompts:
[?] Choose comparison mode:
  > Multiple Sources
    Source vs Encode

[?] How many videos to compare? 3

[Video 1] Select file: C:\Videos\source.mkv
[Video 1] Display name: Source
[Video 1] Crop preset: No Crop
[Video 1] Target resolution: 1080p

# ... repeat for each video

[?] Frame selection method:
    Interval
  > Custom frames

[?] Enter frame numbers (comma-separated): 1000,5000,10000

[✓] Processing complete!
[🌐] Uploading to slow.pics...
[✓] Upload complete: https://slow.pics/c/example123
```

## 🔧 Configuration Guide

### Video Settings

#### Crop Presets
Choose from extensive presets:
- **Cinema Formats**: 2.40:1, 2.35:1, 1.85:1 letterbox removal
- **Streaming Services**: Logo removal for Netflix, Amazon, etc.
- **Technical**: Dirty line removal, overscan correction
- **Custom**: Manual crop specification

#### Resolution Options
- **480p**: 854×480 (Legacy/testing)
- **720p**: 1280×720 (Standard HD)
- **1080p**: 1920×1080 (Full HD, recommended)
- **1440p**: 2560×1440 (QHD)
- **4K**: 3840×2160 (Ultra HD)

#### Trim Settings
- **Start Time**: Skip opening credits/intros
- **End Time**: Skip ending credits/outros
- **Duration**: Limit processing to specific segments

### Global Settings

#### File Management
- **Auto-clear before**: Remove old screenshots before generating new ones
- **Auto-clear after**: Remove local screenshots after successful upload
- **Organized folders**: Group screenshots by video source

#### Upload Configuration
- **Enable slow.pics**: Automatic upload to comparison hosting
- **Episode support**: Choose between single episode or season pack mode
- **Collection naming**: Automatic "ShowName S01E01 source vs encode" format
- **Browser opening**: Automatically open results in browser

### Processing Settings

#### Backend Selection
The application automatically chooses the best available backend:
1. **VapourSynth** (Highest quality, if installed)
2. **OpenCV** (Reliable default)
3. **PIL** (Universal fallback)

#### Performance Options
- **Frame interval**: Balance between quality and processing time
- **Resolution scaling**: Optimize for your hardware capabilities
- **Parallel processing**: Automatic optimization based on system resources

## 🐛 Troubleshooting

### Common Issues

#### Video Loading Problems
```bash
# Check supported formats
python comparev2.py --demo

# Verify file integrity
# Try opening the video in a media player first
```

#### Processing Errors
- **Check file permissions**: Ensure videos are accessible
- **Verify disk space**: Screenshots require storage space
- **Try different backend**: Use CLI demo mode to check available backends
- **Reduce resolution**: If processing 4K fails, try 1080p

#### Upload Failures
- **Check internet connection**: Ensure stable connectivity
- **Use retry function**: "Upload Existing" button in GUI
- **Manual upload**: Screenshots are saved locally as backup

#### Performance Issues
- **Close other applications**: Free up system resources
- **Lower target resolution**: Reduce processing load
- **Use interval mode**: Instead of many custom frames
- **Check available RAM**: 8GB+ recommended for 4K processing

### Error Messages

#### "VapourSynth not found"
```bash
# This is normal if VapourSynth isn't installed
# Application automatically falls back to OpenCV
# Install VapourSynth for higher quality processing
```

#### "Could not open video file"
- Verify file path and permissions
- Check if video file is corrupted
- Try copying file to a simpler path (no special characters)

#### "Upload failed"
- Check internet connectivity
- slow.pics might be temporarily unavailable
- Use local screenshots as backup

### Getting Help

#### Debug Information
```bash
# Show system information
python comparev2.py --demo

# Check dependencies
python -c "import cv2, numpy, PIL; print('Core dependencies OK')"
```

#### Support Resources
1. **Check the [FAQ](#common-issues)** above
2. **Review relevant wiki pages** for detailed guidance
3. **Open an issue** on the GitHub repository with:
   - Error messages
   - System information
   - Steps to reproduce

## 💡 Tips and Best Practices

### Workflow Optimization
- **Use meaningful names**: "Netflix 1080p" vs "Local Encode"
- **Consistent settings**: Use same resolution/crop for fair comparisons
- **Strategic frame selection**: Choose scenes with detail, motion, or challenging content
- **Test with small batches**: Start with 2-3 videos before large comparisons

### Quality Guidelines
- **Install VapourSynth**: For professional-quality processing
- **Choose appropriate resolution**: Match or slightly exceed source resolution
- **Use proper crops**: Remove letterboxes for accurate comparisons
- **Select good frames**: Avoid static scenes or fade transitions

### Sharing Results
- **Use descriptive collection names**: Include show name, episode, sources
- **Include context**: Add notes about encoding settings or source types
- **Organize uploads**: Use episode support for season comparisons
- **Backup locally**: Keep local copies before clearing screenshots

## 🎯 Advanced Usage

### Batch Processing
1. **Prepare video files** in organized folders
2. **Use consistent naming** for easy identification
3. **Configure templates** for recurring comparison types
4. **Use CLI mode** for scripting and automation

### Custom Workflows
- **Episode series**: Use episode support for consistent naming
- **Quality testing**: Compare different encoding parameters
- **Source analysis**: Compare different masters or releases
- **Format testing**: Evaluate different video formats

### Integration Options
- **Scripting**: CLI mode supports automation
- **File organization**: Structured output for further processing
- **Upload APIs**: Results compatible with various hosting services
- **Metadata preservation**: Source information maintained in outputs

---

*Master these usage patterns and you'll be creating professional video comparisons in no time!* 🚀
