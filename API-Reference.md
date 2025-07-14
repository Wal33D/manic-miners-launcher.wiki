# API Reference

This document provides detailed information about the internal APIs, IPC channels, and communication protocols used in the Manic Miners Launcher.

## IPC Communication Overview

The launcher uses Electron's IPC (Inter-Process Communication) system to securely communicate between the main process (backend) and renderer process (frontend).

### Security Model

```typescript
// All IPC communication is validated through whitelisted channels
const validSendChannels: IpcChannel[] = [
  'get-directories',
  'launch-game',
  'download-version',
  // ... other channels
];

// Frontend can only send to approved channels
window.electronAPI.send(channel, data);
```

## IPC Channels Reference

### Version Management

#### `request-archived-versions-information`
**Direction**: Renderer → Main  
**Purpose**: Fetch information about archived game versions  
**Parameters**: None  
**Response**: `archived-versions-information`

```typescript
// Request
window.electronAPI.send('request-archived-versions-information');

// Response
window.electronAPI.receive('request-archived-versions-information', (data) => {
  // data.versions: Array of archived versions
  // data.defaultVersion: Currently selected version
});
```

#### `request-latest-version-information`
**Direction**: Renderer → Main  
**Purpose**: Fetch information about the latest version from itch.io  
**Parameters**: None  
**Response**: `latest-version-information`

```typescript
// Request
window.electronAPI.send('request-latest-version-information');

// Response
window.electronAPI.receive('request-latest-version-information', (data) => {
  // data.versions: Array of latest version installations
});
```

#### `set-selected-archived-version`
**Direction**: Renderer → Main  
**Purpose**: Set the currently selected archived version  
**Parameters**: `Version` object

```typescript
// Usage
window.electronAPI.send('set-selected-archived-version', {
  identifier: 'ManicMiners-Baraklava-V1.2.3',
  version: '1.2.3',
  // ... other version properties
});
```

### Game Downloads

#### `download-latest-version`
**Direction**: Renderer → Main  
**Purpose**: Download the latest version from itch.io  
**Parameters**: `{ version: string, forceDownload?: boolean }`  
**Progress Events**: `download-latest-progress`

```typescript
// Start download
window.electronAPI.send('download-latest-version', {
  version: 'latest',
  forceDownload: false
});

// Monitor progress
window.electronAPI.receive('download-latest-progress', (progressData) => {
  // progressData.status: Current operation status
  // progressData.progress: Percentage (0-100)
  // progressData.speed?: Download speed
  // progressData.eta?: Estimated time remaining
});
```

#### `download-version`
**Direction**: Renderer → Main  
**Purpose**: Download an archived version  
**Parameters**: `{ version: string, downloadPath: string }`  
**Progress Events**: `download-progress`

```typescript
// Start download
window.electronAPI.send('download-version', {
  version: 'ManicMiners-Baraklava-V1.2.3',
  downloadPath: '/path/to/install'
});

// Monitor progress
window.electronAPI.receive('download-progress', (progressData) => {
  // Similar structure to download-latest-progress
});
```

### Game Verification and Repair

#### `verify-and-repair-installation`
**Direction**: Renderer → Main  
**Purpose**: Verify game files and repair if necessary  
**Parameters**: `{ version: string }`  
**Progress Events**: `verify-repair-progress`

```typescript
// Start verification
window.electronAPI.send('verify-and-repair-installation', {
  version: 'latest'
});

// Monitor progress
window.electronAPI.receive('verify-repair-progress', (progressData) => {
  // progressData.status: Current verification step
  // progressData.progress: Percentage complete
  // progressData.filesChecked?: Number of files processed
  // progressData.totalFiles?: Total files to check
  // progressData.repairsNeeded?: Number of files needing repair
});
```

### Game Uninstallation

#### `delete-latest-version`
**Direction**: Renderer → Main  
**Purpose**: Uninstall the latest version  
**Parameters**: `{ version: string }`  
**Progress Events**: `delete-latest-progress`

