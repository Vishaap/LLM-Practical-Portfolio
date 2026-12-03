# Lab 1 - Traditional Machine Learning-based Sentiment Analysis

**Platform:** Google Colab
**Languages and libraries:** Python, pandas and scikit-learn
**Data:** labelled sentences from the IMDb dataset (`imdb_labelled.txt`) – UCI Sentiment Labelled Sentences

## Objective

It is to build a Sentiment Analysis system and assess the effectiveness of Logistic Regression and Linear SVM models using both Bag-of-Words and TF-IDF feature methods.

# Implementation

IMDb data, comprising of **1,000** movie reviews was initially imported and analysed. There were no null values in the data and 3 identical rows were deleted, leaving **997** reviews (499 negative, 498 positive).

Analysis such as sentiment balance, review length as well as example reviews were conducted. Most words had lower-cased writing and punctuation substituted for spaces. Excess white space was also removed. Stratified sampling was then applied to generate a training set of **797 reviews** and test set of **200 reviews** (100 from each sentiment category).

Bag-of-Words and TF-IDF feature methods were developed. Both were fit to the training data and then applied to the test set. Both resulted in vectors of **2,622** features. Logistic Regression and Linear SVM models were then trained using each methodand performance metrics were analysed for each of them. Furthermore, the classification report and confusion matrix of the most effective model were analysed. Finally, the model’s prediction method was trialled on a small number of new sentences.

## Results

In this instance, the **Logistic Regression model with TF-IDF** features demonstrated the best F1-score (**0.8095**) and had an accuracy of **80.00%** on the test set.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression (TF-IDF) | 0.8000 | 0.7727 | 0.8500 | 0.8095 |
| Linear SVM (TF-IDF) | 0.7750 | 0.7570 | 0.8100 | 0.7826 |
| Logistic Regression (BoW) | 0.7700 | 0.7547 | 0.8000 | 0.7767 |
| Linear SVM (BoW) | 0.7450 | 0.7426 | 0.7500 | 0.7463 |

As shown by the confusion matrix below, the Logistic Regression model with TF-IDF features successfully recognised **75 negative** and **85 positive** reviews. But there were 25 negative reviews marked as positive and 15 positive reviews as negative.

![Confusion matrix for Logistic Regression with TF-IDF](screenshots/confusion_matrix.png)

Further visualisations produced in the notebook include:

- [Sentiment label distribution](screenshots/sentiment_distribution.png)
- [Review length distribution](screenshots/review_length_distribution.png)

Full code, results, model analysis and new sentence modelling can be seen in the [Lab 01 notebook](notebooks/Lab_01_Sentiment_Analysis.ipynb).

## Observations and challenges

The cleansed data was very close to being equally distributed between negative and positive reviews (499 and 498 respectively). Median and mean review lengths were **12** and **14.4** words respectively. The longest review was **71** words.

Positive and negative reviews both commonly referenced 'movie' and 'film', which are descriptive in nature. However, there were also variations in word choice. Positive reviews frequently referenced 'good', 'great' and 'best'. Negative reviews often mentioned 'bad', 'not', 'no' and 'plot'.

During my initial attempt, I experienced an issue importing the data. Some reviews incorporated quotation marks and, by default, pandas interprets these as special characters. Consequently, not all rows were read accurately and only 748 were successfully loaded into the notebook. I addressed this by specifying 'quoting=csv.QUOTE_NONE' which enables the notebook to recognise quotation marks as standard characters. Using this method, all 1,000 reviews were correctly imported. I then re-executed the notebook and updated the results accordingly.

Furthermore, the word frequency analysis included ‘s’ and ‘t’. This is due to the transformation of contractions (such as "don't") to "don t" as apostrophes are substituted for spaces. Although scikit-learn’s default ‘token pattern’ doesn't includr single letter tokens, these characters are still present in manually conducted word frequency analysis. Whilst separate words such as "not" and "no" are retained, the negation aspect of contractions is not very consistently recognised. As noted above, I decided not to amend my pre-processing steps and to only keep it documented, following my analysis.

Alongside the quotation mark issue, I implemented a couple of other data related amendments. Firstly, I employed the "df.drop_duplicates(inplace=True)" command without re-allocating the resulting output to the variable "df" as this produces a "None" value. Secondly, I converted punctuation to spaces so that adjacent words would not be merged together. Thirdly, for my word frequency analysis I compiled my own, limited stop word list. As a results, keywords such as "not" and "no" could be retained in my analysis. However, this stop word list was not used to pre-process data for modelling.

As previously mentioned, the most effective model in this instance was the Logistic Regression model with TF-IDF features. It had an accuracy of 80.00%. This outperformed the Linear SVM model with TF-IDF features (77.50%). This is only thr result obtaines for this specific dataset and configuration. It does not therefore prove that one model will always be more effective than another.

This model successfully recognised **85% of positive** and **75% of negative** reviews. Thus, it was more successful at recognising positive reviews within this test set. Recognition rate differences such as this, are demonstrated by both the classification report and confusion matrix.

Whilst model selection was based on test set F1-scores, both model selection and performance analysis were therefore undertaken on the same dataset. Ideally, a further validation set or cross-validation approach should be used for model selection in future; again ensuring that the final test set remains unaltered.

New sentence modelling served merely as a rudimentary way of verifying that the model’s prediction method could recognise and allocate both positive and negative labels. However, as many of the sentences analysed were not movie reviews, this is not further performance analysis of the model on external IMDb data.

## Conclusion

TF-IDF out-performed the Bag-of-Words method for both models. The Logistic Regression model with TF-IDF features was the most effective, with an accuracy of **80.00%** and F1-score of **0.8095**. It was more successful at recognising positive reviews. These results should though be considered alongside the test set model selection and contractions processing issues highlighted above.

# Learning outcomes

- How to import, analyse and delete duplicate entries from labelled textual data.
- Way of assessing the effectiveness of different feature methods (Bag-of-Words and TF-IDF) alongside different modelling approaches (Logistic Regression and Linear SVM).
- Understanding model effectiveness analysis using accuracy, precision, recall, F1-score and a confusion matrix.
- How quotation marks, punctuation and contractions can influence data pre-processing and word frequency analysis.

# Reproducibility

The code is written in a way that the notebook intially searches for a "data/imdb_labelled.txt" file. If this is not found, Google Colab requests that a file be uploaded. To replicate the results presented, the same 1,000 row IMDb labelled sentences file should be used. Following deletion of the 3 duplicate entries, the notebook should then comprise 997 reviews.

Finally, a Colab cell zips the contents of the `results/` folder. This should be executed after the relevant visualisation cells so that images can be extracted and placed in the `results/` directory of the repository. These images should then be committed to ensure that the hyperlinks to them above are functional on GitHub.


## References

Kotzias, D. (2015). *Sentiment Labelled Sentences* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C57604

Kotzias, D., Denil, M., de Freitas, N., & Smyth, P. (2015). From group to individual labels using deep features. *Proceedings of the 21st ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, 597–606.

Scikit-learn documentation: [CountVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html), [TfidfVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html), [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) and [LinearSVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.LinearSVC.html).