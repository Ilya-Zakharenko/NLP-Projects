# <center> **PROJECT: Semantic Text Search**  
*for ZAO "NORSI-TRANS"*

A project for solving the task of **semantic text search** in Russian using semantic text analysis methods. The goal is to build a system that takes into account not only exact word matching, but also the semantic meaning of words and phrases in documents. A web interface for manual system testing is also implemented.

## Description

The system searches for words or phrases in texts and estimates the probability of a match. The search is performed using a **`SentenceTransformer`** model trained on Russian text. The model converts texts into embeddings and computes similarity using **`cosine similarity`**. Search results are returned with accuracy and match probability.

## Project Structure

- **`app.py`**: Main script for the Flask application.
- **`model/`**: Directory containing saved models and embeddings.
- **`data/`**: Directory with source data for model training.
- **`templates/`**: HTML templates for the web interface.
- **`requirements.txt`**: List of dependencies to install.
- **`Dockerfile`**: Docker configuration for containerizing the application.
- **`README.md`**: Project documentation.

## Requirements

The project requires the following libraries and tools:

- Python 3.8 or higher
- Flask
- Sentence-Transformers
- scikit-learn
- pandas
- numpy
- pymorphy2 for lemmatization
- nltk for text processing
- Docker for containerization

## Installation

1. Clone the repository:

    ```bash
    git clone https://github.com/JarikDev/code_n_conquer.git
    cd code_n_conquer
    ```

2. Install the dependencies:

    ```bash
    pip install -r requirements.txt
    ```

3. Optional: To use Docker, build and run the container:

    ```bash
    docker build -t code_n_conquer .
    docker run -p 8081:8081 code_n_conquer
    ```

## Usage

1. Run the application:

    ```bash
    python app.py
    ```

2. Open your browser and go to:

    ```text
    http://127.0.0.1:8081
    ```

3. Enter the text and the phrase to analyze in order to get the search result and match probability.

4. To view model metrics, go to:

    ```text
    http://127.0.0.1:8081/metrics
    ```

## Features

- **Semantic Search**: Uses a model to search for a phrase in a text and calculate the match probability.
- **Search Metrics**: Displays precision, recall, and other model performance metrics.

## Metrics

The model quality metrics include:

- **Precision@5**: Precision among the top 5 retrieved matches.
- **Recall@5**: Recall among the top 5 retrieved matches.
- **MRR (Mean Reciprocal Rank)**: Mean reciprocal rank.
- **F1-Score**: Precision-recall balance for the top 5 matches.

## Stage Documentation

### 1. Data Preparation

The following steps were performed during data preparation:

- **Text Cleaning**: Converting all texts to lowercase, removing punctuation, and removing extra spaces.
- **Lemmatization**: The **`pymorphy2`** lemmatizer was used for Russian language processing. This brings words to their base form and improves search quality.
- **Embedding Generation**: The **`SentenceTransformer`** model is used to generate embeddings, or vector representations, for each document.

### 2. Training

The system uses a **`SentenceTransformer`** model trained on Russian text, **`ai-forever/sbert_large_nlu_ru`**, to generate embeddings. This makes it possible to efficiently analyze semantic similarity between the query and the documents.

- **Hyperparameters**:
  - **Model**: `ai-forever/sbert_large_nlu_ru`
  - **Similarity metric**: `cosine similarity`
  - **Embedding dimension**: 768, the default for the selected model

### 3. Validation

The model was validated using predefined queries and labels for relevant documents in order to calculate quality metrics:

- **Precision@5**: Search precision among the 5 most similar documents.
- **Recall@5**: Search recall among the 5 most similar documents.
- **MRR**: Mean reciprocal rank across all queries.
- **F1-Score**: Evaluation of the balance between precision and recall.

### 4. Deployment

A web interface was developed using **Flask** for system deployment. It allows users to:

- Enter text and a search phrase.
- Receive the search result with match probability.
- View model performance metrics.

## Experiment Informativeness

### Data Used

- Text data cleaned from punctuation and converted to lowercase was used for training.
- Validation query examples include phrases such as “weather for tomorrow”, “sports news”, and “conversation about health”.

### Models

- The **`SentenceTransformer`** model, `ai-forever/sbert_large_nlu_ru`, was used to generate text embeddings.

### Hyperparameters

- **Model**: `ai-forever/sbert_large_nlu_ru`
- **Similarity metric**: Cosine similarity.
- **Embedding dimension**: 768.
- **Matching threshold**: A match probability greater than 0.6 is considered a significant result.

### Evaluation Metrics

The model was evaluated using **Precision@5**, **Recall@5**, **MRR**, and **F1-Score**.

## Creating a Custom Dataset

1. Prepare a CSV file with columns containing text data. Make sure all texts are converted to lowercase and cleaned from punctuation.
2. Use the **`SentenceTransformer`** model to create embeddings and train the model.

## Testing

You can use **pytest** for testing:

```bash
pip install pytest
pytest