```typescript
// Start uninstall
window.electronAPI.send('delete-latest-version', {
  version: 'latest'
});

// Monitor progress
window.electronAPI.receive('delete-latest-progress', (progressData) => {
  // progressData.status: Current deletion step
  // progressData.progress: Percentage complete
});
```

#### `delete-version`
**Direction**: Renderer → Main  
**Purpose**: Uninstall an archived version  
**Parameters**: `version` identifier string

```typescript
// Start uninstall
window.electronAPI.send('delete-version', 'ManicMiners-Baraklava-V1.2.3');
```

### Game Updates

#### `update-latest-version`
**Direction**: Renderer → Main  
**Purpose**: Update the latest version to newest release  
**Parameters**: `{ version: string }`  
**Progress Events**: `update-progress`  
**Error Events**: `update-error`

```typescript
// Start update
window.electronAPI.send('update-latest-version', {
  version: 'latest'
});

// Monitor progress
window.electronAPI.receive('update-progress', (progressData) => {
  // Similar to download progress structure
});

// Handle errors
window.electronAPI.receive('update-error', (errorData) => {
  // errorData.message: Error description
});
```

### Game Launching

#### `launch-game`
**Direction**: Renderer → Main  
**Purpose**: Launch a specific game version  
**Parameters**: `version` identifier string

```typescript
// Launch game
window.electronAPI.send('launch-game', 'ManicMiners-Baraklava-V1.2.3');
```

### Desktop Integration

#### `create-shortcuts`
**Direction**: Renderer → Main  
**Purpose**: Create desktop shortcuts for a game  
**Parameters**: `{ installPath?: string, options?: ShortcutOptions }`  
**Progress Events**: `create-shortcuts-progress`

```typescript
// Create shortcuts
window.electronAPI.send('create-shortcuts', {
  installPath: '/path/to/game',
  options: {
    createExeShortcut: true,
    createDirShortcut: true
  }
});

// Monitor progress
window.electronAPI.receive('create-shortcuts-progress', (progressData) => {
  // progressData.status: Current operation
  // progressData.progress: Percentage complete
  // progressData.filePaths?: Array of created shortcut paths
});
```

### System Information

#### `get-directories`
**Direction**: Renderer → Main  
**Purpose**: Get system directories and installation paths  
**Parameters**: None  
**Response**: `get-directories`

```typescript
// Request directories
window.electronAPI.send('get-directories');

// Receive response
window.electronAPI.receive('get-directories', (dirResult) => {
  // dirResult.status: Success/failure boolean
  // dirResult.directories.launcherInstallPath: Game installation directory
  // dirResult.directories.launcherCachePath: Cache directory
  // dirResult.directories.userDataPath: User data directory
});
```

#### `get-urls`
**Direction**: Renderer → Main  
**Purpose**: Get configured URLs for APIs and downloads  
**Parameters**: None  
**Response**: `get-urls`

```typescript
// Request URLs
window.electronAPI.send('get-urls');

// Receive response
window.electronAPI.receive('get-urls', (urls) => {
  // urls.apiBaseUrl: Base URL for version API
  // urls.downloadBaseUrl: Base URL for downloads
});
```

### Settings Management

#### `get-settings`
**Direction**: Renderer → Main  
**Purpose**: Retrieve current launcher settings  
**Parameters**: None  
**Response**: `get-settings`

```typescript
// Request settings
window.electronAPI.send('get-settings');

// Receive response
window.electronAPI.receive('get-settings', (settings) => {
  // settings: Object containing all launcher settings
});
```

#### `set-settings`
**Direction**: Renderer → Main  
**Purpose**: Update launcher settings  
**Parameters**: Settings object

```typescript
// Update settings
window.electronAPI.send('set-settings', {
  theme: 'dark',
  autoUpdate: true,
  // ... other settings
});
```

### Window Controls

#### `window-minimize`
**Direction**: Renderer → Main  
**Purpose**: Minimize the launcher window  
**Parameters**: None

```typescript
// Minimize window
window.electronAPI.send('window-minimize');
```

