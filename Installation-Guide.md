# Installation Guide

This guide will help you install and set up the Manic Miners Launcher on your system.

## System Requirements

### Minimum Requirements

- **Operating System**: Windows 10/11, macOS 10.15+, or Linux (Ubuntu 18.04+)
- **RAM**: 4 GB
- **Storage**: 2 GB free space (more for game installations)
- **Network**: Internet connection for downloading games

### Recommended Requirements

- **Operating System**: Windows 11, macOS 12+, or Linux (Ubuntu 20.04+)
- **RAM**: 8 GB or more
- **Storage**: 5 GB+ free space
- **Network**: Broadband internet connection

## Download Options

### Option 1: Pre-built Releases (Recommended)

1. **Visit the Releases Page**
   - Go to [GitHub Releases](https://github.com/Wal33D/manic-miners-launcher/releases)
   - Download the latest release for your operating system

2. **Choose Your Platform**
   - **Windows**: Download the `.exe` installer or `.zip` portable version
   - **macOS**: Download the `.dmg` file
   - **Linux**: Download the `.AppImage`, `.deb`, or `.rpm` package

3. **Install the Application**
   - **Windows**: Run the installer and follow the setup wizard
   - **macOS**: Open the `.dmg` file and drag the app to Applications
   - **Linux**: Install using your package manager or run the `.AppImage`

### Option 2: Build from Source

If you prefer to build from source or want the latest development version:

```bash
# Clone the repository
git clone https://github.com/Wal33D/manic-miners-launcher.git
cd manic-miners-launcher

# Install dependencies
pnpm install

# Generate assets
pnpm run generate:assets

# Build the application
pnpm run make
```

## First Launch Setup

### 1. Initial Configuration

When you first launch the application:

1. **Accept Terms** - Review and accept the terms of use
2. **Choose Installation Directory** - Select where games will be installed
3. **Configure Settings** - Set your preferences (optional)

### 2. Setting Up Game Installation Path

The launcher will ask you to choose where to install games:

- **Default Location**: `%USERPROFILE%\.manic-miners-launcher` (Windows)
- **Custom Location**: Choose any folder with sufficient space
- **Recommendations**:
  - Use an SSD for faster loading
  - Ensure at least 2GB free space per game version

### 3. Initial Game Download

After setup, you can:

1. **Browse Available Versions** - View archived and latest versions
2. **Download Your First Game** - Click "Install" on your preferred version
3. **Launch and Play** - Click "Launch" once installation completes

## Installation Locations

### Application Data

- **Windows**: `%APPDATA%\manic-miners-launcher`
- **macOS**: `~/Library/Application Support/manic-miners-launcher`
- **Linux**: `~/.config/manic-miners-launcher`

### Game Installations

- **Default**: `%USERPROFILE%\.manic-miners-launcher` (Windows)
- **Custom**: User-selected directory during setup

### Log Files

- **Windows**: `%APPDATA%\manic-miners-launcher\logs`
- **macOS**: `~/Library/Logs/manic-miners-launcher`
- **Linux**: `~/.config/manic-miners-launcher/logs`

## Verification

To verify your installation is working correctly:

1. **Launch the Application** - The launcher should start without errors
2. **Check Version Info** - Go to Settings → About to see version information
3. **Test Download** - Try downloading a small game version
4. **Check Logs** - Look for any error messages in the log files

## Troubleshooting Installation Issues

### Common Issues

#### "Application won't start"

- **Solution**: Try running as administrator (Windows) or check file permissions
- **Alternative**: Download and try a different release format

#### "Download fails immediately"

- **Solution**: Check your internet connection and firewall settings
- **Alternative**: Try using a VPN or different network

#### "Game won't launch after installation"

- **Solution**: Verify the installation directory has proper permissions
- **Alternative**: Try reinstalling the game version

#### "Antivirus blocks the application"

- **Solution**: Add the launcher to your antivirus whitelist
- **Note**: The launcher is digitally signed and safe to use

### Getting Help

If you encounter issues not covered here:

1. **Check the [Troubleshooting Guide](Troubleshooting)**
2. **Search existing [GitHub Issues](https://github.com/Wal33D/manic-miners-launcher/issues)**
3. **Create a new issue** with detailed information about your problem

## Uninstallation

### Windows

1. Use "Add or Remove Programs" in Windows Settings
2. Or run the uninstaller from the Start Menu

### macOS

1. Drag the application from Applications to Trash
2. Optionally remove application data from `~/Library/Application Support/manic-miners-launcher`

### Linux

- **Package Installation**: Use your package manager to remove
- **AppImage**: Simply delete the AppImage file
- **Manual Cleanup**: Remove `~/.config/manic-miners-launcher`

---

_Need more help? Check our [User Guide](User-Guide) or [FAQ](FAQ)._
