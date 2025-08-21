# Flipkart Reviews Sentiment Analysis

This project analyzes customer reviews from Flipkart to determine sentiment (positive or negative) using machine learning and natural language processing techniques.

## Project Structure

- `flipkart_data.csv`: Contains Flipkart product reviews and ratings.
- `Review_Analysis.ipynb`: Jupyter notebook with all data analysis, preprocessing, visualization, and model training code.

## Features

- Loads and preprocesses review data (removes stopwords, lowercases text).
- Visualizes sentiment distribution and generates word clouds for positive reviews.
- Converts text to features using TF-IDF vectorization.
- Trains a Decision Tree classifier to predict review sentiment.
- Evaluates model performance with accuracy and confusion matrix.

## Requirements

- Python 3.x
- pandas
- numpy
- nltk
- scikit-learn
- matplotlib
- seaborn
- wordcloud

## How to Run

1. Install required packages:
   ```bash
   pip install pandas numpy nltk scikit-learn matplotlib seaborn wordcloud
   ```
2. Download NLTK stopwords:
   ```python
   import nltk
   nltk.download('stopwords')
   ```
3. Open `Review_Analysis.ipynb` in Jupyter Notebook or VS Code.
4. Run all cells to execute the analysis and view results.

## Data

- The dataset (`flipkart_data.csv`) should have at least two columns: `review` (text) and `rating` (numeric).
- Sentiment is labeled as positive (1) for ratings >= 4, and negative (0) otherwise.

## Results

- The notebook visualizes sentiment distribution, shows a word cloud for positive reviews, and displays model accuracy and confusion matrix.

## License

This project is for educational purposes only.
