# Movie-Recommandation
This project develops a machine learning model to predict car prices using features like brand, model, fuel type, and more. By applying supervised learning on historical data, it learns pricing patterns to estimate values for new cars, helping reduce negotiation inefficiencies and enhancing market transparency.

# 1. Business Objective
All entertainment websites or online stores have millions/billions of items. It becomes challenging for the customer to select the right one. At this place, recommender systems come into the picture and help the user to find the right item by minimizing the options.
Recommendation Systems in the world of machine learning have become very popular and are a huge advantage to tech giants like Netflix, Amazon and many more to target their content to a specific audience. These recommendation engines are so strong in their predictions that they can dynamically alter the state of what the user sees on their page based on the user’s interaction with the app.
The business objective for us is:
1.what is most frequent genre of movies released on Netflix?
2.Which has the highest votes avg column?
3.what movie got the highest popularity what's its Genre?
4.what movie got the lowest popularity what's its Genre?
5.which year has the most filmmed movies?


# 2. Modelling :
The following modelling approach was used in the project:
Loading & exploring the Movie and User ratings data
Creating User-Item Matrix, User-User and Item-Item similarity matrices for Movie Recommendations
Down EDA from above mention problems
The detailed analysis and model creation can be found in the .ipynb file.

# 3. Result
##### Q1:what is most frequent genre of movies released on Netflix?
 Ans: Drama genre is the most frequent genre in our dataset and has appered more than 14% of the times among 19 other genres.

##### Q2:Which has the highest votes avg column?
##### Ans:we have 25.5% of our dataset with popular votes(6520 rows) in Average 

##### Q3:what movie got the highest popularity what's its Genre?
 Ans: Spider-Man: No Way Home movie got the highest population and  Genres are Action,Adventure,Science Fiction.

##### Q4:what movie got the lowest popularity what's its Genre?
 Ans: The United States vs. Billie Holiday got the lowest popularity and Genres are Music,Drama,History.

##### Q5:which year has the most filmmed movies?
 Ans: 2020 year has the most filmmed movies

# Conclusions :
In this project, we learned the importance of Recommendation Systems, the types of recommender systems being implemented, and how to use matrix factorization to enhance a system.

We then built a movie recommendation system that considers user-user similarity, movie-movie similarity, global averages and matrix factorization. These concepts can be applied to any other user-item interactions systems.

We tried generating recommendations based on similarity matrix and Collaborative Filtering techniques.
