# Image Channel Packer

A lightweight desktop utility for packing grayscale images into the individual RGBA channels of a target texture. Built for texture artists who need to combine multiple single-channel maps (roughness, metallic, AO, opacity, etc.) into a single packed texture without leaving their pipeline tools.

# Features

- Load an existing image as the target or create a new blank one at a custom resolution
- Assign any grayscale image to the R, G, B, or A channel independently
- Clear individual channels without affecting others
- Channels left empty default to black (0) — Alpha defaults to white (255)
- Source images are automatically resized to match the target resolution on pack
- Output saves directly over the target file as a PNG

# Requirements

- Python 3.x
- [PySide6](https://pypi.org/project/PySide6/)
- [Pillow](https://pypi.org/project/Pillow/)

# Installation

```bash
pip install PySide6 Pillow
```

# Usage

Run the script directly:

```bash
python ImagePacking_01.py
```

1. Click **Browse** to select an existing image as the target, or **Create New** to generate a blank RGBA canvas at a specified resolution
2. Assign source images to any combination of the R, G, B, and A channel slots
3. Click **Pack** — the channels are merged and saved to the target file path

# Notes

- Output format is always PNG (RGBA)
- Saving overwrites the target file in place — make a copy first if you want to preserve the original
- Drag-and-drop into channel path fields is supported