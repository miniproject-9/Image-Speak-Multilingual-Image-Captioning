# IMAGE SPEAK – Smart Captioning with AI

## Project Overview

IMAGE SPEAK is an AI-based image captioning system designed to generate descriptive captions for uploaded images and make visual information more accessible.

The project aims to provide multilingual captions and audio explanations to help users, including people with visual impairments, understand the content of images.

## Objectives

- Generate meaningful descriptions of images.
- Extract visual features using deep learning.
- Generate captions using sequence-based language models.
- Translate captions into different languages.
- Provide audio descriptions through multilingual Text-to-Speech.

## Proposed System Architecture

The proposed architecture combines:

- **ResNeXt:** Image feature extraction.
- **LSTM:** Sequential caption generation.
- **Google Translate API:** Caption translation.
- **Google Cloud Text-to-Speech:** Audio generation.
- **Flask:** Web application/API component.

## System Workflow

1. Image Upload – The user uploads an image.
2. Preprocessing – The image is resized and normalized.
3. Feature Extraction – Visual features are extracted.
4. Caption Generation – The system generates a textual description.
5. Translation – The caption is translated into the selected language.
6. Text-to-Speech – The translated caption can be converted into speech.
7. Output – The user receives a text caption and audio description.

## Technologies Referenced

- Python
- Deep Learning
- ResNeXt
- LSTM
- BLIP (shown in the working-flow diagram)
- Flask
- Google Translate API
- Google Cloud Text-to-Speech
- Flickr8k Dataset

## Applications

- Accessibility support for visually impaired users.
- Automated image description.
- Educational applications.
- Multilingual digital content accessibility.

## Project Documentation

The original project presentation is available here:

[Image Speak Project Presentation]([Image_Speak_Project_Presentation.pdf](https://github.com/miniproject-9/Image-Speak-Multilingual-Image-Captioning/tree/main))

## Team Members

- Manna Flora
- Sethrong Sangtam
- Asher Thomas
- Renil Mathew Chacko

**Project Domain:** Artificial Intelligence, Deep Learning, Computer Vision and Natural Language Processing.

*Note: This repository currently contains project documentation and presentation materials. The original source code and trained model files are not available in this repository.*
