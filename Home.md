# DATA 146 Extra Credit Investigation

Emily Riffer

## Introduction

The data that was explored in this report was a household survey from the West African country Liberia. It describes the demographic composition of the country with data that describes the location, size, weath, gender, age, and education of the people. There are 48,218 data points, each with the six characteristics listed above. For the location column there are 15 unique responses, listed as numbers from 1 to 15. The size column has 25 unique responses, ranging from 1 to 53. The wealth column has 5 unique responses, listed as numbers from 1 to 5 where 1 was the lowest wealth class and 5 was the highest. The gender column had two unique responses 1 and 2. The education column has 6 unique answers, 0, 1, 2, 3, 8, and 9, skipping 4-7, where 0 was no education and 9 was the highest. The age column has ages ranging from 0 to 99.

Below are histograms that show the distribution of the responses for each column of the data table. 

Location Histogram: !(https://github.com/ejriffer/DATA-146-Extra-Credit-Investigation/issues/1#issue-741061576)

Size Histogram: !(https://github.com/ejriffer/DATA-146-Extra-Credit-Investigation/issues/2#issue-741106944)

Age Histogram: !(https://github.com/ejriffer/DATA-146-Extra-Credit-Investigation/issues/4#issue-741109446)

Gender Histogram: !(https://github.com/ejriffer/DATA-146-Extra-Credit-Investigation/issues/5#issue-741109792)

Wealth Histogram: !(https://github.com/ejriffer/DATA-146-Extra-Credit-Investigation/issues/6#issue-741110116)

Education Histogram: !(https://github.com/ejriffer/DATA-146-Extra-Credit-Investigation/issues/3#issue-741109148)

The purpose of this report is to analyze this data and see if any classification models can be used to accurately predict what the education level of a given person is based on their responses in the other columns. Before any classification models were run on the data it was first split into testing and training groups using the sklearn train_test_split library, where the 50% of the data was used as training and the other 50% used as a testing set. A random state of 146 was used to ensure results could be repeated. The classification models that were run include Logistic Regression, kNN, Decision Tree Classifier, and Random Forest Classifier. The results were standardized using MinMaxScaler, RobustScaler, StandardScaler, and Normalizer all from sklearn's preprocessing library. 

## Logistic Regression

The first classification run on the data was a Logistic regression model and the accuracy of this model was 57.25% . Then different scaling techniques were used on the data to see if the accuracy of the Logistic regression model could be improved. First MinMaxScaler from sklearn was used, and the accuracy only improved by 0.01% to 57.26%. Then RobustScaler and StandardScaler were used and both caused no improvement in the model’s accuracy. The only scaling technique that caused a distinct improvement in the model’s accuracy was Normalizer. After Normalizing the data the accuracy of the model was improved to 64.6%


