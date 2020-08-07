Welcome to the SocialMediaAnalytics wiki!

# INTRODUCTION 
 
The leading trends towards the Social Networking has drawn high public attention from past ‘two’ decades.  For both small businesses and large corporations, social media is playing a key role in brand building and customer communication.   
### EXPECTAION FROM THIS PROJECT: 
In this project, we are exploring the highly dynamic behavior of users towards Facebook posts. The goal is to predict how many comments a user generated posts is expected to receive in the given set of hours.  
# BUSINESS OPPORTUNITY:  
According to the recent research it is observed that “user generated content” on Facebook drives higher engagement than commercial ads. In this project we are analyzing the comments for each user generated content with respect to time in hours and days, which will help the organization find out the right time to post an Ad for an event.  
For this we need to understand how the Facebook algorithm works. The Facebook algorithm controls the ordering and presentation of posts, so users see what is most relevant to them. The takeaway from these efforts is that “likes,” comments and any other form of engagement are all valuable currency for brands who want to be relevant to their customers.  
For example, if we need to attract people for a musical event in the city planned for this weekend, when to post and what should be post matters a lot. It needs to reach a lot of people in short time and Ad needs to be short too.  
In case we are organizing charitable event at the end of summer, our post needs to have many details and need to know sentiments and estimate from count, on an average how many people may join us. Maybe we need advertisement for a long time, that analysis help.   
### Constraints
We do not have the post content details, clarifying its subject matters. It is a video or image, which can be more specific for analyzing about user generated content what drives higher comments.
   
# Exploratory data analysis 
The data set used is a ‘Facebook comment volume’ record captured over the period containing 32,759 rows and 43 variables. Out of 43 variables we have 1 target variable comments which specifies the number of comments in each post. Rest 42 are predictor variables.   

![image](https://user-images.githubusercontent.com/44000865/89689483-1e60d780-d922-11ea-88e5-df1a60b3704a.png)


![image](https://user-images.githubusercontent.com/44000865/89689568-4cdeb280-d922-11ea-924f-fe00f80ac961.png)

The above tables show the data type and variable names. The 1st table describes the total observation details. The same table is in graphical representation figure (next page) visual inspection. 

![image](https://user-images.githubusercontent.com/44000865/89689704-962f0200-d922-11ea-94f2-3a8377725706.png)

# Exploratory analysis: Removal of unwanted variables 
ID: This is just reference to each post ID, and this is not significant for predicting comments. Post promotion status: This is categorical but with constant value 0 for all.  These two are removed from our data set and future analysis.
# Exploratory analysis: Univariate analysis

![image](https://user-images.githubusercontent.com/44000865/89689918-050c5b00-d923-11ea-8145-fcf296163782.png)

Boxplot and histogram show the presence of many outliers and data is highly right skewed.

![image](https://user-images.githubusercontent.com/44000865/89690072-4dc41400-d923-11ea-83ac-fefdc7882834.png)

The above graphs show the right skewed distribution of data in all features and variables. 

Distribution of two categorical variables. This shows Wednesday, Tuesday, and Friday most of our content are posted. So, these days followed by Thursday, Wednesday and Saturday are most of base time are computed. 

![image](https://user-images.githubusercontent.com/44000865/89690188-8e239200-d923-11ea-93ae-8ccd79540473.png)


### Exploratory analysis: Missing Value treatment
As most of our data is right skewed, so for missing value treatment I have applied Central limit theorem and imputed missing values with mode for all variables, except for CC5. This is a difference between CC2 and CC3. 
### Exploratory analysis: Addition of new variables
“Base time intervals” is a derived time interval feature from “Base time” feature. We have base time from 0 to 72 hours, we have split it into 12 intervals 6 hours in each. 
### Exploratory analysis: Correlation matrix 
The features from 5 to 29 are redundant shows and high colleanirity. 

![image](https://user-images.githubusercontent.com/44000865/89690340-e3f83a00-d923-11ea-8033-fa9a257161e1.png)


what happens in variables other than feature ones 

![image](https://user-images.githubusercontent.com/44000865/89690471-2f124d00-d924-11ea-9c91-04aa69a9813f.png)


# Exploratory analysis: bivariate analysis
3 categories are observed here. 1. In some posts the page likes are high, and comments are also high.  2. Page likes are high, but comments are low. 3. Very few posts are having few likes but more comments. 

![image](https://user-images.githubusercontent.com/44000865/89690777-f32bb780-d924-11ea-874c-0a209c21ad95.png)

![image](https://user-images.githubusercontent.com/44000865/89690923-51f13100-d925-11ea-8c8b-77c55cc2301a.png)

It is surprising to see here when page check-ins are low in number, we have observed high comments. 

![image](https://user-images.githubusercontent.com/44000865/89690984-78af6780-d925-11ea-9a60-11b67ce2cea5.png)

No patterns here. Very few posts have higher comments with more page talking about or page engagement. Many posts have few comments but higher engagements. 

![image](https://user-images.githubusercontent.com/44000865/89691054-a4325200-d925-11ea-871d-28f15d4ba254.png)

Page category between 0 to 50 have more comments generated on posts. 















 

 
 
Details of features and variable type  
 








