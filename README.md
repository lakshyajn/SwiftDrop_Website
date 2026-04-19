# SwiftDrop Download Website

This repository contains the static landing page for downloading **SwiftDrop**, a LAN-based desktop app for organized file sharing.

## What Is SwiftDrop?

SwiftDrop is a cross-platform desktop app that lets people share files inside the same local network without cloud storage and without depending on external internet services.

It is built as an Electron app with:

- React UI
- Socket.IO server
- Room-based sharing workflow

Users can host a room, invite others with a room code or QR, and share files in a controlled and reliable way.

## Why SwiftDrop?

SwiftDrop is designed for group environments like classrooms, offices, and labs where file exchange needs to be fast, structured, and host-managed.

Key capabilities:

- Host-controlled room access and permissions
- Join by code or QR
- Broadcast or targeted file sharing
- Guest-to-guest sharing controls
- Late join and room policy controls
- Transfer queue handling
- Progress tracking and completion verification
- Rejoin/recovery support for more reliable transfers

## Download

Current release links used by this website:

- Installer (Windows): https://github.com/lakshyajn/SwiftDrop/releases/download/v1.0.0/SwiftDrop.Setup.1.0.0.exe
- Portable (Windows): https://github.com/lakshyajn/SwiftDrop/releases/download/v1.0.0/SwiftDrop.1.0.0.exe
- All releases: https://github.com/lakshyajn/SwiftDrop/releases

## Platform Status

- Windows: Available
- macOS: Coming soon
- Linux: Coming soon

## Website Purpose

This website is a simple download and information portal for SwiftDrop.

It helps users quickly:

- Understand what SwiftDrop does
- See major features
- Download the latest installer
- Navigate to project documentation and releases

## Project Structure

- `index.html`: Single-page marketing and download site

## Run Locally

Since this is a static site, you can run it directly in a browser or with a simple local server.

Option 1: Open `index.html` directly.

Option 2: Serve with Python:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Update Download Version

When a new SwiftDrop version is released:

1. Update version labels in `index.html`.
2. Replace release URLs for installer/portable links.
3. Verify buttons and footer links still point to valid GitHub release assets.

## License

This website content is for the SwiftDrop project. Refer to the main SwiftDrop repository for app licensing and source details:

https://github.com/lakshyajn/SwiftDrop