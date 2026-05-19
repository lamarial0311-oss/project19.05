# project19.05
import random

# ---------- МАТРИЦЯ 1: ВИВІД ----------
matrix = [
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
]

print("Матриця 1:")
for row in matrix:
    for element in row:
        print(element, end="\t")
    print()

print("\n")

# ---------- МАТРИЦЯ 2: ВИПАДКОВІ ЧИСЛА ----------
rows = 4
cols = 4

matrix2 = []

for i in range(rows):
    row = []
    for j in range(cols):
        row.append(random.randint(1, 100))
    matrix2.append(row)

print("Матриця 2 (випадкові числа):")
for row in matrix2:
    print(row)

print("\n")

# ---------- МАТРИЦЯ 3: ЗАВДАННЯ ----------
matrix3 = [[12, 5, 43], [8, 22, 7], [15, 10, 3]]

# Пошук найбільшого елемента
max_el = matrix3[0][0]

for row in matrix3:
    for el in row:
        if el > max_el:
            max_el = el

print("Найбільше число:", max_el)

# Підрахунок парних чисел
count_even = 0

for row in matrix3:
    for el in row:
        if el % 2 == 0:
            count_even += 1

print("Кількість парних чисел:", count_even)