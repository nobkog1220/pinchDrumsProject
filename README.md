# Hand Gesture Drum Machine

Play virtual drums in real time using hand gestures detected through your webcam.
Pinch different fingers to play different drums, swipe to change drum kits.

## Features

- 6 drum sounds (kick, snare, hi-hat, open hi-hat, crash, tom) split across two hands
- 3 drum kits (Acoustic, 808, Trap) switched by left swiping
- Handedness awareness: left and right hands trigger different drums for the same gesture
- Real-time webcam input powered by MediaPipe hand landmarks
- Custom trained neural network for gesture classification

## Gestures

Each hand controls a different set of drums based on which finger pinches the thumb:

| Gesture | Left Hand | Right Hand |
|---------|-----------|------------|
| Index + thumb | Hi-hat | Snare |
| Middle + thumb | Open hi-hat | Kick |
| Ring + thumb | Crash | Tom |

The **rock hand + left swipe** gesture switches to the next drum kit (uses either hand).

## Requirements

- Python 3.10–3.12
- Webcam
- Windows, macOS, or Linux

## Setup

1. Clone the repo:

```
git clone https://github.com/nobkog1220/pinchDrumsProject
cd pinchDrumsProject
```

2. Create and activate a virtual environment:

Windows:
```
python -m venv .venv
.venv\Scripts\activate
```

macOS / Linux:
```
python -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```
pip install -r requirements.txt
```

This may take several minutes — TensorFlow is a large download.

4. Run the app:

```
python app.py
```

The webcam window will open. You may need to grant camera permission on first run.

## Controls

- **ESC** — exit the app
- **Pinch gestures** — play drums (see table above)
- **Rock hand + left swipe motion** — switch to next drum kit

## Project Structure

```
hand-drum-machine/
├── app.py                                    # Main application
├── model/
│   ├── keypoint_classifier/                  # Static gesture model (pinches)
│   └── point_history_classifier/             # Motion gesture model (swipes)
├── sounds/                                   # Drum samples organized by kit
│   ├── acoustic/
│   ├── 808/
│   └── trap/
├── utils/                                    # Helper modules
├── keypoint_classification.ipynb             # Training notebook for static gestures
└── point_history_classification.ipynb        # Training notebook for motion gestures
```

## Training Your Own Gestures

The classifier is trained on hand landmarks from MediaPipe. To train custom gestures:

1. Run `app.py` and press **`k`** to enter keypoint logging mode
2. Hold up your gesture and press a number key (0–9) to log it under that class
3. Update `model/keypoint_classifier/keypoint_classifier_label.csv` with your gesture names
4. Open `keypoint_classification.ipynb`, set `NUM_CLASSES` to your total class count, and run all cells
5. The new model is saved as `keypoint_classifier.tflite` and `app.py` will use it on next launch

For motion gestures (used for kit switching), the workflow is similar but uses mode **`h`** instead, and `point_history_classification.ipynb` for training.

## How It Works

1. **MediaPipe Hands** detects 21 landmarks per hand from the webcam feed
2. **Pre-processing** normalizes the landmark coordinates and computes thumb-to-fingertip distances
3. **A custom TFLite classifier** predicts the gesture class from the processed landmarks
4. **Edge detection logic** ensures each pinch triggers exactly one drum hit (no spam during held gestures)
5. **Pygame** handles audio playback

A second TFLite classifier independently processes 16-frame fingertip trajectories to detect motion gestures (used for kit switching).

## Credits

This project is built on top of [hand-gesture-recognition-using-mediapipe](https://github.com/kinivi/hand-gesture-recognition-mediapipe) by Kazuhito00 / kinivi. The original repo provided the foundational MediaPipe integration, dual-classifier architecture, and data logging pipeline.

This project extends the original with:

- Hand-aware drum mapping (left vs right hands trigger different sounds)
- Pygame audio integration
- Edge detection / state machines for clean drum hits
- A 5th gesture class for menu-mode actions
- Drum kit switching via motion gestures
- Feature engineering (thumb-to-fingertip distances) added to the keypoint classifier input

Original license preserved as `LICENSE_ORIGINAL`.

## License

[MIT](LICENSE) — feel free to use, modify, and share.

## Notes

- The trained models in this repo work best with the specific camera setup and hand poses used during training. For optimal accuracy, you may want to retrain with your own gesture samples.
- Sound samples are sourced from 99sounds.gumroad.com