Welcome to the Phys-250 wiki!
We reviewed different tasks in Google Colab using Python language.
We covered the following topics
-Import Modules ( dumpy and Matplotlib)
-Defining Variables
-Printing (Format Printing)
-Functions(Calling and Returning)
-For Loops
-While Loops
-Conditionals
-Basic Plotting(Matplotlib)
We ended doing a practice using conditionals inside functions; here is the function.
```python

def lucky7(test_value):
  '''Check if the input number is equal to 7 (and between 1 and 10) '''
  if test_value > 10:
    print(f"Value too high, Reject Input")
    return 99
  elif test_value < 1 :
    print(f"Value too low, Reject Input")
    return -99
  elif test_value == 7 :
    print(f"Lucky Guess")
    return 1
  else: 
    print(f"Not correct-better luck next time! Try another input")
    return 0

```
