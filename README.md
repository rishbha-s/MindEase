# MindEase — Mental Wellness Chatbot

## Overview

MindEase is a full-stack mental wellness application that integrates an NLP-based chatbot with educational resources, mood journaling, self-assessment questionnaires and guided mindfulness exercises.

The project combines neural network-based intent classification with web application development and persistent data management.

## Features

- NLP-based conversational chatbot
- 186 intent classes and 1,025 training patterns
- Word tokenization, lemmatization and spelling correction
- Context-aware conversations and confidence-thresholded responses
- User registration and authentication
- Persistent chat history
- Mood tracking and personal journaling
- Educational resources covering seven topics
- Two self-assessment questionnaires
- Four guided mindfulness exercises

## Chatbot Architecture

The chatbot uses a feedforward neural network for multiclass intent classification.

1. Preprocess text using NLTK tokenization and lemmatization.
2. Convert text into bag-of-words feature vectors.
3. Train a neural network on predefined intent classes.
4. Generate intent probabilities using softmax.
5. Select an appropriate predefined response based on the predicted intent and conversational context.

### Neural Network Configuration

- Dense layers: 256, 128 and 64 neurons
- ReLU activation
- Dropout: 0.4
- Softmax output layer
- Adam optimizer
- Categorical cross-entropy loss
- 300 training epochs
- Batch size: 10

## Technology Stack

- Python
- TensorFlow and Keras
- NLTK
- NumPy
- Flask
- SQLAlchemy and SQLite
- HTML, CSS and JavaScript
- Flask-Login and Bcrypt

## Repository Structure

- `ChatbotWebsite/chatbot/` — Intent classification and chatbot routes
- `ChatbotWebsite/journal/` — Mood journaling functionality
- `ChatbotWebsite/users/` — User authentication and account management
- `ChatbotWebsite/templates/` — Web application interfaces
- `ChatbotWebsite/static/` — Training data, styles and multimedia resources
- `ChatbotWebsite/models.py` — Database models
- `config.py` — Application configuration
- `create_db.py` — Database initialization
- `run.py` — Application entry point
- `requirements.txt` — Python dependencies

## Getting Started

Use Python 3.10 for compatibility with the original dependencies.

1. Clone the repository.
2. Create and activate a virtual environment.
3. Install dependencies using `pip install -r requirements.txt`.
4. Create a `.env` file containing a secure `SECRET_KEY`.
5. Initialize the database using `python create_db.py`.
6. Launch the application using `python run.py`.

The chatbot trains its neural network when saved model artifacts are unavailable.

## Limitations

The chatbot uses predefined intents and responses rather than a generative language model. Its intent classification performance has not been independently validated for clinical use.

MindEase is an educational wellness application and is not a substitute for professional mental healthcare, diagnosis or emergency support.
