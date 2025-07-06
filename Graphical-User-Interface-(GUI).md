# 🖱️ Graphical User Interface (GUI)

The GUI provides an intuitive, point-and-click interface for creating video comparisons without any command-line knowledge required.

## 🚀 Launching the GUI

### Quick Launch Options
```bash
# Option 1: Use the launcher (Recommended)
START_HERE.bat
# Choose: "1. 🖼️ Launch GUI Application"

# Option 2: Direct launch
python gui_app.py

# Option 3: Alternative launcher
run_gui.bat
```

## 🖼️ Interface Overview

### Main Window Layout
The GUI is organized into three primary tabs:
- **📋 Main Tab**: Core comparison setup and video management
- **⚙️ Settings Tab**: Global configuration and preferences
- **🌐 Upload Tab**: Upload management and results

### Window Features
- **Scrollable interface**: Works on any screen size
- **Resizable elements**: Adapt to your preferred window size
- **Progress tracking**: Real-time status updates
- **Responsive design**: Smooth interaction without freezing

## 📋 Main Tab - Core Functionality

### Comparison Mode Selection

#### Multiple Sources Mode
**Use when**: Comparing different releases of the same content
```
Example: Netflix vs Blu-ray vs Web-DL release comparison
```
- Select multiple video sources
- Each represents a different release/version
- Perfect for quality comparisons between providers

#### Source vs Encode Mode
**Use when**: Validating encoding quality against original
```
Example: Original source vs your custom encode
```
- Compare original vs processed version
- Ideal for encoder quality validation
- Typically 2 videos: source and encode

### 🆕 Video Management - Drag & Drop Interface

#### Adding Videos with Drag & Drop
1. **Drag video files** from Windows Explorer
2. **Drop onto the highlighted area** when it appears
3. **Configuration dialog opens** automatically
4. **Repeat** for additional videos

**Visual Feedback**:
- Drop zone becomes **highlighted** during drag operations
- **Clear instructions** show supported formats
- **Progress indicator** shows current video count
- **Encouraging messages** prompt for more videos

#### Supported File Formats
- **MP4** - Most common format
- **MKV** - High-quality container
- **AVI** - Legacy format support
- **MOV** - QuickTime format
- **WMV** - Windows Media format
- **FLV** - Flash video format
- **WEBM** - Web-optimized format
- **M4V** - iTunes/Apple format

#### Auto-Configuration Features
- **Smart file detection**: Validates formats automatically
- **Helpful error messages**: Clear guidance for unsupported files
- **Multiple file handling**: Process several videos at once
- **Individual configuration**: Each video gets its own settings dialog

### Classic Video Addition
For users who prefer traditional file browsing:

1. **Click "Add Video" button**
2. **Browse** using the file dialog
3. **Select video file**
4. **Configure** in the settings dialog

### Video Configuration Dialog

#### Essential Settings
- **Display Name**: How the video appears in comparisons
  ```
  Examples: "Netflix 1080p", "Blu-ray Source", "My Encode"
  ```
- **Target Resolution**: Output screenshot resolution
- **Crop Settings**: Remove unwanted areas
- **Trim Options**: Skip intro/outro sections

#### Display Name Best Practices
- **Be descriptive**: "Netflix HDR" vs "File1"
- **Include quality info**: "Blu-ray 1080p" vs "Web-DL 720p"
- **Use source info**: "Amazon Prime" vs "Local Rip"
- **Keep it concise**: Avoid overly long names

### Video List Management
- **View all added videos** in an organized list
- **Edit configurations** by double-clicking entries
- **Remove videos** with the delete button
- **Reorder videos** if needed for comparison layout

## 🎛️ Processing Controls

### Screenshot Generation
1. **Configure all videos** with appropriate settings
2. **Review settings** in the video list
3. **Click "Generate Screenshots"** to begin processing
4. **Monitor progress** via the progress bar

### Progress Monitoring
- **Overall progress bar**: Shows completion percentage
- **Current operation**: Displays what's being processed
- **Frame counter**: Shows current frame being processed
- **Estimated time**: Approximate time remaining

### Stop Processing
- **Emergency stop**: Click "Stop Processing" anytime
- **Safe termination**: Cleanly stops without corruption
- **Partial results**: Already processed screenshots are preserved
- **Resume capability**: Can restart from where you left off

### Real-Time Updates
The interface provides constant feedback:
```
[🔄] Processing frame 5000 (1/10) - 10.0%
[🔄] Processing source.mkv - Cropping and resizing...
[📊] Screenshot generation complete: 18/20 successful
```

## ⚙️ Settings Tab - Global Configuration

### File Management Options

#### Auto-Clear Settings
- **Clear before generation**: Remove old screenshots before starting
  - Prevents mixing results from different comparisons
  - Keeps output folder clean and organized
  - Recommended for most users

- **Clear after upload**: Remove local files after successful upload
  - Saves disk space
  - Keeps only cloud-hosted results
  - Good for users with limited storage

#### Folder Organization
- **Structured output**: Screenshots organized by video source
- **Timestamp folders**: Grouped by generation time
- **Easy navigation**: Clear folder hierarchy for manual access

### Frame Selection Settings

#### Interval Mode
- **Number of screenshots**: How many comparison points
- **Interval spacing**: Time between screenshots
- **Auto-calculation**: Evenly distributed across video duration

#### Custom Frames Mode
- **Specific timestamps**: Exact frame numbers for comparison
- **Comma-separated**: Enter as "1000,5000,10000"
- **Frame validation**: Checks if frames exist in all videos
- **Fallback handling**: Uses default frames if custom ones fail

#### Default Frame Fallback
When custom frames aren't available:
- **Frame 100**: Early scene sample
- **Frame 500**: Early-middle sample
- **Frame 1000**: Middle sample
- Automatically adjusts for shorter videos

