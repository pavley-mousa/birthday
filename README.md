# Birthday Animation

A fullscreen Python desktop animation presented in three acts: a biometric-style scan sequence, a nostalgic photo slideshow, and a birthday celebration with a cake animation, fireworks, and on-screen messages.

## Features

- Fullscreen presentation flow.
- Three-part animated sequence.
- Numbered photo slideshow with blurred-background fitting to preserve the main image.
- Celebration effects, including fireworks and floating visual elements.
- Optional animated cake asset with an application fallback.
- Optional face-detection data; the launcher includes a fallback for OpenCV builds that do not expose the expected cascade-classifier API.
- Keyboard controls for navigating and restarting the sequence.

## Technology Stack

- Python
- OpenCV
- CustomTkinter
- Pillow
- NumPy
- Requests

## Requirements

- Windows is the documented target environment.
- Python 3.14 is used by the current GitHub Actions smoke-test workflow.
- Install the packages listed in `requirements.txt`.

## Run on Windows

```powershell
py -3.14 -m pip install -r requirements.txt
py -3.14 birthday_upgrade.py
```

The application opens in fullscreen mode by default.

## Controls

| Key | Action |
|---|---|
| `SPACE` | Skip to the next act |
| `R` | Restart the sequence |
| `ESC` or `Q` | Quit |

## Main Files

- `birthday_upgrade.py` — launcher and project settings.
- `birthday_upgrade_original.py` — original animation implementation.
- `1.jpg` through `15.jpg` — slideshow images in numerical order.
- `3d_cake.gif` — optional cake animation asset.
- `haarcascade_frontalface_default.xml` — optional face-detection data.

## Automated Validation

The repository includes a GitHub Actions smoke-test workflow that installs the Python dependencies, compiles the Python files, and exercises selected application behavior in a headless environment.

## Privacy Note

This repository contains image files used by the slideshow. Review every bundled image and confirm you have permission to publish it before sharing the repository publicly.

---

**Author:** [Pavley Mousa](https://github.com/pavley-mousa)
