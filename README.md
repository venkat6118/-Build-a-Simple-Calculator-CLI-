# -Build-a-Simple-Calculator-CLI-
• Addition, subtraction, multiplication, division • Takes user input using input() • Uses if-else conditions for operations
print("Welcome to Simple Calculator!")
print("Select operation:")
print("1. Addition")
print("2. Subtraction")
print("3. Multiplication")
print("4. Division")

# User chooses the operation
choice = input("Enter choice (1/2/3/4): ")

# Predefined inputs
x = 6
y = 4

print("First number:", x)
print("Second number:", y)

# Perform operation using if-else
if choice == '1':
    result = x + y
    print("Result:", result)

elif choice == '2':
    result = x - y
    print("Result:", result)

elif choice == '3':
    result = x * y
    print("Result:", result)

elif choice == '4':
    if y != 0:
        result = x / y
        print("Result:", result)
    else:
        print("Error! Division by zero is not allowed.")

else:
    print("Invalid input! Please select a valid operation.")



Output:
Welcome to simple calculator
Select operation:
1.	Addition
2.	Substraction
3.	Multiplication
4.	Division
Enter choice (1/2/3/4): 1
First number: 6
Second number: 4
Result: 10
