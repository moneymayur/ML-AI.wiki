Break all reviews in sentences -> Select statements about Sushi -> Sentence Sentiment Classifier -> Average predictions

Classifier

Input -> Classifier Model -> Output Predicted class

Linear Classifier

have weights assigned with each word 

called linear classifier because output is weighted sums of input

Score = weighted count of words in the sentence.

Score >0 => positive

Score <0 => negative

Decision Boundary

line on which it is uncertian.

2 weights non zero =>line

3 weights non zero =>plane

more than 3 weights non zero => hyperplane

Classification errors and accuracy

error = #of mistakes/ Total # of sentences

accuracy = #of correct/ Total # of sentences

error = 1 - accuracy

We should be able to beat random guessing which =1/k where k being the weights

Majority class prediction

Types of mistakes

confusion matrix

Bias of the model -> even with infinite data test error will never go to 0

More complex model ex. bigrams will have less bias.
