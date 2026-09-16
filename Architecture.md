# 🏗️ Architecture

The repository is a static, browser-first ecosystem hosted through GitHub Pages.

## High-level structure

```text
GitHub repository
│
├── Browser experiences
│   ├── Win12 Simulator
│   ├── MoreOS variants
│   └── Voxel browser edition and wiki
│
├── Packages and extensions
│   ├── PKGS
│   ├── Mirror Reality extensions
│   ├── Voxel expansion packs
│   └── Emulator packages
│
├── Repository tools
│   ├── RepoArchive
│   └── RepoWayback
│
└── Static assets and data
    ├── Images
    ├── Audio and video
    ├── JSON catalogs
    └── Downloadable files
```

## Browser runtime

Most projects use combinations of:

- HTML for structure
- CSS for interface design and animation
- JavaScript for state, interaction, simulation, and navigation
- localStorage for persistent browser data
- Fetch API for loading repository or project data
- Canvas, WebGL, Three.js, MediaRecorder, and MediaDevices where needed

## Win12 model

```text
Launcher or Start entry
        ↓
Window skeleton
        ↓
App controller
        ↓
Taskbar and window manager
        ↓
Virtual files and saved state
```

## RepoArchive model

```text
Hash route
    ↓
GitHub REST request
    ↓
Repository cards or archive item page
    ↓
Optional authenticated action
```

## RepoWayback model

```text
Repository + commit
        ↓
GitHub commit tree
        ↓
Historical file retrieval
        ↓
Path and resource rewriting
        ↓
Sandboxed snapshot preview
```

## Static-hosting design

Hash routing and relative links are used where possible so nested experiences continue working without requiring a server-side router.
