Financial News Sentiment Analysis

This is my final project for DATASCI 507 at the University of Michigan. I wanted to explore how different machine learning models perform when classifying financial news into bearish, bullish, and neutral categories.

I used the Twitter Financial News Sentiment dataset from Hugging Face, which contains 9,543 training samples and 2,388 validation samples.

https://huggingface.co/datasets/zeroshot/twitter-financial-news-sentiment

I first checked the data for missing values, duplicates, and overlapping texts. I then removed URLs and explored the sentiment distribution, text length, and frequently occurring words.

For classification, I trained Logistic Regression and Multinomial Naive Bayes using TF-IDF features. I also used a pretrained FinBERT model without additional fine-tuning.

Logistic Regression achieved an accuracy of 81.11% and a macro F1-score of 0.7053. Naive Bayes achieved an accuracy of 77.64%, while FinBERT achieved 71.57%.

Although Logistic Regression performed best overall, FinBERT was better at identifying bearish and bullish texts in terms of recall. I also compared the prediction time and examined misclassified examples to understand the limitations of each model.

The notebook contains the data analysis, model training, evaluation, and visualizations. The figures and prediction results are also included in this repository.

To reproduce the results, open Financial_Sentiment_Analysis.ipynb in Jupyter Notebook, install the required packages, and run the cells in order.

DATASCI 507, Fall 2026
