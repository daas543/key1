# Air Keyboard with MediaPipe

This project is a virtual keyboard controlled by hand gestures using the webcam.

## Main files

- `main.py`: main script that opens the webcam and displays the virtual keyboard.
- `requirements.txt`: required Python dependencies.

## Installation

1. Activate your virtual environment:

```bash
cd /Users/saadaoukach/Downloads/keyv1.1/key1
source .venv_no_conda/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

## Run

Start the project with:

```bash
python main.py
```

## Controls

- `T`: arm/disarm system key sending.
- `C`: clear the on-screen text.
- `Q`: quit the application.
- `B`: delete a character (backspace).

## Compatibility notes

- The project uses `mediapipe` and may require a version compatible with the API used in `main.py`.
- If the run fails with `module 'mediapipe' has no attribute 'solutions'`, install:

```bash
pip install mediapipe==0.10.30
```

- If `sounddevice` fails to initialize, install PortAudio on macOS:

```bash
brew install portaudio
pip install sounddevice
```

## Notes

- The camera must be available and accessible.
- Keys are selected by tapping the index finger over the highlighted grid areas.
- The interface displays typed text and the system typing status.
# key1
