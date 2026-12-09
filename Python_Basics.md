###### **01)Marks record**



marks = \[78, 85, 62, 90, 71]

print("Whole list:", marks)

print("First mark:", marks\[0])

print("Last mark:", marks\[-1])

print("Total marks:", len(marks))



###### **02)Numbered fruit list**



sales = \[1200, 850, 920, 1500, 700]

total = 0

for i in sales:

&#x20;   total = total + i

print("Total sales:", total)



###### **03)Read marks from the user**



n = int(input("How many marks do you want to enter? "))

marks = \[]

for i in range(n):

&#x20;   mark = int(input("Enter mark: "))

&#x20;   marks.append(mark)

print("Marks list:", marks)



###### **04)Correct a record**



fruits = \["apple", "banana", "mango", "grapes"]



for i, fruit in enumerate(fruits, start=1):

&#x20;   print(i, fruit)



###### **05)Weekly sales total**



marks = \[78, 85, 62, 90, 71]

marks\[2] = 95

marks.append(88)

print("Updated marks:", marks)





