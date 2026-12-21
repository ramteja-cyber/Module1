## S Ramteja Pitani (Module1)


---

# 1. Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## Program

```python
# Conditional Statements in Python: Even or Odd Checker

a = int(input("Enter a number: "))

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

## Output

```text
Enter a number: 12
EVEN
```

## Result

Thus, the Python program to check whether a given number is even or odd using `if...else` statements was executed successfully and the output was verified.

---

# 2. Ex 1:Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## Program

```python
# Datatypes - Boolean Expression Evaluation in Python

a = (0 == True)
b = (False == False)
c = True + True
d = False + 9

print("a is", a)
print("b is", b)
print("c:", c)
print("d:", d)
```

## Output

```text
a is False
b is True
c: 2
d: 9
```

## Result

Thus, the Python program to evaluate and print boolean and arithmetic expressions involving `True` and `False` was executed successfully and the output was verified.

---

# 3. Datatypes-Character Literal in Python

## 🎯 Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

## 🧠 Algorithm
1. Print the character `'T'`.
2. Print the character `'a'`.

## Program

```python
# Datatypes - Character Literals in Python

print('T')
print('a')
```

## Output

```text
T
a
```

## Result

Thus, the Python program to print the character literals `'T'` and `'a'` was executed successfully and the output was verified.

---

# 4. 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## Program

```python
# Datatypes - Complex Number Creation in Python

a = int(input("Enter the real part: "))
b = int(input("Enter the imaginary part: "))

x = complex(a, b)

print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```

## Output

```text
Enter the real part: 3
Enter the imaginary part: 4
Complex number: (3+4j)
Real part: 3.0
Imaginary part: 4.0
```

## Result

Thus, the Python program to create a complex number from user input and display its real and imaginary parts was executed successfully and the output was verified.

---

# 5. Datatypes-Read and Print a String in Python

## 🎯 Aim
To write a Python program to read a string from the user and then print it.

## 🧠 Algorithm
1. Assign a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable.

## Program

```python
# Datatypes - Read and Print a String in Python

men_stepped_on_the_moon = input("Enter a string: ")
print(men_stepped_on_the_moon)
```

## Output

```text
Enter a string: Neil Armstrong
Neil Armstrong
```

## Result

Thus, the Python program to read a string from the user and print it was executed successfully and the output was verified.
