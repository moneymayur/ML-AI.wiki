Recommendations should be adaptable

Solution 0: Popularity -> Rank by global popularity
              
                       -> No Personalization

Solution 1: Classification Model

info -> Classifier  -> Yes/No

Solution 2: Collaborative Filtering

Co-occurrence matrix

Jaccardf Similarity : Normalizes by popularity 

            purchased i&j/purchased i or j

Drawback : Only Current page matters -> Soln Weighted Average of the purchased items
    
context, user feature, product feature not used

Cold Start Problem -> What if new user arrives

Solution 3: Matrix factorization 


