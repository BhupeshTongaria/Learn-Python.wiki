# Python Packages
Python package created: [learn-python-package-bhupesh](https://pypi.org/project/learn-python-package-bhupesh/)

# Data Structures 
## Lists

### Examples of Lists

```python
numbers = [1, 2, 3, 4, 5]
fruits = ["apple", "banana", "cherry"]
mixed_list = [1, "apple", 3.14, True]
```

### Indexing
![image](https://github.com/user-attachments/assets/707ac392-c68b-4c28-99b5-96dd23b3c272)
```python
last_number = numbers[-1]
```

### Sorting and Reversing
```python
fruits.sort()
fruits.reverse()
```

### Example:
```python
fruits = [1, 2, 3, "apple", "banana", True, 3.14]

for fruit in fruits:
    print(fruit)  # Prints each fruit in the list
```

### Output:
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

---

### Tuples in Python

**Definition**: A tuple is an immutable, ordered collection of items that can hold multiple types of data.

**Example**:
```python
tuples = (1, 2, 3, 4, 'apple')

empty_tuple = ()
print(tuples)  # Output: (1, 2, 3, 4, 'apple')
print(type(tuples))  # Output: <class 'tuple'>

print(tuples[2])  # Output: 3

print(3 in tuples)  # Output: True
print(5 in tuples)  # Output: False
```

**Tuple Packing and Unpacking**:
```python
# Packing
name = 'nikhil'
age = 27
country = 'india'
tupleA = name, age, country
print(tupleA)  # Output: ('nikhil', 27, 'india')

# Unpacking
person = ('piyush', 28, 'UK')
name, age, country = person
print(age)  # Output: 28
```

**Tuples in Functions**:
```python
def getuserinfo():
    name = "perianths"
    age = 90
    country = 'US'
    return name, age, country

name, age, country = getuserinfo()
print(name)  # Output: 'perianths'
```

**Characteristics of Tuples**:
1. **Immutability**: Tuples cannot be modified after creation.
2. **Order Preservation**: Tuples maintain the order of their elements.
3. **Allows Duplicates**: Tuples can contain duplicate elements.

**Common Use Cases**:
1. **Storing Geographic Coordinates**: Ideal for storing location data that does not change.
2. **Immutable Data**: Tuples are used when the integrity of stored data is essential.

--- 

---

### Sets in Python

**Definition**: A set is an unordered collection of unique and immutable items.

**Example**:
```python
setA = {'a.c', 'd', 1}
emptyset = set()
print(setA)  # Output: {1, 'd', 'a.c'}
```

**Creating a Set from a List**:
```python
listA = [1, 2, 3, 4, 'hedl']
set_of_list = set(listA)
print(listA)  # Output: [1, 2, 3, 4, 'hedl']
print(set_of_list)  # Output: {1, 2, 3, 4, 'hedl'}
```

**Characteristics of Sets**:
1. **Immutability of Elements**: While sets themselves can be modified (e.g., adding or removing elements), the items inside the set must be immutable.
2. **Unordered**: Sets do not maintain any specific order of elements.
3. **No Duplicates**: Sets do not allow duplicate items; any duplicate entries are automatically removed.

**Common Use Cases**:
1. **Email Lists**: Ensuring unique email addresses without duplicates.
2. **Collections of Unique Items**: Ideal for cases where uniqueness of items is required.

--- 