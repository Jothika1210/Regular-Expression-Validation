# Regular-Expression-Validation
import re

phone = input("Enter phone (XXX-XXX-XXXX): ")
phone_pattern = r"^\d{3}-\d{3}-\d{4}$"

if re.match(phone_pattern, phone):
    print("Phone number is valid!")
else:
    print("Invalid phone number!")

password = input("Enter password: ")
password_pattern = r"^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$"

if re.match(password_pattern, password):
    print("Strong password!")
else:
    print("Weak password!")
output
File Content:
 Python is easy to learn.
File handling is important.
Practice makes perfect.

Lines: 3
Words: 12
Characters: 77
Python count: 1

