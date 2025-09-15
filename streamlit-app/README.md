# Vehicle Damage Assessment using Deep Learning

This project provides a web-based application for classifying vehicle damage from images. Using a deep learning model built with **PyTorch** and a user-friendly interface created with **Streamlit**, users can upload an image of a car to identify the location and severity of damage.

![Application Screenshot](app_screenshot.jpg)

***

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Model Architecture](#model-architecture)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Usage](#usage)

***

## Overview

The goal of this project is to automate the initial assessment of vehicle damage, which is a crucial first step in the automotive insurance and repair industries. By leveraging a powerful computer vision model, this tool can quickly categorize damage into predefined classes, helping to streamline claim processing and repair estimation.

***

## Features

-   **Image-Based Classification**: Analyze and classify damage by simply uploading a vehicle image.
-   **Multi-Class Damage Detection**: Identifies both the location (front/rear) and type of damage (normal, breakage, crushed).
-   **Interactive Web Interface**: A simple drag-and-drop interface powered by Streamlit for ease of use.

***

## Model Architecture

The core of this application is a **Convolutional Neural Network (CNN)** based on the **ResNet50** architecture.

-   **Transfer Learning**: The model was fine-tuned using transfer learning from a ResNet50 model pre-trained on the ImageNet dataset.
-   **Dataset**: It was trained on a custom dataset of approximately 1,700 images.
-   **Target Classes**: The model classifies images into one of six categories:
    -   `Front Normal`
    -   `Front Crushed`
    -   `Front Breakage`
    -   `Rear Normal`
    -   `Rear Crushed`
    -   `Rear Breakage`
-   **Performance**: The model achieved a validation accuracy of approximately **80%**.

***

## Technology Stack

-   **Backend & Model**: Python, PyTorch
-   **Web Framework**: Streamlit
-   **Core Libraries**: Pillow, Pandas

***

## Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

-   Python 3.8 or higher
-   `pip` package manager

### Installation

1.  **Clone the repository (remember to replace with your actual URL):**
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    cd your-repository-name
    ```

2.  **Create and activate a virtual environment (recommended):**
    ```bash
    # For Windows
    python -m venv venv
    venv\Scripts\activate

    # For macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Streamlit application:**
    ```bash
    streamlit run app/main.py
    ```

***

## Usage

Once the application is running, open your web browser and navigate to the local URL provided by Streamlit (typically `http://localhost:8501`). From there, you can drag and drop a vehicle image onto the upload widget to receive a damage prediction.