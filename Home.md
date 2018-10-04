# Python Basics

print 'Hello World'

i=4;

f=4.1;

b= True;

s= "This is String"


type(i) #int

type(f) #float

type(b) #boolean

type(s) #string

l=[3,2,1] # list


d = {'foo':1, 'bar':2.3, 's':'my first dictionary'}  # dictionary

print d;

print d['foo']


n= None

type(n) # Python's null type


print "Our float value is %s. Our int value is %s." % (f,i)  # Python is pretty good with strings

## #Functions
def add3(x):
    y = x + 3
    return y
using lambdas
square = lambda x: x*x


## #Loops
for e in l:
    print e

counter = 3
while counter < 10:
    print counter
    counter += 1
