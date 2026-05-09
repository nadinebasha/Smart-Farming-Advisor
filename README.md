# AI-Powered Smart Farming Advisor

An AI-powered smart farming system designed to assist farmers with crop disease detection and agricultural recommendations using multi-modal deep learning and Arabic NLP.

---

## Features
- Crop disease detection using uploaded images
- Multi-modal AI processing (image + environmental data + Arabic text)
- Arabic chatbot interaction and recommendations
- Context-aware disease prediction
- REST API communication between frontend and backend
- Local result storage and scalable modular architecture

---

## Technologies Used
- React Native
- Expo
- FastAPI
- Python
- EfficientNet-B3
- TensorFlow
- Deep Learning
- Computer Vision
- NLP

---

## Architecture
The system follows a client-server architecture:

- Frontend mobile application built with React Native and Expo
- Backend API developed using FastAPI
- EfficientNet-B3 used for image classification
- MLP model used for environmental metadata processing
- Fusion layer combines image and metadata features
- Arabic chatbot integrated for conversational interaction

---

## AI Pipeline
1. Image uploaded by user
2. Environmental data processed
3. CNN extracts image features
4. MLP processes metadata
5. Features fused into combined representation
6. Final disease prediction generated
7. Arabic chatbot explains results and recommendations
---

## Future Improvements
- Expand supported crop types
- Improve chatbot intelligence
- Optimize mobile inference speed
- Enhance dataset quality and diversity

---

## Team Project
Developed as part of an AI and Data Science academic project.