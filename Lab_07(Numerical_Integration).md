# Numerical Integration 

# Goal
In this lab, the overall focus is to understand how to write functions that integrate under certain circumstances.We specifically want to see if our integration functions are comparable to the built-in integration functions in Python.  
# Overview 
The course of this lab is to use different techniques of estimating the area under the curve. We first work with the trapezoid integration method which is useful because it gives a more precise approximation than the rectangular method. The next part of this lab is to find the area under a half circle from two boundaries. We then want to find the normal distribution or the Gaussian distribution between two boundaries. After finding this different values we compare these answers to the built-in functions of python. We then finally use the Monte Carlo method to illustrate the area under the curve versus above the curve. 

# Trapezoid Integration Method
In this section we worked to write a function that would use the process of trapezoid integration. We called the function Trap that would take in the following inputs; y-value array, x-value array, and return the integral between the x boundaries.This function loops over the different x and y values of each trapezoid as we calculate the area underneath the curve.
```
def trap(x,y):
  Area = 0
  for i in range(1,len(x)):
    Area += 1/2*(y[i]+y[i-1])*(x[i]-x[I-1])
  return Area
```
# Area Under half-circle
To begin this part of the lab, we used knowledge we had previously mentioned in the pre-lab assignment. We had perviously found the are of the half-circle using the trapezoidal method. We did so by taking the formula we determined for the trapezoid method and plugging in x and y values according to which trapezoid we were finding under the graph. We then summed these trapezoids to find the total area under the curve.

## Y-values of circle
In colab, we needed to write a function to determine the y-values of the trapezoid. 
``` 
# write your function mycircle here
def mycircle(x,r=2):
  y = np.sqrt(r**2-x**2)
  return y 
```

## Calculate the Area using Integration
In order to calculate the Area, we need x-values since our function above determines the y-values. We set up the array of x values to range from -2 to 2 with 100 divisions. The 100 divisions essentially means will will sum 100 different trapezoids under the curve.We then want to use those x-values to find the corresponding y-values and use the tap function to calculate the final area under the curve. 
```
x = np.linspace(-2,2,100)

y = mycircle(x)

Area = trap(x,y)

print(f'The Area underneath the curve is {Area:.5f}')
```

## Determine the Accuracy
IN this section we wanted to take our answer and compare it to the actual value.We can use the equation for area under a half circle and using the radius of 2. The compare the two results using the percent error. Our percent error was extremely low. 
```
Actual = (1/2)*(np.pi)*(2**2)PercError = (abs(Actual+Area))/(Actual) *100print(f'The Percent Error is {PercError:.4f}')

output
The Percent Error is 0.1074
 ```

## Impact of spacing x-values
In this section we wanted to see the difference in our results when we implement 1000 trapezoids under the curve.We basically ran the exact same code except changing the 100 divisions to 1000 divisions.Our percent error is much lower since we are approximating much more precisely.
```
 x = np.linspace(-2,2,1000)
y = mycircle(x)
Area = trap(x,y)
print(f'The Area underneath the curve is {Area:.5f}')
Actual = (1/2)*(np.pi)*(2**2)
PercError = (abs(Actual+Area))/(Actual) *100
print(f'The Percent Error is {PercError:.4f}')

output
The Area underneath the curve is 6.28297
The Percent Error is 0.0034
```

# Integral of Gaussian distribution
The Gaussian distribution is extremely important to find the normal distribution of which shows which values are close to the mean or expected value. 

