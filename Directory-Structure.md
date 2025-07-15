# Manic Miners Directory Structure

This document outlines the complete directory structure used by Manic Miners and its launcher on Windows systems.

## Overview

Manic Miners uses several directories across the Windows filesystem to store game data, saves, configurations, and launcher files. Understanding this structure is important for troubleshooting, backing up saves, or managing multiple game versions.

## Directory Locations

### 1. AppData Roaming
**Path:** `%APPDATA%` (`C:\Users\[Username]\AppData\Roaming`)

Contains:
- `Manic Miners Launcher` - Current launcher configuration
- `manic-miners-launcher` - Legacy launcher version data and logs
- `manic-miners-map-tools` - Map editing tools data
- Various shortcuts in Start Menu and Recent folders

### 2. AppData Local - Game Data
**Path:** `%LOCALAPPDATA%\ManicMiners` (`C:\Users\[Username]\AppData\Local\ManicMiners`)

This is the primary game data directory. In some installations, this may be a symbolic link to the actual game installation (e.g., Desktop).

Structure:
```
ManicMiners\
└── Saved\              (May be symlinked to game install directory)
    ├── Config\         Game configuration files
    ├── Crashes\        Crash reports
    ├── Logs\           Game logs
    └── SaveGames\      All save data (see Save Files section)
```

### 3. AppData Local - Launcher Data
**Path:** `%LOCALAPPDATA%\ManicMinersLauncher` (`C:\Users\[Username]\AppData\Local\ManicMinersLauncher`)

Contains:
- `installations\` - Multiple game versions
  - `ManicMiners-Baraklava-[date]\` - Individual game installations
  - `manic-miners-metadata.json` - Installation metadata
- `cache\` - Downloaded files cache
- `logs\` - Launcher logs

### 4. Documents - User Custom Levels
**Path:** `%USERPROFILE%\Documents\ManicMiners`

Contains:
- `Levels\` - Custom level files created by users or downloaded from the community
  - `Backup\` - Level backups
  - Custom `.dat` files (user-created or downloaded levels)

**Note:** This is where the in-game level editor saves custom levels and where users should place downloaded levels. The launcher will also use this directory for managing custom levels in the future.

### 5. Game Installation - Built-in Levels
**Path:** `[Game Install]\ManicMiners\Levels`

Contains the game's built-in levels organized by campaign:
- `TUTORIAL\` - Tutorial levels
- `LRR\` - LEGO Rock Raiders campaign levels
- `LRRC\` - Rock Raiders campaign continuation
- `LRRR\` - Additional Rock Raiders levels
- `BAZ\` - Bonus/challenge levels
- `DEMO\` - Demo levels
- `ASSETS\` - Level editor assets

Each directory contains `.dat` level files (e.g., `breathless.dat`, `airraiders.dat`).

## Save Files Structure

Save files are located in the `SaveGames` directory with the following structure:

```
SaveGames\
├── LRR\                    LEGO Rock Raiders campaign saves
│   ├── Axle.sav
│   ├── Bandit.sav
│   ├── Chief.sav
│   ├── Default.sav
│   ├── Docs.sav
│   ├── Jet.sav
│   └── Sparks.sav
├── Miners\                 Custom miner profiles
├── Profiles\               User profiles
├── Backup\                 Backup saves
│   └── Profiles\
└── ManicMinersSettings.sav Game settings
```

### Save File Types

1. **Campaign Saves** (`.sav` files in `LRR\`)
   - Named after Rock Raiders characters
   - Contains campaign progress and unlocked levels

2. **Settings File** (`ManicMinersSettings.sav`)
   - Game preferences and configurations
   - Graphics, audio, and control settings

3. **Custom Profiles** (in `Miners\` and `Profiles\`)
   - User-created miner profiles
   - Custom character configurations

## Launcher Code References

The launcher's directory management is handled in `src/functions/fetchDirectories.ts`:

- **Lines 40-42**: Determines the appropriate AppData Local path based on platform
- **Lines 44-47**: Sets up launcher-specific paths
- **Lines 50-51**: Configures custom levels directory in Documents
- **Lines 54-62**: Defines game save structure paths

### Key Path Variables

```typescript
const localAppData = process.env.LOCALAPPDATA || 
  (process.platform === 'win32' 
    ? path.join(os.homedir(), 'AppData', 'Local') 
    : path.join(os.homedir(), '.local', 'share'));

const launcherBasePath = path.join(localAppData, 'ManicMinersLauncher');
const savedBasePath = path.join(localAppData, 'ManicMiners', 'Saved');
const saveGamesPath = path.join(savedBasePath, 'SaveGames');
```

## Level Files

### Level File Format
- **Extension**: `.dat` files
- **Location for Custom Levels**: `%USERPROFILE%\Documents\ManicMiners\Levels\`
- **Built-in Levels**: `[Game Install]\ManicMiners\Levels\[Campaign]\`

### Level Editor Workflow
1. The in-game level editor saves new levels to `Documents\ManicMiners\Levels\`
2. Users can organize levels in subdirectories
3. Downloaded community levels should be placed in the same directory
4. The game automatically detects `.dat` files in this location

### Example Custom Levels Found
- Campaign recreations (e.g., `01-Starting+Out.dat`, `02-The+Search.dat`)
- Community levels (e.g., `GearsofOre.dat`, `KrystalklarKrise.dat`)
- Test/debug levels (e.g., `debug_output.dat`, `outputMap.dat`)

## Important Notes

1. **Symbolic Links**: The game may use symbolic links between the installation directory and AppData. Always check if `%LOCALAPPDATA%\ManicMiners\Saved` is a symlink.

2. **Multiple Versions**: The launcher supports multiple game versions stored in separate directories under `installations\`.

3. **Backup Strategy**: Important files to backup:
   - All `.sav` files in `SaveGames\`
   - Custom levels in `Documents\ManicMiners\Levels\`
   - `ManicMinersSettings.sav` for preferences

4. **Directory Creation**: The launcher automatically creates required directories if they don't exist (see `ensureDirectoryExists` function).

5. **Level Management**: Keep original level files in the `Backup` subdirectory when editing or modifying levels.

## Troubleshooting

If saves are not appearing:
1. Check if `%LOCALAPPDATA%\ManicMiners\Saved` exists
2. Verify it points to the correct game installation
3. Ensure the `SaveGames` subdirectory structure is intact
4. Check file permissions on save directories

For launcher issues:
1. Clear cache in `%LOCALAPPDATA%\ManicMinersLauncher\cache`
2. Check logs in `%LOCALAPPDATA%\ManicMinersLauncher\logs`
3. Verify installations in `%LOCALAPPDATA%\ManicMinersLauncher\installations`