# Project Architecture

This document provides a comprehensive overview of the Manic Miners Launcher architecture, explaining how the different components work together.

## Overview

The Manic Miners Launcher follows a **hybrid Electron architecture** with a clear separation between the main process (Node.js/Electron) and renderer process (React). This design provides the benefits of native desktop integration while maintaining a modern web-based user interface.

```
┌─────────────────────────────────────────────────────────────┐
│                    Electron App                             │
├─────────────────────────────────────────────────────────────┤
│  Main Process (Node.js)          │  Renderer Process (Web)  │
│  ┌─────────────────────────────┐  │  ┌─────────────────────┐ │
│  │     Backend Services        │  │  │    React Frontend   │ │
│  │  • Game Management          │◄─┼─►│  • User Interface   │ │
│  │  • File Operations          │  │  │  • State Management │ │
│  │  • IPC Handlers             │  │  │  • Component Tree   │ │
│  │  • System Integration       │  │  │  • Routing          │ │
│  └─────────────────────────────┘  │  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## Technology Stack

### Core Technologies

- **Electron 37.2.0** - Desktop application framework
- **React 18.3.1** - Frontend UI framework
- **TypeScript** - Type safety and development experience
- **Node.js 20+** - Backend runtime

### Build & Development Tools

- **Vite** - Frontend build tool and dev server
- **Webpack** - Main process bundling (via Electron Forge)
- **Electron Forge** - Application packaging and distribution
- **pnpm** - Package manager

### UI & Styling

- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Component library (Radix UI based)
- **Lucide React** - Icon library
- **React Router DOM** - Client-side routing

## Main Process Architecture

The main process (`/src/`) handles all system-level operations and serves as the backend for the application.

### Core Components

#### 1. Application Entry Point (`main/main.ts`)

```typescript
// Application lifecycle management
app.on('ready', async () => {
  // Setup IPC handlers
  setupVersionHandlers();
  setupGameLaunchHandlers();
  setupDownloadHandlers();
  // ... other handlers

  // Create main window
  createWindow();
});
```

**Responsibilities:**

- Application initialization and configuration
- Security settings and command line switches
- IPC handler registration
- Window lifecycle management

#### 2. Window Management (`main/createWindow.ts`)

```typescript
export const createWindow = (): BrowserWindow => {
  const mainWindow = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: {
      nodeIntegration: false,
      contextIsolation: true,
      preload: path.join(__dirname, 'preload.js'),
    },
  });

  return mainWindow;
};
```

**Responsibilities:**

- Window creation and configuration
- Security settings (context isolation, no node integration)
- DevTools management
- Window state persistence

#### 3. IPC Communication System (`main/ipcHandlers/`)

The IPC (Inter-Process Communication) system enables secure communication between the main and renderer processes.

```
┌─────────────────┐    IPC Channels    ┌─────────────────┐
│   Renderer      │◄─────────────────►│   Main Process  │
│   (Frontend)    │                    │   (Backend)     │
└─────────────────┘                    └─────────────────┘
```

**Key IPC Handlers:**

- `setupVersionHandlers.ts` - Game version management
- `setupDownloadHandlers.ts` - File downloads
- `setupGameLaunchHandlers.ts` - Game execution
- `setupItchDownloadHandler.ts` - Itch.io integration
- `setupVerifyRepairHandler.ts` - Game verification/repair
- `setupShortcutHandler.ts` - Desktop shortcuts
- `setupLoggingHandler.ts` - Frontend logging

#### 4. Game Management (`functions/`)

Core business logic for managing game installations:

```typescript
// Example: Download and install a game version
export async function downloadLatestVersion({ targetDirectory, onProgress }: DownloadOptions): Promise<DownloadResult> {
  // 1. Fetch game from itch.io
  // 2. Download with progress tracking
  // 3. Extract to target directory
  // 4. Verify installation
}
```

**Key Functions:**

- `downloadLatestVersion.ts` - Latest version downloads
- `verifyAndRepairInstallation.ts` - Game integrity checks
- `fetchInstalledVersions.ts` - Scan for existing installations
- `createDesktopShortcuts.ts` - System integration

### Security Model

```typescript
// Preload script provides secure API bridge
contextBridge.exposeInMainWorld('electronAPI', {
  send: (channel: IpcChannel, data?: any) => {
    if (validSendChannels.includes(channel)) {
      ipcRenderer.send(channel, data);
    }
  },
  receive: (channel: IpcChannel, func: (...args: any[]) => void) => {
    if (validReceiveChannels.includes(channel)) {
      ipcRenderer.on(channel, (_event, ...args) => func(...args));
    }
  },
});
```

**Security Features:**

- Context isolation enabled
- Node integration disabled in renderer
- Whitelist-based IPC channel validation
- Secure preload script bridge

## Renderer Process Architecture

The renderer process (`/launcher-gui/`) provides the user interface using modern React patterns.

### Component Architecture

```
App.tsx (Root)
├── LauncherHeader
├── Routes
│   ├── Index (Home Page)
│   │   └── LatestVersionManager
│   │       ├── DownloadButton
│   │       ├── ProgressDisplay
│   │       └── ActionButtons
│   ├── GameVersions
│   │   └── GameVersionSelector
│   │       ├── VersionSelector
│   │       ├── VersionDetails
│   │       └── VersionActions
│   └── FAQ
├── GameNotifications (Global)
└── Footer
```

#### 1. State Management

**Global State (App.tsx):**

```typescript
const [notifications, setNotifications] = useState<NotificationData[]>([]);

