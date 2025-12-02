Exercise 1: Create a simple tip calculator
# Ask for bill amount and tip percentage
# Display the tip amount and total formatted to 2 decimal places

# Your code here:
amount = int(input("Bill amount"))
print("Enter the Bill amount:",amount)
tip =int((2/100)*amount)
print(f"Tip amount will be {tip:.2f}")

Output :
Enter the Bill amount: 2000
Tip amount will be 40.00

####################################################################
# Exercise 2: Create a personalized greeting
# Ask for first name, last name, and favorite color
# Print a creative greeting using f-strings with all the information

# Your code here:
first="Ravi"
Last="sastri"
color="red"
print(f"Welcome Mr {str(first)}{str(Last)} and your favourite color is {str(color)}.")

Output:
Welcome Mr Ravisastri and your favourite color is red.


####################################################################
# Exercise 3: Create a list of 5 favorite movies
# Print the first movie, the last movie, and the third movie using indexing

# Your code here:
Movie=['kuzhi','3idiots','Bahubali','fast & furious']
print(Movie[1])
print(Movie[3])
print(Movie[2])

Output:
3idiots
fast & furious
Bahubali


####################################################################
# Exercise 4: Given a list of numbers from 0 to 9, print:
# - The first three numbers
# - The last four numbers
# - Every third number
# - The list reversed

# Your code here:
numberlist=[0,1,2,3,4,5,6,7,8,9]
print(numberlist[0:3])
print(numberlist[6:10])
print(numberlist[0:10:3])
print(numberlist[::-1])

Output:
[0, 1, 2]
[6, 7, 8, 9]
[0, 3, 6, 9]
[9, 8, 7, 6, 5, 4, 3, 2, 1, 0]


####################################################################
# Exercise 5: Ask the user to enter 3 fruits (one at a time)
# Store them in a list and then print:
# - The full list
# - The first fruit the user typed

# Your code here:

f1=str(input("enter first fruit"))
f2=str(input("enter second fruit"))
f3=str(input("enter third fruit"))
list=[f1,f2,f3]
print(list[0:4])
print(f1)

Output:
['Apple', 'Banana', 'citrus']
Apple
