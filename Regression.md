x- feature(co-variate/predictor/independent variable)

y- observation(/response/ dependent variable)


## Linear Regression
fw(x) = wo     + w1 x   => function parameterized by  w = (w0,w1)
     Intercept Slope

### Cost
RSS = Residual sum of squares

_Best solution will be the one with minimized cost W`_


### Higher Order effects
fw(x) = w0 + w1x + wx*x
Still linear regression 


Overfitting


How to choose model order/complexity -> Training/test split

Simulate Predictions

1. Remove some data point

2. Fit model on remaining (Training Set)

3. Predict held out data points(Test Set)


_Training Error decreases with increasing model order (i.e.power of x)_

_Test Error curve creates a parabola with increasing model order (i.e. power of x)_




Training Data --> featureExtraction --x--> ML model --y'--------------->
|                                                                |
|                                           w(input to ML model) |
|                                                                |
|                                                                |
|                                                                |
--------------------------------------->Quality Metric<-----------------
