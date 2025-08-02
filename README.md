# Fashion Product Recommendation System

## Overview
This project implements a **content-based recommendation system** for fashion products using a dataset from Flipkart (`flipkart_fashion_products_dataset.json`). It recommends similar products based on textual features like title, description, sub-category, brand, and product details.



## Features
- **Data Preprocessing**: Extracts and cleans text data (title, description, etc.) using regex and lemmatization.
- **Vectorization**: Uses `TfidfVectorizer` to convert text into numerical vectors.
- **Similarity**: Computes cosine similarity to find similar products.
- **Recommendation**: Suggests top 9 similar products based on a given product title.

## Dataset
- Source: `flipkart_fashion_products_dataset.json` (30,000 fashion products)
- Features used: `title`, `description`, `sub_category`, `brand`, `product_details` (e.g., Fabric, Pattern, Color)

## Thanks for Dataset
([aaditshukla/flipkart-fasion-products-dataset](https://www.kaggle.com/datasets/aaditshukla/flipkart-fasion-products-dataset?select=flipkart_fashion_products_dataset.json))

## Requirements
- Python 3.10+
- Libraries: `pandas`, `scikit-learn`, `nltk`
