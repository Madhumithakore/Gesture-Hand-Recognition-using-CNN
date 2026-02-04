# Hand Gesture Recognition

Hand gesture recognition using a CNN trained on grayscale hand images. The model is trained in `train.ipynb` and used for real-time webcam inference in `inferencing.ipynb`.

## Project Contents
- `train.ipynb`: trains the CNN and exports `recognizer.h5`
- `inferencing.ipynb`: loads `recognizer.h5` and runs real-time webcam inference with OpenCV
- `recognizer.h5`: pre-trained model output from training notebook
- `utils.txt`: quick install notes

## Dataset
This project uses the Leap Gesture Recognition dataset (10 gesture classes). The training notebook expects the Kaggle-style path:

```
../input/leapgestrecog/leapGestRecog/
```

Each gesture class is a folder under `00` to `09`, and the class labels are derived from the folder names.

## Setup
Install dependencies (from `utils.txt`):

```
pip install opencv-python-headless
pip install tensorflow
```

You may also need:

```
pip install numpy pillow matplotlib scikit-learn
```

## Train
Open and run `train.ipynb` to train a model. The notebook:
- loads images, converts them to grayscale
- resizes to `320x120`
- normalizes pixel values
- trains a CNN with 10 output classes
- saves the model as `recognizer.h5`

## Inference (Webcam)
Open and run `inferencing.ipynb` to run real-time predictions. It:
- loads `recognizer.h5`
- captures frames from the default webcam
- preprocesses frames to grayscale and `320x120`
- predicts and overlays the gesture label on the video feed

The label lookup is built from a local folder structure (see `inferencing.ipynb`):

```
D:\\mp\\00
```

Update that path to wherever your gesture-class folders live so labels match your dataset.

## Notes
- The training notebook references the Kaggle input directory. Adjust paths if training locally.
- The gesture label mapping uses folder names. Keep folder names consistent between training and inference.