// Global progress tracking for persistent notifications
useEffect(() => {
  window.electronAPI.receive('download-latest-progress', progressData => {
    // Update global notification state
    addNotification({
      id: 'latest-download',
      type: 'download',
      progress: progressData.progress,
      status: progressData.status,
    });
  });
}, []);
```

**Component State (Local):**

```typescript
// Example: LatestVersionManager component
const [isDownloading, setIsDownloading] = useState(false);
const [downloadProgress, setDownloadProgress] = useState(0);
const [installationStatus, setInstallationStatus] = useState<InstallationStatus>('not_installed');
```

#### 2. IPC Integration

**Frontend to Backend Communication:**

```typescript
// Send commands to main process
window.electronAPI.send('download-latest-version', {
  version: selectedVersion,
  forceDownload: false,
});

// Listen for progress updates
window.electronAPI.receive('download-latest-progress', progressData => {
  setDownloadProgress(progressData.progress);
  setDownloadStatus(progressData.status);
});
```

#### 3. Component Design Patterns

**Feature-Based Components:**

- `LatestVersionManager` - Handles latest version operations
- `GameVersionSelector` - Manages archived version selection
- `ShortcutManager` - Desktop shortcut creation
- `GameNotifications` - Global progress and status display

**UI Components (shadcn/ui):**

- `Button` - Consistent button styling
- `Card` - Content containers
- `Progress` - Progress bars
- `Dialog` - Modal dialogs
- `Toast` - Temporary notifications

## Data Flow

### 1. Application Startup

```
1. Main Process Initializes
   ↓
2. Register IPC Handlers
   ↓
3. Create Browser Window
   ↓
4. Load React Application
   ↓
5. Frontend Requests Initial Data
   ↓
6. Backend Responds with Game State
```

### 2. Game Download Flow

```
User Clicks Download
        ↓
Frontend → IPC → Backend
        ↓
Backend Starts Download
        ↓
Progress Updates → IPC → Frontend
        ↓
Frontend Updates UI
        ↓
Download Complete → Notification
```

### 3. Error Handling

```typescript
// Backend error handling
try {
  const result = await downloadGame(options);
  event.reply('download-success', result);
} catch (error) {
  logger.error('DOWNLOAD', 'Download failed', { error: error.message });
  event.reply('download-error', { message: error.message });
}

// Frontend error handling
window.electronAPI.receive('download-error', error => {
  showErrorToast(error.message);
  setIsDownloading(false);
});
```

## File System Organization

### Project Structure

```
manic-miners-launcher/
├── src/                              # Main process (Electron backend)
│   ├── main/                         # Application core
│   │   ├── main.ts                   # Entry point
│   │   ├── createWindow.ts           # Window management
│   │   └── ipcHandlers/              # IPC communication
│   ├── api/                          # External API clients
│   ├── functions/                    # Business logic
│   ├── types/                        # TypeScript definitions
│   └── utils/                        # Shared utilities
├── launcher-gui/                     # Renderer process (React frontend)
│   ├── src/
│   │   ├── components/               # React components
│   │   ├── pages/                    # Route components
│   │   ├── hooks/                    # Custom React hooks
│   │   ├── types/                    # Frontend type definitions
│   │   └── utils/                    # Frontend utilities
│   └── public/                       # Static assets
├── config/                           # Build configuration
├── assets/                           # Application assets
└── wiki-pages/                       # Documentation
```

### Runtime Data Locations

**Application Data:**

- Windows: `%APPDATA%\manic-miners-launcher`
- macOS: `~/Library/Application Support/manic-miners-launcher`
- Linux: `~/.config/manic-miners-launcher`

**Game Installations:**

- Default: `~/.manic-miners-launcher/` (user home directory)
- Custom: User-configurable installation directory

## Logging and Debugging

### Logging System

```typescript
// Structured logging with categories
logger.info('DOWNLOAD', 'Starting download', {
  version: '1.2.3',
  size: '1.2GB',
});

logger.error(
  'IPC',
  'Handler failed',
  {
    channel: 'download-version',
    error: error.message,
  },
  error
);
```

**Log Categories:**

- `APP` - Application lifecycle
- `IPC` - Inter-process communication
- `DOWNLOAD` - File downloads
- `INSTALL` - Game installations
- `VERIFY` - File verification
- `UI` - User interface events

### Development Tools

**Debug Configuration (VS Code):**

```json
{
  "name": "Debug Main Process",
  "type": "node",
  "request": "launch",
  "runtimeExecutable": "./node_modules/.bin/electron",
  "args": [".", "--remote-debugging-port=9223"]
}
```

**React DevTools:**

- Available in development mode
- Browser extension integration
- Component tree inspection

## Performance Considerations

### Memory Management

- Proper cleanup of IPC listeners
- Efficient React component re-rendering
- Lazy loading of heavy components

### File Operations

- Streaming downloads for large files
- Progress tracking for user feedback
- Atomic file operations to prevent corruption

### UI Responsiveness

- Non-blocking main thread operations
- Progress indicators for long operations
- Optimistic UI updates where appropriate

## Extension Points

The architecture supports several extension points for future development:

1. **Plugin System** - IPC handlers can be extended for new features
2. **Theme System** - CSS custom properties for theming
3. **Game Support** - Modular game management for additional games
4. **External APIs** - Configurable API endpoints for different backends

---

_For implementation details, see the [API Reference](API-Reference) and [Development Setup](Development-Setup) guides._