#### `window-exit`
**Direction**: Renderer → Main  
**Purpose**: Close the launcher application  
**Parameters**: None

```typescript
// Exit application
window.electronAPI.send('window-exit');
```

### Logging

#### `frontend-log`
**Direction**: Renderer → Main  
**Purpose**: Send frontend log messages to backend logger  
**Parameters**: `LogData` object

```typescript
// Send log message
window.electronAPI.send('frontend-log', {
  level: 'info',
  category: 'UI',
  message: 'User clicked download button',
  data: { version: '1.2.3' },
  timestamp: Date.now()
});
```

## Data Types

### Version Object
```typescript
interface Version {
  gameId: number;
  title: string;
  displayName: string;
  identifier: string;
  experimental: boolean;
  version: string;
  releaseDate: string;
  filename: string;
  type: string;
  md5Hash: string;
  size: string;
  sizeInBytes: number;
  downloadUrl: string;
  coverImage: string;
  thumbnailUrl: string;
  detailsUrl: string;
  description: string;
  directory?: string; // Present if installed locally
}
```

### Progress Data Object
```typescript
interface ProgressData {
  status: string;           // Human-readable status message
  progress: number;         // Percentage (0-100)
  speed?: string;          // Download speed (e.g., "15.2 MB/s")
  eta?: string;            // Estimated time (e.g., "2:34")
  fileName?: string;       // Current file being processed
  fileSize?: string;       // Total file size (e.g., "1.2 GB")
  filesChecked?: number;   // For verification operations
  totalFiles?: number;     // For verification operations
  repairsNeeded?: number;  // For repair operations
}
```

### Log Data Object
```typescript
interface LogData {
  level: 'debug' | 'info' | 'warn' | 'error';
  category: string;        // Log category (e.g., 'UI', 'DOWNLOAD')
  message: string;         // Log message
  data?: any;             // Additional data object
  timestamp: number;       // Unix timestamp
}
```

### Shortcut Options
```typescript
interface ShortcutOptions {
  createExeShortcut?: boolean;    // Create shortcut to game executable
  createDirShortcut?: boolean;    // Create shortcut to game directory
  desktopLocation?: boolean;      // Place on desktop
  startMenuLocation?: boolean;    // Place in start menu
}
```

## Error Handling

All IPC operations should include error handling:

```typescript
// Example with error handling
window.electronAPI.send('download-latest-version', { version: 'latest' });

window.electronAPI.receive('download-latest-progress', (progressData) => {
  if (progressData.progress >= 100) {
    console.log('Download completed successfully');
  }
});

// Listen for potential errors
window.electronAPI.receive('download-error', (errorData) => {
  console.error('Download failed:', errorData.message);
  // Handle error appropriately
});
```

## Rate Limiting and Best Practices

### IPC Communication Best Practices

1. **Avoid Rapid Fire Requests**
   ```typescript
   // Bad: Multiple rapid requests
   window.electronAPI.send('get-directories');
   window.electronAPI.send('get-directories');
   window.electronAPI.send('get-directories');
   
   // Good: Single request with caching
   if (!directoriesCache) {
     window.electronAPI.send('get-directories');
   }
   ```

2. **Clean Up Event Listeners**
   ```typescript
   useEffect(() => {
     const handleProgress = (data) => { /* handle */ };
     window.electronAPI.receive('download-progress', handleProgress);
     
     return () => {
       window.electronAPI.removeAllListeners('download-progress');
     };
   }, []);
   ```

3. **Validate Data Before Sending**
   ```typescript
   // Validate parameters before sending
   if (version && version.trim()) {
     window.electronAPI.send('download-version', { version });
   }
   ```

### Performance Considerations

- **Debounce frequent updates** to avoid UI thrashing
- **Use progress batching** for operations with many small updates
- **Cache static data** like directory paths and settings
- **Implement proper loading states** to improve perceived performance

---

*For implementation examples, see the [Development Setup](Development-Setup) and [Project Architecture](Project-Architecture) guides.*