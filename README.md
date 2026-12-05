# E-Government Services Automation

A Python-based desktop application that demonstrates how technology can support citizen interaction and automate selected e-government services through sentiment analysis, handwritten digit recognition, and facial expression analysis.

## Overview

The **E-Government Services Automation** project is an academic application developed using Python. It combines a graphical user interface with machine learning and natural language processing techniques to demonstrate different ways of processing citizen feedback and user inputs.

The application brings together multiple modules in one desktop interface.

## Features

- **Citizen Feedback Analysis:** Accepts citizen feedback and performs sentiment analysis on submitted text.
- **Sentiment Classification:** Uses a trained machine learning model to classify text sentiment.
- **Handwritten Digit Recognition:** Uses a CNN-based model to recognize handwritten digits.
- **Facial Expression Analysis:** Demonstrates facial expression detection using computer vision techniques.
- **Graphical User Interface:** Provides a desktop interface built with Tkinter.
- **Text Processing:** Uses NLTK for natural language processing tasks.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| GUI | Tkinter |
| Machine Learning | TensorFlow, Keras, Scikit-learn |
| Deep Learning | CNN |
| Natural Language Processing | NLTK |
| Data Processing | NumPy, Pandas |
| Data Visualization | Matplotlib |
| Computer Vision | OpenCV |
| Image Processing | Pillow |
| Model Storage | HDF5, JSON, Pickle |

## Project Structure

```text
E-Government-Automation/
│
├── EGovernment.py
├── run.bat
├── SCREENSHOTS.docx
│
├── models/
│   ├── _mini_XCEPTION.106-0.65.hdf5
│   ├── digits_cnn_model.json
│   ├── digits_cnn_weights.h5
│   ├── haarcascade_frontalface_default.xml
│   └── sentimentModel.pkl
│
└── testImages/
    ├── 2.png
    ├── 3.png
    ├── 4.png
    └── 7.png
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Aamnabegum/E-Government-Automation.git
```

### 2. Navigate to the project directory

```bash
cd E-Government-Automation
```

### 3. Create a virtual environment

```bash
python -m venv egov_env
```

Activate it on Windows:

```powershell
egov_env\Scripts\activate
```

### 4. Install dependencies

This project uses legacy versions of some machine learning libraries. Python 3.7 is the intended environment for the original dependency stack.

Install compatible versions of the required libraries:

```bash
pip install numpy==1.19.2
pip install pandas==0.25.3
pip install matplotlib==3.1.1
pip install keras==2.3.1
pip install tensorflow==1.14.0
pip install h5py==2.10.0
pip install pillow==6.2.2
pip install opencv-python==4.1.1.26
pip install protobuf==3.16.0
pip install scikit-learn==0.22.2.post1
pip install seaborn==0.10.1
pip install urllib3==1.22
pip install nltk==3.4.5
```

Note: Avoid installing `opencv-python` and `opencv-contrib-python` together in the same environment. Some dependencies may require compatibility adjustments depending on your Python and Windows setup.

### 5. Run the application

```bash
python EGovernment.py
```

## Machine Learning Models

The project includes pretrained model files used by its different modules:

- **Sentiment Model:** `sentimentModel.pkl`
- **Digit Recognition Model:** `digits_cnn_model.json` and `digits_cnn_weights.h5`
- **Facial Expression Model:** `_mini_XCEPTION.106-0.65.hdf5`
- **Face Detection:** `haarcascade_frontalface_default.xml`

Keep the `models` directory in the project root so the application can locate its model files.

## Learning Outcomes

Through this project, I explored:

- Integrating machine learning models into a Python desktop application.
- Applying NLP techniques to citizen feedback.
- Understanding CNN-based image classification.
- Working with OpenCV for image processing and facial expression analysis.
- Building GUI applications using Tkinter.
- Organizing pretrained models and application resources.

## Limitations

This project is an academic prototype intended to demonstrate selected automation concepts. It is not connected to live government databases or official government service APIs. Its predictions are dependent on the available pretrained models and should not be treated as authoritative decisions.

## Future Improvements

- Integrate secure APIs for selected government services.
- Improve sentiment classification accuracy.
- Enhance the user interface and accessibility.
- Add database integration for structured feedback management.
- Improve model performance and compatibility with modern Python libraries.

## Author

**Aamna Begum**

B.E. Information Technology | 2027

- GitHub: [Aamnabegum](https://github.com/Aamnabegum)
- LinkedIn: [Aamna Begum](https://www.linkedin.com/in/aamna-begum-07711a295/)

---

*Developed as an academic project to explore Python, machine learning, natural language processing, and computer vision in the context of e-government services.*
