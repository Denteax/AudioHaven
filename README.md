# AudioHaven

<p align="center">
  <strong>Your sounds. Your space.</strong>
</p>

**AudioHaven** is an open-source Linux soundboard designed to make audio playback and communication simple and accessible.

Manage your sounds, organize them into categories, customize individual buttons, and play them directly from your desktop or through the optional SteamVR integration **HavenVR**.

Built with Linux in mind, AudioHaven combines a desktop soundboard with a VR overlay to bring your sounds wherever you need them.

---

## Features

### Desktop Soundboard
- Manage and organize your personal sound library.
- Customize sound buttons with names, icons, and colors.
- Configure individual volume levels.
- Organize sounds into categories and favorites.
- Preview sounds directly from the desktop.
- Manage soundboard profiles and settings.

### HavenVR – SteamVR Integration
- Access your soundboard directly in VR.
- Trigger sounds using your VR controller.
- Hand-relative panel positioning.
- Customizable panel size and layout.
- Haptic feedback when interacting with buttons.
- Virtual microphone integration through PipeWire/PulseAudio compatibility.

### Audio
- Virtual microphone for transmitting sounds into voice applications.
- Optional local audio monitoring.
- Individual and global volume controls.
- Linux audio integration using `pactl` and `paplay`.

> **Note:** AudioHaven is currently in alpha development. Some features are still under development and may change between releases.

---

## Screenshots

*Screenshots and previews will be added as the interface develops.*

<!-- Add screenshots here:
![AudioHaven Desktop](docs/images/desktop.png)
![HavenVR](docs/images/havenvr.png)
-->

---

## Requirements

AudioHaven currently targets Linux.

### System Dependencies
- Python 3
- PipeWire or PulseAudio with `pactl` support
- `paplay`
- `fc-match`
- SteamVR (required only for HavenVR)

### Python Dependencies
- `openvr`
- `numpy`
- `Pillow >= 10.1`
- `PySide6`
- `soundfile`

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Denteax/AudioHaven.git
cd AudioHaven
```

Run the installation script:

```bash
./install.sh
```
The installation script handles the initial setup.

## Uninstallating

To uninstall AudioHaven:

```bash
./uninstall.sh
```
To also remove user settings and configuration files:
```bash
./uninstall.sh --all
```

## Project Structure

AudioHaven consists of two main components:

### AudioHaven
	Main desktop application and sound library management

### HavenVR
Optional SteamVR integration that brings your AudioHaven soundboard directly into VR.

	The desktop application runs independently of SteamVR. 
	HavenVR is an optional extension for users who want to access their soundboard during VR sessions.
	
	HavenVR runs alongside SteamVR on your PC and uses its tracking 
	and overlay systems to display an interactive control panel attached to your VR controller. 
	This allows you to trigger sounds directly from within VR
	without having to leave your current application or take off your headset.

## Roadmap

AudioHaven is currently in active alpha development.

    Refined desktop interface and user experience.
    Multiple soundboard layouts.
    Custom categories and soundboard profiles.
    Improved audio routing and device management.
    Individual and global volume controls.
    Improved VR interaction and tracking.
    Standalone application packaging (AppImage).
    Additional Linux distribution support.
    Documentation and setup improvements.

Features and priorities may change as development progresses.
Development

AudioHaven is primarily developed in Python using:

	PySide6 | Desktop interface
	OpenVR | SteamVR integration
	PipeWire / PulseAudio tools | Audio routing
	Pillow | VR panel rendering
	NumPy | Tracking and transformation calculations
	SoundFile | Audio file handling

## Contributions, suggestions, and bug reports are welcome.


# License
License information will be added before the first public release.
