# Goal
The goal of this lab was to model to 2D motion of the projectiles with air resistance

# Overview 
The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.

## Function Warm-up
Before we started the lab, we warmed up with a quick function practice. We were looking at the course grade breakdown for our class and challenged to write a function that calculates your course grade.
 ### Function requirements
-list/ Array of grades
-weights for each category
 ### Function returns
-Course grade
```
# your function here
'''This function takes in the grades and weights'''
def Calculate(grades,weights):
  coursegrade = np.sum(grades*weights)
  return coursegrade

# create a list of grades
grades = np.array([90,80,90,80,90])
# create the list of weights
weights = np.array([.35,.15,.20,.10,.20])
# Feed the following array into your function
calc = Calculate(grades,weights)
# print out your course grade
# use a formatted print statement to print two decimal places
print(f"The overall course grade is {calc:.2f}")
```
## Projectile Motion 


## Air Resistance 

## Acceleration in x-direction and y-direction

## When to stop Approximating

## Plotting the Graphs

## Important Figures
