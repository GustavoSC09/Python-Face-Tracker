# Python Face Tracker

A real-time face detection application that uses OpenCV and a Haar cascade
classifier to detect faces from a webcam feed.

## Features

- Live webcam face detection
- Blue rectangles drawn around detected faces
- Configurable detection sensitivity in the source code
- Quit by pressing `q`

## Requirements

- Python 3.12 or newer
- A webcam
- [uv](https://docs.astral.sh/uv/)

## Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/GustavoSC09/Python-Face-Tracker
cd Python-Face-Tracker
```

Install the project dependencies:

```bash
uv sync
```

## Usage

Run the tracker from the project directory:

```bash
uv run python src/python_face_tracker/main.py
```

Allow the application to access your webcam. OpenCV will display a window named
`Face Detection`; press `q` to close it.

## Detection Settings

Face detection is configured in `src/python_face_tracker/main.py` with
`detectMultiScale`:

```python
faces = face_cascade.detectMultiScale(
    gray,
    scaleFactor=1.1,
    minNeighbors=5,
    minSize=(30, 30),
)
```

- `scaleFactor`: Controls how quickly the detector scales the image.
- `minNeighbors`: Higher values reduce false positives but may miss faces.
- `minSize`: Sets the smallest face size that is detected.