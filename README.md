# Fire Detection System

A real-time fire detection system built with OpenCV that analyzes video footage to detect fire based on color patterns and triggers an audio alarm when fire is detected. This project was developed as an academic assignment focused on computer vision concepts.

## Overview

The system processes video frame-by-frame, converts each frame to the HSV color space, and applies color thresholding to isolate fire-like colors (red/orange tones). When the amount of detected fire-colored pixels exceeds a set threshold, the program triggers an audio alarm to alert the user.

## Real-World Applications

This type of system could be integrated with existing security or surveillance cameras to provide early fire detection in homes, offices, or industrial settings. Automated, real-time monitoring like this can help reduce response time and potentially prevent small fires from escalating into larger, more dangerous situations.

## How It Works

1. Reads video input frame by frame using OpenCV
2. Applies Gaussian blur to reduce noise
3. Converts frames from BGR to HSV color space for more reliable color detection
4. Creates a color mask to isolate fire-colored regions (red/orange range)
5. Counts the non-zero (fire-colored) pixels in the mask
6. If the pixel count exceeds a threshold, it flags a fire detection and plays an alarm sound in a separate thread (so the video doesn't freeze while the sound plays)
7. The alarm resets once fire is no longer detected, allowing it to re-trigger if fire reappears

## Tech Stack

- **Python**
- **OpenCV** — video processing and color detection
- **NumPy** — array and color range handling
- **Playsound** — audio alarm playback
- **Threading** — runs the alarm sound without blocking the video feed

## Installation

1. Clone this repository:
```bash
git clone https://github.com/Karam-dev9/fire-detection-system.git
cd fire-detection-system
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```
## Troubleshooting

If you encounter issues with audio playback, try installing a specific version of `playsound`:
```bash
pip install playsound==1.2.2
```
## Usage

Open and run `Fire_Detection.ipynb` using Jupyter Notebook or an editor that supports notebooks (such as VS Code):

```bash
jupyter notebook "Fire_Detection.ipynb"
```

By default, the program reads from a pre-recorded video file (`vid.mp4`). To use a live webcam feed instead, uncomment the webcam line in the code and comment out the video file line:

```python
# video = cv2.VideoCapture("vid.mp4")
video = cv2.VideoCapture(0)
```

Press `q` at any time to stop the program.

## Files

| File | Description |
|------|--------------|
| `Fire_Detection.ipynb` | Main notebook that runs the fire detection system |
| `vid.mp4` | Sample video used for testing detection |
| `beep.mp3` | Alarm sound played when fire is detected |
| `requirements.txt` | Python dependencies needed to run the project |

## Notes

- Detection is based on color thresholding (HSV range), so accuracy can vary depending on lighting conditions and video quality.
- The fire-color threshold (`lower`/`upper` HSV values) can be adjusted in the code to fine-tune detection sensitivity.

## Limitations

- Detection relies on color thresholding, so any red/orange object or lighting (such as sunsets, red clothing, or warm-toned lighting) can trigger false positives
- Performance is sensitive to lighting conditions and video quality
- The system does not distinguish between actual fire and fire-colored objects, since it has no understanding of motion, heat, or smoke patterns

## Future Improvements

- Add a buffer/cooldown period to prevent the alarm from rapidly toggling on flickering detections
- Improve detection accuracy using a trained model instead of color thresholding alone
- Add visual on-screen alerts in addition to the audio alarm
