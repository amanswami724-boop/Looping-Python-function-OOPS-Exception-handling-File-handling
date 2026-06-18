# Looping-Python-function-OOPS-Exception-handling-File-handling
1.  . Write a program that takes a list of numbers and prints all prime numbers in the list using loops. Do not use any built-in prime-checking 
     functions.

# numbers = [2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]
# primes = []

# for num in numbers:
#     if num <= 1:
#         continue

#     is_prime = True
#     divisor = 2
#     while divisor * divisor <= num:
#         if num % divisor == 0:
#             is_prime = False
#             break
#         divisor += 1

#     if is_prime:
#         primes.append(num)

# print("Prime numbers in the list:", primes)
   
    
    
# 2. Write a program that generates a multiplication table (1–10) in matrix format using nested loops.

# print("\n=== MULTIPLICATION TABLE (1-10) ===\n")

# # Print header row
# print("    ", end="")
# for j in range(1, 11):
#     print(f"{j:4}", end="")
# print("\n" + "-" * 48)

# # Nested loops to generate the multiplication table
# for i in range(1, 11):
#     print(f"{i:2} |", end="")
#     for j in range(1, 11):
#         product = i * j
#         print(f"{product:4}", end="")
#     print()

# print("\n=== END OF TABLE ===")


# 3. Write a user-defined function that accepts a list of integers and returns:
    ● Count of even numbers
    ● Sum of odd numbers
    ● Use loops and conditional statements inside the function.

# def analyze_numbers(numbers):
#     """
#     Analyzes a list of integers and returns:
#     - Count of even numbers
#     - Sum of odd numbers
#     """
#     even_count = 0
#     odd_sum = 0
    
#     # Loop through each number in the list
#     for num in numbers:
#         # Check if number is even
#         if num % 2 == 0:
#             even_count += 1
#         # Check if number is odd
#         else:
#             odd_sum += num
    
#     return even_count, odd_sum


# # Test the function
# print("\n=== ANALYZING NUMBERS ===\n")

# # # Test case:
# test_list_1 = [2, 3, 4, 5, 6, 7, 8, 9, 10, 11]
# even_count_1, odd_sum_1 = analyze_numbers(test_list_1)
# print(f"Input list: {test_list_1}")
# print(f"Count of even numbers: {even_count_1}")
# print(f"Sum of odd numbers: {odd_sum_1}")

 

# 4. Create a function that calculates simple interest.Use default arguments for rate and time. Demonstrate calling the function 
  using both positional and keyword arguments.

# def calculate_simple_interest(principal, rate=5, time=1):
#     """
#     Calculates simple interest using the formula: SI = (Principal × Rate × Time) / 100
    
#     Parameters:
#     - principal: Principal amount (required)
#     - rate: Interest rate per annum (default: 5%)
#     - time: Time period in years (default: 1 year)
    
#     Returns:
#     - simple_interest: Calculated simple interest
#     """
#     simple_interest = (principal * rate * time) / 100
#     return simple_interest


# print("\n=== SIMPLE INTEREST CALCULATOR ===\n")

# # 1.  
# print("1. Using positional arguments only:")
# si_1 = calculate_simple_interest(1000, 10, 2)
# print(f"   Principal=1000, Rate=10%, Time=2 years")
# print(f"   Simple Interest: {si_1}")

 

# print("\n=== END OF SIMPLE INTEREST CALCULATOR ===") 


# 5. Create a Student class with attributes: name, marks. Add a method to
  calculate grade based on marks. Create at least two objects and display their grades.

# class Student:
#     def __init__(self, name, marks):
#         self.name = name
#         self.marks = marks

#     def calculate_grade(self):
#         """Return a grade string based on marks (0-100)."""
#         m = self.marks
#         if m >= 90:
#             return "A"
#         elif m >= 80:
#             return "B"
#         elif m >= 70:
#             return "C"
#         elif m >= 60:
#             return "D"
#         else:
#             return "F"


