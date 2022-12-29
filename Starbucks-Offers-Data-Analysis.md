**Starbucks Offers Data Analysis**
 ![](https://github.com/Vietnt1987/ds_project04/blob/main/p4_1.png)
# Project Definition
**1. Project Overview**

This data set contains simulated data that mimics customer behavior on the Starbucks rewards mobile app. 
Once every few days, Starbucks sends out an offer to users of the mobile app. 
An offer can be merely an advertisement for a drink or an actual offer such as a discount or BOGO (buy one get one free). 
Some users might not receive any offer during certain weeks.
Not all users receive the same offer, and that is the challenge to solve with this data set.

_**2. Data set input included**_

* portfolio.json — containing offer ids and meta data about each offer (duration, type, etc.)
* profile.json — demographic data for each customer
* transcript.json — records for transactions, offers received, offers viewed, and offers completed

**3. Problem Statement**

In this project i will resolve some question about dataset and lastly predict response user action on event like “offer view”, “offer completed” base on attributes of provided dataset. Some questions are:
* How distribution of user groups
* How customer react to offer
* Which gender most react to offer
* Which gender is the most in each age group.
* Which offer type is the most react

**4. Metrices**

To evaluate model performance, i plan to use the accuracy with K-Nearest Neighbors model. The reason is we will predict the response of customers to events which provided as classified items. In this case, K-Nearest Neighbors is the good choice to find out the results.

# Analysis
**5. Data Exploration**
* portfolio data has 10 rows, 6 columns with no null value. There are 3 offer_type bogo, information, discount. In this dataset, i would like to change id column name to offer_id for more meaning and link to transcript dataset later.
* profile data has 17000 rows, 5 columns with gender, income have null value. these null data can be remove because we don’t know real gender and incom of customers. we can add age_group column to classify age to multiple customer groups. This will make to have more accurate recommendations.
* transcript data has 306534 rows, 4 columns with no null value. value column is in json type. It should be separate to multiple columns included offer_id column to link with portfolio dataset.

# Methodology
**6. Data preprocessing**

**6.1.** Porfolio dataset have no null value. For better recommendations, i would like change id column to offer_id column to link with transcript dataset. 
Also, i want to create offer_name column for clearer meaning for recommendations.

**6.2.** profile dataset have null value and for purpose of statements above, there are 2 jobs to process:

* clean null value. in this case i will choose to remove rows with null value because there is not information about which gender, which income to fill in this case.

* add age_group column to table to separate people to multiple groups, which are good for recommendations.

**6.3. **transcript dataset have no null value. For better recommendations, i would like to get only customers who viewed and completed offer. 
So, in this dataset, there are some step to preprocessing:

* filter data to get only viewed and completed offer.

* separate value column to multiple columns included offer_id column to link with porfolio dataset

**6.4. **merge cleaned 3 dataset above to one dataset, clean merged dataset to start analysis

# Implement
**7. Data Visualization**

After cleaning and merging data, now i can have data visualization to answer my questions

* How distribution of user groups
![](https://github.com/Vietnt1987/ds_project04/blob/main/p4_2.png)

* How customer react to offer
![]( https://github.com/Vietnt1987/ds_project04/blob/main/P4_3.png)

* Which gender most react to offer
 ![](https://github.com/Vietnt1987/ds_project04/blob/main/P4_4.png)

* Which gender is the most in each age group.
![](https://github.com/Vietnt1987/ds_project04/blob/main/p4_5.png) 

* Which offer type is the most react
 ![](https://github.com/Vietnt1987/ds_project04/blob/main/P4_6.png)


**8. Modeling and prediction:**

In this project, we will predict response of customers to the events which are clasified. So we will choose KNeighborsClassifier model. To evaluate the model performance i use accuracy to see it's result.
# Results
**9. **Model Evaluation and Validation
For this dataset, to evaluate model performance, i plan to use the accuracy with K-Nearest Neighbors model. After that, i used SVC model to compare with this model. The result is below:
 ![](https://github.com/Vietnt1987/ds_project04/blob/main/P4-7.png)

So, the KNeighborsClassifier have better accuracy than SVC and we can use KNeighborsClassifier in this dataset.

**5. Conclusion.**
For the result above, now we can conclusion:
* user in the age from 41 to 60 is the most customers of Starbucks.
* Gender Male reacts the most.
* customer like view offer more than completed it.
* BOGO is the most offer people take care.
* In each group, gender Male alway reacts the most.

**6. Improvement.**
* We can use KNeighborsClassifier model but the accuracy still low. I think if we do better in cleaning data, the result maybe better.

