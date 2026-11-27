# Sign Language Image Recognition and Real-Time Speech Translator

A real-time American Sign Language (ASL) alphabet recognition system developed using Python, PyTorch, and OpenCV. The project uses a Convolutional Neural Network (CNN) to recognize hand gestures, convert them into text, and optionally read the generated text aloud using Text-to-Speech (TTS).

The system supports English alphabet recognition (`A-Z`) along with three control labels: `SPACE`, `DEL`, and `NOTHING`.

## ✨ Features

- **CNN-Based Gesture Recognition:** Classifies hand gesture images using a custom CNN architecture implemented with PyTorch.
- **Dataset Exploration:** Performs Exploratory Data Analysis (EDA) to examine class distributions and visualize image samples.
- **Image Preprocessing:** Resizes and normalizes input images before feeding them into the neural network.
- **Model Training and Evaluation:** Trains and evaluates the CNN using training, validation, and test datasets.
- **Overfitting Prevention:** Applies data augmentation, dropout, and learning-rate scheduling to improve generalization.
- **Real-Time Webcam Recognition:** Captures hand gestures through a webcam using OpenCV.
- **Text Generation:** Converts recognized gestures into text, with support for spaces and character deletion.
- **Text-to-Speech:** Converts finalized text into spoken output using `pyttsx3`.

## 🧠 Model Development

The project follows a complete machine learning workflow:

### 1. Data Analysis and Preprocessing

- Loading and exploring the labeled sign language image dataset.
- Analyzing class distributions and visualizing representative samples.
- Applying image preprocessing and normalization.
- Splitting the dataset into training, validation, and test sets.

### 2. CNN Architecture and Training

- Designing a custom Convolutional Neural Network with four convolutional layers.
- Implementing the model using PyTorch.
- Training with Cross Entropy Loss and the Adam optimizer.
- Experimenting with different model configurations and hyperparameters.
- Evaluating performance using Accuracy and Confusion Matrix.
- Applying Data Augmentation, Dropout, and learning-rate scheduling to reduce overfitting.

### 3. Real-Time Translation

- Capturing webcam frames using OpenCV.
- Detecting a predefined Region of Interest (ROI) for hand gestures.
- Preprocessing captured images and passing them to the trained model.
- Filtering predictions over time to reduce unstable recognition.
- Building text from recognized characters.
- Finalizing text sequences after inactivity and converting them into speech.

## 📊 Dataset and Evaluation

- **Dataset Size:** Approximately 87,000 images.
- **Number of Classes:** 29.
- **Recognition Categories:** English alphabet letters and control labels.
- **Evaluation Metrics:** Accuracy and Confusion Matrix.
- **Test Accuracy:** 99.94% (8,695 correct predictions out of 8,700 test images).

## 🛠️ Technologies and Libraries

- Python
- PyTorch
- OpenCV
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- pyttsx3
- Jupyter Notebook
- pytest

## 📁 Project Structure

```text
sign-language-translator/
├── models/
│   └── final_model.pth
├── notebooks/
├── reports/
├── src/
│   └── sign_translator/
│       ├── decoding/
│       ├── inference/
│       ├── speech/
│       ├── vision/
│       ├── app.py
│       ├── config.py
│       └── labels.py
├── tests/
├── main.py
└── pyproject.toml
```

## 🚀 Getting Started

### Prerequisites

- Python 3.11 or newer
- A working webcam
- A trained model file at `models/final_model.pth`

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/FDamirchi/sign-language-translator.git
   cd sign-language-translator
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```bash
   .venv\Scripts\activate
   ```

   Linux / macOS:

   ```bash
   source .venv/bin/activate
   ```

3. Install the project dependencies:

   ```bash
   python -m pip install --upgrade pip
   pip install -e ".[model,tts]"
   ```

### Running the Application

Run the application from the project root:

```bash
python main.py
```

Place your hand inside the displayed region of interest and hold the gesture until it is recognized.

Use the supported control gestures to insert a space or delete the previous character.

Press `Q` or `Esc` to exit the application.

## 🧪 Running Tests

Install development dependencies:

```bash
pip install -e ".[dev,model]"
```

Run the test suite:

```bash
pytest
```

## ⚠️ Limitations

The current implementation recognizes a fixed set of isolated alphabet and control gestures. It does not perform full sign language sentence translation or interpret sign language grammar, facial expressions, and motion-based signs.

Recognition performance may also be affected by lighting conditions, camera position, background, and hand placement.

## 🎯 Project Goals

This project was developed as part of an Artificial Intelligence course to gain practical experience in data analysis, deep learning, CNN architecture design, model evaluation, computer vision, and real-time AI application development.

## 👨‍💻 Team

Developed by a two-member team as part of the Artificial Intelligence course.

- Fatemeh Behzadi Dil
- Fatemeh Damirchi

**Course:** Artificial Intelligence - Spring 2026
