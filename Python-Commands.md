### input and outputs

name = input ("whats's your name ")
Print("Hello world" + name)
age=20
-------------------------------------
A = "python"
print(A.replace('y','4'))
------------------------------------
A= input("input first number ")
B= input("input second number ")
print(float(A)+float(B))
-------------------------------------

### Types of data in python 
Number (int, float ), String , Boolean , 

### Operators :
X *= 3
>=
==
!=

### Logical operators:
and , or, not

### If statement 
if temp>30 :
   print("hot")
   print("drink water ")
elif temp>20: #
   print("")
print("Done")

### use comments 
  use #

### write a program to take wright as input and convert to Kg or LBS 

weight = float(input("Enter your weight "))
unit = input("your weight is in Kg or Lbs")

if unit.lower() == kg:
   float w= weight*2.2
   print("your weight in lbs is: "+ str(w))
elif unit.lower()==lbs: 
   float p= weight/2.2
   print("your weight in kg is: "+ str(p))
elif:
   print("enter correct units")

### while loops 
i=1
while i<=5:
 print(i * '$')
 i += 1

### Lists 
List of objects/numbers

names=["A", "B", "C"]
print(names)
print(names[1])   # B
print(names[-1])   # C
names[0] = "New"
print(names[0:3])

A =[1,2,3,4,5]
A.remove(3)
A.insert(0,9)   #[9,1,2,3,4,5]
print(2 in A)   # True 
Print(len(A))   # 6

### For statements 
 A= [1,2,3,4]
for i in number : 
  print(i)

while i<len(A) :
 print A[i]
 i+=1

### The Range function 
 A= range(5)
print (A)    # range(0,5)
for num in A
  print(num)    #0 1 2 3 4 5 ]with new line
B= Range(5,10,2)
for num in B
  print(num)  # 5,7 ,9
----------------------------------
for A in range(5)
print(A)     #0 1 2 3 4 5 ]with new line

### Tuples = values cannot be changes 
numbers =(1,2,3)
