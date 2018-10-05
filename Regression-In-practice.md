train_data,test_data = sales.random_split(.8, seed = 0)  -> (seed = const integer) So that it split up in the same way.


Build the regression model

sqft_model = graphlab.linear_regression.create(train_data, target='price', features = ['sqft_living'])


Evaluate the simple model

print test_data['price'].mean()

print sqft_mode.evaluate(test_data)


Predictions look like

import matplotlib.pyplot as plt

%matplotlib inline

plt.plot(test_data['sqft_living'],test_data['price'],'.',

         test_data['sqft_living'],sqft_model.predict(test_data), '-')

-> dots represent the test data and the line represent the curve which we have generated for predictions

sqft_model.get('coefficeints')

-> Describe the constants in the curve.

Explore other features in the data

features = ['bedrooms', 'bathrooms', 'sqft_living', 'sqft_lot', 'floors', 'zipcode']

sales[my_features].show()

sales.show(view='BoxWhisker Plot', x='zipcode', y='price')


learning

my_features_model = graphlab.linear_regression.create(train_data, target='price', features = my_features)


print sqft_model.evaluate(test_data)

print my_feature_model.evaluate(test_data)


Apply learned model to predict prices

house1 = sales[sales['id'] == '53091010200']





