# Win12 Simulator

Win12 Simulator is a browser-native operating-system simulation built primarily with HTML, CSS, JavaScript, and localStorage.

## Core interface

- Desktop and wallpaper system
- Start menu
- Taskbar and running-app indicators
- Draggable and resizable windows
- Window previews and snapping
- Widgets and side panels
- Themes and visual personalization
- Boot, loading, lock, and session experiences

## Built-in and experimental apps

The repository has included Notepad, Paint, Browser, File Explorer, Camera Recorder, Settings, weather and news panels, theme tools, package tools, AIM/Spudzy integrations, local-drive experiments, and store prototypes.

## Virtual filesystem

The simulator models files and folders in browser storage. System, desktop, documents, resources, logs, and recommended-file areas can contain virtual entries with a path, name, type, extension, and content.

## Development pattern

Most features follow reusable structures:

1. Add an app entry.
2. Create a window skeleton.
3. Connect the app identifier to the taskbar and launcher.
4. Initialize its JavaScript controller.
5. Save supported state to browser storage.

## Related pages

- [Launch Win12](https://alaricholt677.github.io/)
- [MoreOS](https://alaricholt677.github.io/moreOS/)
- [Setup](https://alaricholt677.github.io/setup/)
- [Win12 Pages](https://alaricholt677.github.io/win12pages/)
