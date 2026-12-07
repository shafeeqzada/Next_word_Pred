# Next Word Prediction using LSTM

## Project Overview
This project is a Next Word Prediction application built using Deep Learning and Natural Language Processing (NLP). It uses an LSTM (Long Short-Term Memory) neural network to predict the next word based on the input text.

The model learns word patterns and sequences from text data to generate context-based predictions.

## Technologies Used
- Python
- TensorFlow / Keras
- LSTM (Deep Learning)
- NumPy
- Streamlit

## Features
- Predicts the next word from user input.
- Uses text tokenization and sequence padding.
- LSTM-based language modeling.
- Interactive web interface using Streamlit.
- Real-time next-word prediction.

## Project Structure

```text
Next_Word_Prediction/
│
├── app.py
├── lstm_model.h5
├── tokenizer.pkl
├── README.md
└── requirements.txt
```

## Installation

1. Clone the repository:

```bash
git https://github.com/shafeeqzada/Next_word_Pred.git
```

2. Navigate to the project directory:

```bash
cd Next_Word_Prediction
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the Streamlit application:

```bash
streamlit run app.py
```

## How It Works

1. User enters a text sequence.
2. Tokenizer converts text into numerical sequences.
3. Padding ensures the input has the required length.
4. The trained LSTM model predicts the next word.
5. The predicted word is displayed in the Streamlit application.

## Model
The project uses an LSTM neural network trained on text sequences to learn contextual relationships between words and predict the next word.

## Future Improvements
- Improve prediction accuracy with larger datasets.
- Support longer text sequences.
- Experiment with GRU and Transformer architectures.
- Improve the user interface.

## Author
Shafiq Zada
Data Science & Machine Learning Enthusiast