# Emotion Detector

A Flask-based web application that analyzes text input and detects the underlying emotional tone. The application identifies five core emotions—anger, disgust, fear, joy, and sadness—and determines which emotion is most dominant in the given text.

⚠️ **Note**: This application uses IBM Watson NLP services that are only accessible  from the IBM Skills Network Cloud IDE environment provided in the Coursera course.

## Features

- **Real-time emotion analysis**: Submit any text and receive instant emotion scores
- **Multi-emotion detection**: Analyzes text across five emotional dimensions
- **Dominant emotion identification**: Automatically highlights the strongest detected emotion
- **Web interface**: Clean, user-friendly UI for text input and results display
- **REST API**: Programmatic access via the `/emotionDetector` endpoint
- **Input validation**: Graceful handling of invalid or empty text submissions

## Tech Stack

- **Backend**: Python, Flask
- **Frontend**: HTML, JavaScript
- **NLP**: Watson NLP / Embedded AI for emotion analysis
