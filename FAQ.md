# Frequently Asked Questions (FAQ)

Common questions and answers about the Manic Miners Launcher.

## General Questions

### What is Manic Miners?

**Manic Miners** is a free fan-made remake of the classic LEGO Rock Raiders game. It recreates the beloved mining strategy gameplay with modern enhancements and improved graphics while staying true to the original experience.

### What does the Manic Miners Launcher do?

The **Manic Miners Launcher** is a desktop application that:
- Manages game installations and updates
- Downloads different versions of Manic Miners
- Provides an easy way to launch the game
- Handles file verification and repairs
- Creates desktop shortcuts
- Shows game news and updates

### Is the launcher free?

Yes! The Manic Miners Launcher is completely free and open-source, just like the game itself.

### What platforms does the launcher support?

The launcher runs on:
- **Windows** 10/11 (primary platform)
- **macOS** 10.15+ (limited game support)
- **Linux** Ubuntu 18.04+ (limited game support)

*Note: While the launcher works on all platforms, the Manic Miners game itself currently only runs on Windows.*

## Installation Questions

### Where should I install the launcher?

**Recommended locations:**
- Use the default installation directory suggested by the installer
- Install on your primary drive (usually C:\ on Windows)
- Ensure the location has at least 5GB free space

**Avoid:**
- Network drives or cloud storage folders
- External USB drives (slow performance)
- System directories that require admin permissions

### How much disk space do I need?

**Minimum requirements:**
- **Launcher**: ~200MB
- **Single game version**: ~1-2GB
- **Multiple versions**: 2-5GB depending on how many you install

**Recommended:**
- At least 5GB free space to allow for multiple versions and temporary files

### Can I install multiple game versions?

Yes! The launcher supports installing multiple versions simultaneously:
- **Latest version** (from itch.io) 
- **Archived versions** (from Internet Archive)
- Each version is stored in its own folder
- You can switch between versions easily

## Download and Installation Issues

### Downloads are very slow. What can I do?

**Try these solutions:**
1. **Check your internet connection** - Run a speed test
2. **Close other applications** - Free up bandwidth
3. **Try downloading during off-peak hours** - Late evening/early morning
4. **Restart your router** - Power cycle your network equipment
5. **Use a wired connection** - Ethernet is often faster than WiFi

### Download failed or got corrupted. How do I fix it?

**For latest version downloads:**
1. Try the download again - temporary network issues are common
2. Check your antivirus/firewall settings
3. Free up disk space if you're running low
4. Try downloading a different version first to test

**For archived version downloads:**
1. Select a different version temporarily
2. Clear the launcher cache (Settings → Advanced)
3. Restart the launcher and try again

### The game won't start after installation. What's wrong?

**Common solutions:**
1. **Verify the installation** - Use "Verify & Repair" in the launcher
2. **Check Windows compatibility** - Game requires Windows 10+
3. **Install Visual C++ Redistributables** - Download from Microsoft
4. **Update graphics drivers** - Check your GPU manufacturer's website
5. **Run as administrator** - Right-click and "Run as administrator"

### Can I move the game installation to a different drive?

Currently, you need to:
1. Uninstall the current version
2. Change the installation directory in Settings
3. Reinstall the game in the new location

*Future versions may support moving installations without reinstalling.*

## Launcher Usage Questions

### How do I check what version of the launcher I'm using?

1. Open the launcher
2. Click on Settings (gear icon)
3. Go to "About" section
4. Your version number is displayed there

### Can I run multiple game versions at the same time?

No, you can only run one version of Manic Miners at a time. The launcher will prevent launching multiple instances to avoid conflicts.

### How do I create desktop shortcuts?

1. Install any game version you want shortcuts for
2. Go to that version's page
3. Click "Create Shortcuts"
4. Choose what type of shortcuts you want (game executable, game folder)
5. Shortcuts will appear on your desktop

### How do I update to the latest version of the game?

**For the latest version:**
- The launcher automatically checks for updates
- You'll see an "Update Available" message when a new version is released
- Click "Update" to automatically download and install

**For archived versions:**
- These are historical releases and don't receive updates
- You can install newer archived versions if available

## Technical Questions

### Where are my save files stored?

Game save files are stored separately from the launcher and game installations. They're typically in:
- `%USERPROFILE%\Documents\Manic Miners\`
- Your saves are preserved when updating or reinstalling

### Where does the launcher store its settings?

**Launcher settings:**
- Windows: `%APPDATA%\manic-miners-launcher\`
- macOS: `~/Library/Application Support/manic-miners-launcher`
- Linux: `~/.config/manic-miners-launcher`

**Game installations:**
- Default: `%USERPROFILE%\.manic-miners-launcher\`
- Custom: Whatever directory you chose during setup

### How do I reset the launcher to default settings?

1. Close the launcher completely
2. Navigate to the settings directory (see above)
3. Delete or rename the `config.json` file
4. Restart the launcher - it will recreate default settings

### Can I run the launcher on a corporate network?

You may need to:
1. **Add firewall exceptions** for the launcher executable
2. **Configure proxy settings** if your network uses a proxy
3. **Get IT approval** for downloading game files
4. **Use a personal network** if corporate policies are too restrictive

## Error Messages

### "Application failed to start"

**Try these solutions:**
1. **Run as administrator** (Windows)
2. **Check antivirus exclusions** - add the launcher to whitelist
3. **Reinstall the launcher** - download fresh copy
4. **Check system requirements** - ensure your OS is supported

### "Download failed: Network error"

**Common causes and solutions:**
1. **Internet connection issues** - check your connection
2. **Firewall blocking** - add launcher to firewall exceptions
3. **Antivirus interference** - temporarily disable or add exceptions
4. **Server temporary issues** - try again in a few minutes

### "Installation directory not accessible"

**This usually means:**
1. **Insufficient permissions** - try running as administrator
2. **Directory doesn't exist** - recreate the folder manually
3. **Disk space issues** - free up space on the target drive
4. **Network drive issues** - choose a local directory instead

### "Game executable not found"

**Solutions:**
1. **Verify the installation** - use the "Verify & Repair" function
2. **Antivirus quarantine** - check if antivirus moved the files
3. **Reinstall the game** - completely remove and reinstall
4. **Check file permissions** - ensure the game folder is accessible

## Getting Help

### Where can I report bugs or request features?

1. **GitHub Issues** - https://github.com/Wal33D/manic-miners-launcher/issues
2. **Check existing issues first** - your issue might already be reported
3. **Provide detailed information** - OS version, launcher version, steps to reproduce

### How do I get community support?

1. **Discord Community** - Join the Manic Miners Discord server
2. **Forums** - Check game-specific forums and communities
3. **Reddit** - Look for LEGO games or Rock Raiders communities

### What information should I include in bug reports?

**Essential information:**
1. **Operating System** and version
2. **Launcher version** (from Settings → About)
3. **Exact error message** (screenshot if possible)
4. **Steps to reproduce** the issue
5. **Log files** (from the logs directory)
6. **What you expected to happen**

### The launcher worked before but now it doesn't. What changed?

**Common causes:**
1. **Windows Update** - may have changed security settings
2. **Antivirus update** - new version might be more aggressive
3. **Game files corrupted** - try verify & repair
4. **Settings corruption** - try resetting settings
5. **Network changes** - firewall or proxy configuration

---

*Still need help? Check our [Troubleshooting Guide](Troubleshooting) or [User Guide](User-Guide) for more detailed information.*