# 1. Squares of even numbers and cubes of odd numbers
result1 = [n ** 2 if n % 2 == 0 else n ** 3 for n in range(1, 11)]
print("1.", result1)

# 2. Multiplication table
result2 = [[i * j for j in range(1, 4)] for i in range(1, 4)]
print("2.", result2)

# 3. Extract vowels from Python
result3 = [ch for ch in "Python" if ch.lower() in "aeiou"]
print("3.", result3)

# 4. ASCII values of ABC
result4 = [ord(ch) for ch in "ABC"]
print("4.", result4)

# 5. Uppercase alphabets A-Z
import string
result5 = [ch for ch in string.ascii_uppercase]
print("5.", result5)

# 6. Capitalize every word
result6 = [word.capitalize() for word in "hello world python".split()]
print("6.", result6)

# 7. Even or Odd
result7 = ["Even" if n % 2 == 0 else "Odd" for n in range(1, 11)]
print("7.", result7)
