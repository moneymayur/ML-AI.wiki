# SFrames

import graphlab

Load tabular dataset

sf = graphlab.SFrame('people-example.csv')


### SFrames Basics

sf #we can view first few lines of the table


sf.head()


sf.tail()


### GraphLab Canvas


#Take any data structure in Graphlab create


sf.show() -> hosted to a url


graphlab.canvas.set_target('ipynb')  -> In the notebook


sf['age'].show(view='Categorical')

Inspect columns of dataset

sf['Country']

sf['age']

sf['age'].mean()

sf['age'].max()

Creating new columns in our SFrame

sf['Full Name'] = sf['First Name'] + sf['Last Name']

sf['age'] + 2

#Use the apply function to do an advance transformation of the data

sf['Country']

def transform_country(country):

          if country == 'USA':

               return 'United States'

          else:

             return country

transform_country('USA')

sf['Country']= sf['Country'].apply(transform_country)