## Function to create integral
In this cell we wrote a function that calculates the Gaussian distribution which takes in the inputs; x(Average of a distribution), Sigma(the standard deviation of the distribution) and the mean which will return the normal distribution. 
```
def mygauss(x,mean,sigma):
  fx = 1/(np.sqrt(2*np.pi)* sigma)*np.exp((-1/2)*((x-mean)/sigma)**2)
  return fx
```
We then rode code to integrate over different ranges of sigma. We compared these values of the normal distribution to the expected answer. We compared our results by finding the percent error. 
This is the code for the range of (-Sigma, Sigma)
```
mean = 0
sigma = 1
x = np.linspace(-sigma,sigma,100)
fx = mygauss(x,mean,sigma)
guass1 = trap(x,fx)
print(guass1)
ActualG = 0.682
PercErrorG = (abs(ActualG+guass1))/(ActualG) *100
print(f'The Percent Error is {PercErrorG:.4f}')

output
-0.6826730329991482
The Percent Error is 0.0987
```
This is the code for the range of (-Sigma*2, Sigma*2)
```
mean = 0
sigma = 1
x = np.linspace(-sigma*2,sigma*2,100)
fx = mygauss(x,mean,sigma)
guass1 = trap(x,fx)
print(guass1)
ActualG = 0.682
PercErrorG = (abs(ActualG+guass1))/(ActualG) *100
print(f'The Percent Error is {PercErrorG:.4f}')

output
-0.9544703570623156
The Percent Error is 0.0493
```
This is the code for the range of (-Sigma*3, Sigma*3)
```
mean = 0
sigma = 1
x = np.linspace(-sigma,sigma,100)
fx = mygauss(x,mean,sigma)
guass1 = trap(x,fx)
print(guass1)
ActualG = 0.682
PercErrorG = (abs(ActualG+guass1))/(ActualG) *100
print(f'The Percent Error is {PercErrorG:.4f}')

output
-0.6826730329991482
The Percent Error is 0.0987
```
This is the code for the range of (-Sigma*2, Sigma*2)
```
mean = 0
sigma = 1
x = np.linspace(-sigma*3,sigma*3,100)
fx = mygauss(x,mean,sigma)
guass1 = trap(x,fx)
print(guass1)
ActualG = 0.682
PercErrorG = (abs(ActualG+guass1))/(ActualG) *100
print(f'The Percent Error is {PercErrorG:.4f}')

output
-0.9972920676269245
The Percent Error is 0.0293
```
# Use built-in python functions
I this part of the cell we turned to the built-in integrating functions of python to complete the integration were determined in parts 1 and 4. The built-in functions use Spicy to import all of the functions python provides. We then passed in the same information we used to calculate the integral under the curve.
This cell is the built-in function that determines the value in part 1.
```
# import scipy.integrate.trapezoid
import scipy as sp
# set up x and y arrays for the half circle
x = np.linspace(-2,2,100)
y = mycircle(x,2)
# call scipy.integrate.trapezoid to perform the integration
trapnum = sp.integrate.trapezoid(y,x)
# print your result and the expected answer in a formatted print statement
print(f'The result from the integration is {trapnum}and the expected answer is {Actual}')

output
The result from the integration is 6.276436078403619and the expected answer is 6.283185307179586
```
This cell is the built-in function that determines the value in part 4.
```
# import scipy.integrate.trapezoid
# set up x and y arrays for the gaussian
x = np.linspace(-sigma*3,sigma*3,100)
fx3 = mygauss(x,mean,sigma)
# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
guassnum = sp.integrate.trapezoid(fx3,x)
# print your result and the expected answer in a formatted print statement
print(f'The result from the integration is {guassnum}and the expected answer is {ActualG}')

output
The result from the integration is 0.997292067626924and the expected answer is 0.997
```
#Calculate area under the curve using Monte Carlo 
The Monte Carlo method of integration is a randomized sample of points that either fall below of above the curve. After performing this visual, the Monte Carlo method depicts what percentage of samples fall below the curve by taking the number of points under the curve and dividing by the total number of sample points. In this cell we wrote the function to plot the Monte Carlo method of the area under the half circle from part 1 of this lab. The function has an optional input named Visualize, when Visualize is equal to true, the function will then plot a scatter plot. The function should represent the points under the curve with blue circles and points above the curve with red circles. 
```
# your monte carlo function here
def mcintegrate(radius = 1, num = 1000, visualize = False):

  xrandom = np.random.uniform(-radius, radius, num)
  yrandom = np.random.uniform(0, radius, num)

  Below = yrandom <= mycircle(xrandom,radius)
  Above = yrandom > mycircle(xrandom,radius)

  AreaCircle = np.sum(Below) / num * (2 * radius ** 2)

  if visualize == True:
    plt.figure()

    # Plot the half circle
    x = np.linspace(-radius, radius, 100)
    plt.plot(x, mycircle(x), 'k-')

    # Plot points below and above the half circle
    plt.scatter(xrandom[Below], yrandom[Below], color='blue')
    plt.scatter(xrandom[Above], yrandom[Above], color='red')

  return AreaCircle
```
Then we run our Monte Carlo Integration as we pass in the same parameters used in part 1. 
```
# your code to calculate the area of a half circle using monte carlo
xVal = np.linspace(-2,2,1000)
yVal = mycircle(xVal)
AreaVal = trap(xVal,yVal)
AreaValMonte = mcintegrate(2,visualize = True)
```


