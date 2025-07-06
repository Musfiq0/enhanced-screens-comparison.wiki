# 🚀 Installation

Get Enhanced Screens Comparison up and running quickly with these comprehensive installation options.

## 🎮 Quick Start (Recommended)

### Option 1: Use the Launcher
The fastest way to get started is using the built-in launcher:

```bash
# Download the repository and double-click:
START_HERE.bat
```

The launcher will:
- ✅ Check and install dependencies automatically
- ✅ Provide easy access to both GUI and CLI modes
- ✅ Handle VapourSynth detection and setup
- ✅ Offer build options for creating executables

## 📦 Installation Methods

### Method 1: Git Clone (Recommended)
```bash
# Clone the repository
git clone https://github.com/Musfiq0/enhanced-screens-comparison.git

# Navigate to the project directory
cd enhanced-screens-comparison

# Install dependencies
pip install -r requirements.txt

# Launch the application
python gui_app.py
# OR
START_HERE.bat
```

### Method 2: Direct Download
1. Download the repository as a ZIP file from GitHub
2. Extract to your desired location
3. Open PowerShell/Command Prompt in the extracted folder
4. Run: `pip install -r requirements.txt`
5. Launch with `python gui_app.py` or `START_HERE.bat`

### Method 3: Executable (Coming Soon)
Pre-built executables will be available in the releases section for users who prefer not to install Python.

## 🐍 Python Requirements

### Supported Versions
- **Python 3.8+** (Recommended: Python 3.9 or higher)
- **Windows 10/11** (Primary platform)
- **64-bit system** (Recommended for 4K video processing)

### Verify Python Installation
```bash
python --version
# Should show Python 3.8 or higher

pip --version
# Should show pip version information
```

## 📋 Dependencies

### Core Dependencies (Required)
These are automatically installed with `pip install -r requirements.txt`:

```bash
# Web and upload functionality
requests>=2.32.0
requests-toolbelt>=1.0.0

# Video/image processing
opencv-python>=4.9.0
numpy>=1.26.0
pillow>=10.2.0

# Terminal output and progress
colorama>=0.4.6
tqdm>=4.66.0

# GUI and drag & drop support
tkinterdnd2>=0.3.0

# Build tools (for creating executables)
pyinstaller>=6.0.0
auto-py-to-exe>=2.46.0
```

### Optional Dependencies (Enhanced Quality)

#### VapourSynth (Professional Video Processing)
For the highest quality processing, install VapourSynth:

1. **Download VapourSynth** from [official releases](https://github.com/vapoursynth/vapoursynth/releases)
2. **Install the system package** (R65 or newer recommended)
3. **Install Python bindings**:
   ```bash
   pip install vapoursynth awsmfunc
   ```

**Note**: VapourSynth installation varies by system. The application automatically detects and uses it when available, gracefully falling back to OpenCV if not installed.

## ⚙️ Installation Verification

### Using the Launcher
```bash
# Run the launcher and choose option 3:
START_HERE.bat
# Select: "📦 Install/Check Dependencies"
```

### Manual Verification
```bash
# Check core dependencies
python -c "import requests, cv2, numpy, PIL; print('Core dependencies OK')"

# Check optional dependencies
python -c "import vapoursynth; print('VapourSynth available')"

# Check GUI dependencies
python -c "import tkinter, tkinterdnd2; print('GUI dependencies OK')"

# Check build tools
python -c "import PyInstaller; print('Build tools ready')"
```

### Demo Mode
Test video processing capabilities:
```bash
python comparev2.py --demo
```

This will show which video processing backends are available on your system.

## 🔧 Troubleshooting Installation

### Common Issues

#### "pip is not recognized"
```bash
# Add Python to PATH or use:
python -m pip install -r requirements.txt
```

#### "Microsoft Visual C++ required"
Some packages require Visual C++ build tools:
1. Download [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
2. Install with C++ build tools workload
3. Retry pip installation

#### VapourSynth Installation Issues
```bash
# Check if VapourSynth is in PATH
python -c "import vapoursynth; print('VapourSynth working')"

# If not working:
# 1. Reinstall VapourSynth with "Add to PATH" option
# 2. Restart your terminal/IDE
# 3. Try again
```

#### tkinterdnd2 Installation Problems
On some systems, tkinterdnd2 might fail to install:
```bash
# Try alternative installation
pip install tkinterdnd2 --force-reinstall

# Or install without it (drag & drop will be disabled)
# The application will still work normally
```

### Permission Issues
If you encounter permission errors:
```bash
# Install for current user only
pip install --user -r requirements.txt

# Or run as administrator (Windows)
# Right-click PowerShell → "Run as administrator"
```

## 🏗️ Build Environment Setup

### For Creating Executables
If you plan to build standalone executables:

```bash
# Install all dependencies including build tools
pip install -r requirements.txt

# Verify PyInstaller
python -c "import PyInstaller; print('PyInstaller ready')"

# Test build
python build_exe.py
```

### Development Environment
For contributing to the project:

```bash
# Install in development mode
pip install -e .

# Install additional development tools
pip install black flake8 pytest

# Run tests (if available)
pytest
```

## 🚀 First Run

### Quick Test
After installation, test the application:

```bash
# GUI Mode
python gui_app.py

# CLI Mode
python comparev2.py --help

# Interactive CLI
python comparev2.py
```

### Using the Launcher
```bash
# Double-click or run:
START_HERE.bat

# Choose option 1: Launch GUI Application
# or option 2: Run Console Version
```

## 📁 Directory Structure After Installation

```
enhanced-screens-comparison/
├── 📋 Application Files
│   ├── gui_app.py                # GUI application
│   ├── comparev2.py              # CLI application
│   └── icon.ico                  # Application icon
├── 📦 Dependencies
│   └── requirements.txt          # Python dependencies
├── 🚀 Launchers
│   ├── START_HERE.bat            # Main launcher
│   └── run_gui.bat               # Direct GUI launcher
├── 🔨 Build System
│   ├── build_exe.py              # Executable builder
│   ├── screenshot_comparison.spec # Build configuration
│   └── build.bat                 # Build script
├── 📸 Output (Created on first run)
│   └── Screenshots/              # Generated screenshots
└── 📖 Documentation
    ├── README.md                 # Main documentation
    ├── PROJECT_STRUCTURE.md      # Project overview
    └── wiki/                     # Detailed wiki pages
```

## 🎯 Next Steps

After successful installation:

1. **Read the [Usage Guide](https://github.com/Musfiq0/enhanced-screens-comparison/wiki/Usage)** - Learn the basic workflow
2. **Try the [GUI Interface](https://github.com/Musfiq0/enhanced-screens-comparison/wiki/Graphical-User-Interface-(GUI))** - Explore the visual interface
3. **Check [Configuration Options](https://github.com/Musfiq0/enhanced-screens-comparison/wiki/Configuration)** - Customize your setup
4. **Review [Features](https://github.com/Musfiq0/enhanced-screens-comparison/wiki/Features)** - Discover advanced capabilities

## 💡 Tips for Success

- **Use the launcher**: `START_HERE.bat` handles most setup automatically
- **Install VapourSynth**: For professional-quality video processing
- **Check system resources**: 8GB+ RAM recommended for 4K videos
- **Keep dependencies updated**: Run `pip install -r requirements.txt --upgrade` periodically

---

*Installation should be smooth and straightforward. If you encounter issues, check the troubleshooting section or open an issue on GitHub!* 🛠️
