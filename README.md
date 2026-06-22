# Chatbot AIDA with NLP

A web-based AI Chatbot named AIDA (Artificial Intelligence Digital Assistant) built using Python, Natural Language Processing (NLP), and Deep Learning. The chatbot is trained on a custom dataset to recognize user intents and provide appropriate responses in real-time via a web interface.

## Key Features

* Custom Intent Recognition: Uses a predefined set of intents, patterns, and responses (configured in JSON).
* Natural Language Processing: Implements tokenization, stemming, and bag-of-words techniques using NLTK to process user input.
* Deep Learning Model: Built with PyTorch, featuring a Feed-Forward Neural Network to classify user queries.
* Web Integration: Served via a Flask backend, allowing users to interact with the chatbot through a web browser.
* High Accuracy Threshold: The bot only responds if the prediction probability exceeds 75%; otherwise, it gracefully handles unknown queries.

## Tech Stack

* Language: Python 3.x
* Deep Learning Framework: PyTorch
* NLP Library: NLTK (Natural Language Toolkit)
* Web Framework: Flask
* Data Format: JSON

## Project Structure

* app.py: The main Flask application script that handles web routing and real-time chat predictions.
* train.py: The training script that processes the data, trains the neural network, and saves the model weights.
* model.py: Defines the PyTorch Neural Network architecture (NeuraNet).
* nltk_utils.py: Contains core NLP utility functions for tokenization, stemming, and creating bag-of-words vectors.
* intents.json: The dataset file containing training patterns and bot responses.
* data.pth: The saved PyTorch model weights (generated after training).
* templates/: Directory containing the HTML web interface (index.html).

## Installation & Setup

1. Clone the repository:
   git clone https://github.com/Cmplex7/Chatbot-AIDA-with-NLP.git

2. Navigate to the project directory:
   cd Chatbot-AIDA-with-NLP

3. Install the required Python packages:
   pip install torch torchvision nltk flask numpy

4. Download the necessary NLTK data (Run this once in your Python console):
   import nltk
   nltk.download('punkt')

## Usage

Step 1: Train the Model
Whenever you update the `intents.json` file with new phrases or responses, you need to retrain the model.
   python train.py
This will generate or update the `data.pth` file.

Step 2: Run the Web Application
Start the Flask server to launch the chatbot interface.
   python app.py

Step 3: Chat with AIDA
Open your web browser and go to:
   http://127.0.0.1:5000/

## Author
Tran Thanh Dat (CmpleX7)