# print("\n=== STUDENT GRADES ===\n")
# stu1 = Student("Aman", 92)
# stu2 = Student("Riya", 76)

# for s in (stu1, stu2):
#     print(f"Name: {s.name}, Marks: {s.marks}, Grade: {s.calculate_grade()}")


# # 7. Create a BankAccount class with private attributes for balance. Provide methods to deposit and withdraw money. Ensure balance cannot be accessed directly.

# class BankAccount:
#     def __init__(self, account_holder, initial_balance=0):
#         self.account_holder = account_holder
#         self.__balance = float(initial_balance)  # private attribute

#     def deposit(self, amount):
#         if amount <= 0:
#             raise ValueError("Deposit amount must be positive")
#         self.__balance += amount
#         return self.__balance

#     def withdraw(self, amount):
#         if amount <= 0:
#             raise ValueError("Withdrawal amount must be positive")
#         if amount > self.__balance:
#             raise ValueError("Insufficient funds")
#         self.__balance -= amount
#         return self.__balance

#     def get_balance(self):
#         # Public accessor method; direct access to __balance is not provided
#         return self.__balance


# print("\n=== BANK ACCOUNT DEMO ===\n")
# acc = BankAccount("Aman", 1000)
# print(f"Initial balance  : {acc.get_balance()}")
# acc.deposit(500)
# print(f"After deposit: {acc.get_balance()}")
# try:
#     acc.withdraw(2000)
# except ValueError as e:
#     print(f"Withdraw failed: {e}")
# print(f"Final balance: {acc.get_balance()}")


# 8. Division program that takes two numbers from the user and performs division. Handle Division by zero and Invalid input type exceptions.

# def safe_divide():
#     try:
#         a_str = input("Enter numerator: ")
#         b_str = input("Enter denominator: ")
#         a = float(a_str)
#         b = float(b_str)
#         result = a / b
#     except ValueError:
#         print("Invalid input: please enter numeric values.")
#     except ZeroDivisionError:
#         print("Error: Division by zero is not allowed.")
#     else:
#         print(f"Result of {a} / {b} = {result}")


# if __name__ == '__main__':
#     print("\n=== SAFE DIVISION ===\n")
#     safe_divide()


# 9. Write a program that:
● Creates a file
● Writes student data (name and marks)
● Reads and displays the content

def write_students_file(filename, students):
    """Write student data to a file. students is an iterable of (name, marks)."""
    with open(filename, 'w', encoding='utf-8') as f:
        for name, marks in students:
            f.write(f"{name},{marks}\n")


def read_students_file(filename):
    try:
        with open(filename, 'r', encoding='utf-8') as f:
            print(f"\nContents of {filename}:")
            for line in f:
                line = line.strip()
                if not line:
                    continue
                parts = line.split(',', 1)
                if len(parts) != 2:
                    print(f"  Invalid line: {line}")
                    continue
                name, marks = parts[0].strip(), parts[1].strip()
                print(f"  Name: {name}, Marks: {marks}")
    except FileNotFoundError:
        print(f"File not found: {filename}")


# 10. Write a program that reads numbers from a file and calculates:
     ● Total
     ● Average
     ● Handle the case if the file does not exist.

def compute_total_and_average(filename):
    try:
        nums = []
        with open(filename, 'r', encoding='utf-8') as f:
            for line in f:
                s = line.strip()
                if s == '':
                    continue
                try:
                    nums.append(float(s))
                except ValueError:
                    print(f"Skipping invalid number: {s}")

        if not nums:
            print(f"No valid numbers found in {filename}.")
            return

        total = sum(nums)
        average = total / len(nums)
        print(f"\nNumbers summary for {filename}:")
        print(f"  Total: {total}")
        print(f"  Average: {average}")

    except FileNotFoundError:
        print(f"File not found: {filename}")


if __name__ == '__main__':
    # Demo  
    students = [("Aman", 85), ("Riya", 92), ("Kriti", 78)]
    students_file = 'students.txt'
    write_students_file(students_file, students)
    read_students_file(students_file)