### Processing Preferences

#### Quality Settings
- **Backend preference**: VapourSynth > OpenCV > PIL
- **Auto-detection**: Uses best available backend
- **Quality optimization**: Balances speed vs quality

#### Performance Options
- **Memory management**: Efficient handling of large files
- **Parallel processing**: Multi-threaded where possible
- **Progress reporting**: Real-time without performance impact

## 🌐 Upload Tab - Results Management

### Automatic Upload Configuration

#### slow.pics Integration
- **Enable upload**: Automatically upload after generation
- **Browser opening**: Results open in browser automatically
- **Collection naming**: Smart naming for organized results

#### Episode Support
- **Single Episode**: Individual episode comparisons
  ```
  Collection name: "ShowName S01E01 source vs encode"
  ```
- **Season Pack**: Multiple episode or batch comparisons
  ```
  Collection name: "ShowName Season 1 source vs encode"
  ```

### Upload Management

#### Upload Status
- **Progress tracking**: Real-time upload progress
- **Success confirmation**: Verification of completed uploads
- **Error handling**: Clear feedback for failed uploads
- **Retry options**: "Upload Existing" for failed attempts

#### Collection Organization
- **Smart naming**: Automatic collection titles
- **Source identification**: Clear indication of compared sources
- **Timestamp inclusion**: When comparisons were generated
- **Episode numbering**: Proper season/episode formatting

### Manual Upload Options

#### Upload Existing Screenshots
- **Browse local folders**: Select previously generated screenshots
- **Batch upload**: Upload multiple comparison sets
- **Retry failed uploads**: Second chance for network issues
- **Manual collection naming**: Custom titles for special cases

## 🎨 Advanced GUI Features

### Crop Preset Library

#### Cinema Formats
- **2.40:1 Letterbox**: Ultra-wide cinema format
- **2.35:1 Letterbox**: Wide cinema format  
- **1.85:1 Letterbox**: Standard cinema format
- **Custom letterbox**: Manual specification

#### Streaming Service Presets
- **Netflix**: Remove streaming interface elements
- **Amazon Prime**: Handle Prime Video overlays
- **Disney+**: Remove Disney+ specific elements
- **Generic streaming**: Common streaming artifacts

#### Technical Corrections
- **Dirty lines**: Remove encoding artifacts
- **Overscan**: Correct overscan issues
- **Pillarbox**: Handle 4:3 content on 16:9 displays
- **Custom crop**: Manual pixel-perfect cropping

### Resolution Management

#### Target Resolutions
- **480p (854×480)**: Legacy compatibility
- **720p (1280×720)**: Standard HD
- **1080p (1920×1080)**: Full HD (recommended)
- **1440p (2560×1440)**: Quad HD
- **4K (3840×2160)**: Ultra HD

#### Smart Scaling
- **Aspect ratio preservation**: No stretching or distortion
- **Quality optimization**: Best scaling algorithms
- **Source-aware**: Adapts to source resolution
- **Crop-first processing**: Consistent results across resolutions

### Interface Customization

#### Window Management
- **Resizable interface**: Adapt to screen size
- **Scrollable content**: Handle large video lists
- **Tab organization**: Logical separation of functions
- **Responsive layout**: Smooth resizing behavior

#### User Experience Enhancements
- **Tooltips**: Helpful hints for all controls
- **Keyboard shortcuts**: Power user efficiency
- **Context menus**: Right-click options where appropriate
- **Status persistence**: Remember settings between sessions

## 🐛 GUI Troubleshooting

### Common Interface Issues

#### Window Not Responding
- **Background processing**: GUI might be busy processing
- **Wait for completion**: Check progress indicators
- **Use stop button**: Safely terminate if needed
- **Restart application**: If completely frozen

#### Drag & Drop Not Working
```bash
# Check tkinterdnd2 installation
python -c "import tkinterdnd2; print('Drag & drop available')"

# Reinstall if needed
pip install tkinterdnd2 --force-reinstall
```

#### Video Configuration Errors
- **File access**: Ensure video files are accessible
- **Format support**: Verify file format compatibility
- **Path issues**: Avoid special characters in file paths
- **Permissions**: Check file read permissions

### Performance Optimization

#### For Large Video Files
- **Increase memory**: 8GB+ RAM recommended for 4K
- **Close other apps**: Free up system resources
- **Use lower resolution**: If performance is poor
- **Process in batches**: Smaller groups of videos

#### For Many Screenshots
- **Reduce frame count**: Use fewer comparison points
- **Use interval mode**: Instead of many custom frames
- **Monitor disk space**: Screenshots require storage
- **Clean old results**: Remove previous comparisons

## 💡 GUI Tips and Tricks

### Workflow Efficiency
- **Use drag & drop**: Fastest way to add multiple videos
- **Meaningful names**: Make comparisons easier to understand
- **Consistent settings**: Use same crop/resolution for fair comparison
- **Save configurations**: Remember successful setups for future use

### Quality Best Practices
- **Choose good frames**: Detailed scenes show differences better
- **Proper cropping**: Remove irrelevant areas (logos, letterboxes)
- **Appropriate resolution**: Match or slightly exceed source quality
- **VapourSynth**: Install for professional-quality processing

### Organization Tips
- **Episode naming**: Use consistent episode numbering
- **Source labeling**: Clear indication of video sources
- **Collection management**: Organized upload collections
- **Local backup**: Keep important comparisons locally

### Keyboard Shortcuts
- **Ctrl+O**: Add video file (when in main tab)
- **Ctrl+S**: Start screenshot generation
- **Escape**: Stop processing
- **F5**: Refresh video list
- **Ctrl+Q**: Exit application

---

*The GUI makes professional video comparison accessible to everyone!* 🎨
