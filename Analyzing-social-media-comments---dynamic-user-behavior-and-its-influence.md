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
 
![image](https://user-images.githubusercontent.com/44000865/89691270-20c53080-d926-11ea-8a6c-5baa9ba95fb3.png)

This gives a noticeably clear picture that lengthy post does not get more attention. As small posts are generating more comments. 

![image](https://user-images.githubusercontent.com/44000865/89691338-59650a00-d926-11ea-9a13-d1c6e739b0ad.png)

3 types of posts are present here. 1. Posts with low post share count and high comment volumes. 2. Both high comment volume and higher post share count. 3. More post share counts but few comments. 

![image](https://user-images.githubusercontent.com/44000865/89691394-81ed0400-d926-11ea-9b31-df11058ed045.png)

Initial 30 hours after the post generates more comments. The recent the better. 

![image](https://user-images.githubusercontent.com/44000865/89691490-ad6fee80-d926-11ea-843e-758d95792db3.png)

![image](https://user-images.githubusercontent.com/44000865/89691549-ced0da80-d926-11ea-8345-71df0c524e2a.png)


![image](https://user-images.githubusercontent.com/44000865/89691668-22dbbf00-d927-11ea-9545-08ba87806f9a.png)

Mostly two kind of posts. Some posts have maximum comments on the day it is posted, and other type has more comments after 3 days (final comments).

![image](https://user-images.githubusercontent.com/44000865/89692389-296b3600-d929-11ea-902b-f6cca4b95d19.png)


![image](https://user-images.githubusercontent.com/44000865/89692562-adbdb900-d929-11ea-965d-67d32fc9b7ed.png)

Second day has a slow growth in comments but its nowhere correlated to final day comments. As we can see on Y axis posts with more comments on final day but 0 comments on second day. 

![image](https://user-images.githubusercontent.com/44000865/89692658-efe6fa80-d929-11ea-8fe6-b58331a0e823.png)

Comments on 3rd day have better correlation with final comments than other days. Few posts in right have more comments on final day but comparatively less, total comments.

![image](https://user-images.githubusercontent.com/44000865/89692757-363c5980-d92a-11ea-861c-247723a2ecd0.png)


A comparison of net growth of comments between day 2 and 3 show how few posts(0 to -1000 on X axis) have generated more comments on 3rd day with respect to day 2 and many of the posts actually have generated more comments on day 2 than day 3.

![image](https://user-images.githubusercontent.com/44000865/89692847-65eb6180-d92a-11ea-8279-220684e54e97.png)


![image](https://user-images.githubusercontent.com/44000865/89692886-80bdd600-d92a-11ea-8b3a-859a85e5d97d.png)


# Exploratory analysis: Outlier treatment 
Outliers can drastically bias predictions but declaring an observation as an outlier based on a just one (rather unimportant) feature could lead to unrealistic inferences. So, we have collectively considered the features (X’s) using Cook’s Distance.
Only 142 observations out of 32759 found to be outliers. We are deleting them before the Linear regression model creation. 

![image](https://user-images.githubusercontent.com/44000865/89692943-b5ca2880-d92a-11ea-8149-80deab82e4ba.png)


# Insights from exploratory data analysis 
From this analysis here we have 3 important aspects that we are considering predicting the comments per post, Page engagement, post details and time by hour and weekday.
Page: 
It is observed that, many posts with higher Page likes are generating more comments, although there are exceptions. Post with higher page likes but extremely low comments.
Page category between 0 to 50, particularly these category pages have more comments. Pages with low page check ins shows higher comments. 
It is quite surprising that higher page engagement (page talking about) do not always ensures higher comments, as in our analysis we saw few posts have higher engagement and higher comments. 
Post: 
A lengthy post does not get user attention, as our analysis shows few comments generated or such post. The shorter the better. 
The higher the post share count, the greater the comments count. There was a growth, with few exceptions, where more share has not received more comments. 
Time: 
Initial 6 hours after the post published generated more comments and 1st two days or 48 hours are crucial to generate more than 60% of comments of a post. 
As maximum posts are published on Tuesday and Wednesday, it is observed that by Wednesday, Thursday, and Friday they generate maximum comments respectively. 

# Model building

In this report we will discuss various models and their performance. 
We have a data preprocessed data set. These are the total 42 variables in our data set.ID and “Post promotion status” is deleted. “Base time interval” is the new derived variable and “Comments” is our target variable.
### All variables of our data set.

















