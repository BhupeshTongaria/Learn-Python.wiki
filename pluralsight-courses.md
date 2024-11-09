---

# Python Packages
**Python package created**: [learn-python-package-bhupesh](https://pypi.org/project/learn-python-package-bhupesh/)

---
```
Python Tutorials : Pluralsight
- Learnt about global and local installations  of Python
- How Python uses the .exe file 
- Use Python in Bash , cmmand proompt  
- how to run Python scripts using bash directly , the calculator example . [baiscially creating an exuctabel of python itself , which is called in bash using the command 'python file.py']
1. Run Python and Explore Data Types
created programs for age calculor and Tax calculator 
primitive data types : int, string ,float 
-Keywords: 
Arguments : the arguments i am passing int he function : for ex: in print (A): A is the argument si am passing [and print is the built in Python fucntion called in this instance ]

2. Python packages and Data structures 
Packages: Modules designed to be Imported and resued in other pyhton  files 
-differnet types of naming conventions : camel(myName) ,snake(_), kebab(name-my)
```

# Data Structures in Python

Here's a table in Git wiki format that outlines the differences between lists, tuples, and sets in Python:

---

## Differences Between Lists, Tuples, and Sets

| **Feature**            | **List**                                  | **Tuple**                                  | **Set**                                |
|------------------------|--------------------------------------------|--------------------------------------------|----------------------------------------|
| **Mutability**         | Mutable (can be modified)                 | Immutable (cannot be modified)             | Mutable (elements can be added/removed, but elements themselves must be immutable) |
| **Order Preservation** | Ordered                                   | Ordered                                   | Unordered                             |
| **Duplicates**         | Allows duplicate elements                 | Allows duplicate elements                 | Does not allow duplicates             |
| **Indexing**           | Supports indexing and slicing             | Supports indexing and slicing             | Does not support indexing             |
| **Syntax**             | `[1, 2, 3]`                               | `(1, 2, 3)`                               | `{1, 2, 3}`                           |
| **Use Case**           | General-purpose collection for items      | Useful for fixed data (e.g., coordinates) | Unique item collections (e.g., unique email addresses) |
| **Performance**        | Slower than tuples for read operations    | Faster than lists for read operations     | Faster membership tests than lists    |
| **Methods**            | Extensive built-in methods (e.g., `.append()`, `.remove()`, `.sort()`) | Fewer built-in methods (e.g., `.count()`, `.index()`) | Limited built-in methods (e.g., `.add()`, `.remove()`, `.union()`) |

---

This table provides a concise comparison of lists, tuples, and sets, highlighting their differences and common use cases.
## 1. Lists

**Definition**: A list is an ordered collection of elements that can store multiple data types.

### Examples of Lists
```python
numbers = [1, 2, 3, 4, 5]
fruits = ["apple", "banana", "cherry"]
mixed_list = [1, "apple", 3.14, True]
```

### Indexing in Lists
```python
last_number = numbers[-1]  # Access the last element
```
*Illustration*: Lists support both positive and negative indexing.

### Sorting and Reversing
```python
fruits.sort()     # Sorts the list in ascending order
fruits.reverse()  # Reverses the order of the list
```

### Iterating Through a List
```python
fruits = [1, 2, 3, "apple", "banana", True, 3.14]

for item in fruits:
    print(item)  # Prints each item in the list
```

**Sample Output**:
```
1
2
3
apple
banana
True
3.14
```

---

## 2. Tuples

**Definition**: A tuple is an immutable, ordered collection of items that can store multiple data types.

### Example of Tuples
```python
tuples = (1, 2, 3, 4, 'apple')
empty_tuple = ()
print(tuples)         # Output: (1, 2, 3, 4, 'apple')
print(type(tuples))   # Output: <class 'tuple'>

print(tuples[2])      # Output: 3

print(3 in tuples)    # Output: True
print(5 in tuples)    # Output: False
```

### Tuple Packing and Unpacking
**Packing**:
```python
name = 'nikhil'
age = 27
country = 'india'
tupleA = name, age, country
print(tupleA)  # Output: ('nikhil', 27, 'india')
```

**Unpacking**:
```python
person = ('piyush', 28, 'UK')
name, age, country = person
print(age)  # Output: 28
```

### Tuples in Functions
```python
def getuserinfo():
    name = "perianths"
    age = 90
    country = 'US'
    return name, age, country

name, age, country = getuserinfo()
print(name)  # Output: 'perianths'
```

### Characteristics of Tuples
1. **Immutability**: Tuples cannot be modified after they are created.
2. **Ordered**: Elements maintain their defined sequence.
3. **Duplicates Allowed**: Tuples can contain duplicate items.

### Common Use Cases
- **Storing Geographic Coordinates**: Useful for fixed data.
- **Immutable Data Storage**: Ensures data integrity.

---

## 3. Sets

**Definition**: A set is an unordered collection of unique and immutable items.

### Example of Sets
```python
setA = {'a.c', 'd', 1}
emptyset = set()
print(setA)  # Output: {1, 'd', 'a.c'}
```

### Creating a Set from a List
```python
listA = [1, 2, 3, 4, 'hedl']
set_of_list = set(listA)
print(listA)        # Output: [1, 2, 3, 4, 'hedl']
print(set_of_list)  # Output: {1, 2, 3, 4, 'hedl'}
```

### Characteristics of Sets
1. **Immutable Elements**: Elements in a set must be immutable.
2. **Unordered**: Sets do not maintain order.
3. **No Duplicates**: Sets automatically remove duplicate items.

### Common Use Cases
- **Email Lists**: Ensure unique email addresses.
- **Unique Item Collections**: Useful when duplicate data must be avoided.

--- 
