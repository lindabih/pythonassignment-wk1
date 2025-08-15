# pythonassignment-wk1
wk1 assignment

# Simple calculator program

# Get user input
num1 = float(input("Enter the first number: "))
num2 = float(input("Enter the second number: "))
operation = input("Enter an operation (+, -, *, /): ")

# Perform calculation
if operation == '+':
    result = num1 + num2
    print(f"{num1} + {num2}")
elif operation == '-':
    result = num1 - num2
    print(f"{num1} - {num2}")
elif operation == '*':
    result = num1 * num2
    print(f"{num1} * {num2}")
elif operation == '/':
    if num2 != 0:
        result = num1 / num2
        print(f"{num1} / {num2}")
    else:
        print("Error: Division by zero is not allowed.")
else:
    print("Invalid operation. Please enter +, -, *, or /.")
