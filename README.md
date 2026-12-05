# Lists and dictionaries for data manipulation

Practice notebook from Virel Data Lab. Changing, cleaning and analysing data with Python lists and dictionaries.

## Lists

~~~python
expenses = [1200, 2500, 800, 3000, 1500]
~~~

1. Display the first and last expenses

~~~python
print(expenses[0])
print(expenses[-1])
# 1200
# 1500
~~~

2. Add 2000 to the list

~~~python
expenses.append(2000)
print(expenses)
# [1200, 2500, 800, 3000, 1500, 2000]
~~~

3. Remove 800

~~~python
expenses.pop(2)
print(expenses)
# [1200, 2500, 3000, 1500, 2000]
~~~

4. Sort the expenses in ascending order

~~~python
expenses.sort()
print(expenses)
# [1200, 1500, 2000, 2500, 3000]
~~~

5. Calculate the total expenses

~~~python
print(sum(expenses))
# 10200
~~~

## Dictionaries

~~~python
employees = {
    "John": 35000,
    "Mary": 45000,
    "Peter": 28000,
    "Grace": 60000
}
~~~

1. Display Mary's salary

~~~python
print(employees["Mary"])
# 45000
~~~

2. Add Anne with a salary of 52000

~~~python
employees["Anne"]=52000
print(employees)
# {'John': 35000, 'Mary': 45000, 'Peter': 28000, 'Grace': 60000, 'Anne': 52000}
~~~

3. Update Peter's salary to 30000

~~~python
employees["Peter"] = 30000
print(employees)
# {'John': 35000, 'Mary': 45000, 'Peter': 30000, 'Grace': 60000, 'Anne': 52000}
~~~

4. Remove John

~~~python
employees.pop("John")
print(employees)
# {'Mary': 45000, 'Peter': 30000, 'Grace': 60000, 'Anne': 52000}
~~~

5. Display all employee names and salaries

~~~python
print(employees.items())
# dict_items([('Mary', 45000), ('Peter', 30000), ('Grace', 60000), ('Anne', 52000)])
~~~

## Filtering with a loop

Display employees earning more than KSh 40,000, using the original records.

~~~python
employees = {
    "John": 35000,
    "Mary": 45000,
    "Peter": 28000,
    "Grace": 60000
}

for name, salary in employees.items():
  if salary > 40000:
    print(name, salary)
# Mary 45000
# Grace 60000
~~~

## Cleaning customer records

Create a new dictionary with the cleaned names, using a loop, strip() and title().

~~~python
customers = {
    "C001": "  JOHN",
    "C002": "mary ",
    "C003": " PETER ",
    "C004": "GRACE"
}

cleaned_customers = {}
for customer_id, customer_name in customers.items():
  cleaned_customers[customer_id] = customer_name.strip().title()
print(cleaned_customers)
# {'C001': 'John', 'C002': 'Mary', 'C003': 'Peter', 'C004': 'Grace'}
~~~

## Mini-project: sales analysis

~~~python
sales = {
    "Monday": 4500,
    "Tuesday": 6000,
    "Wednesday": 3500,
    "Thursday": 8000,
    "Friday": 7000
}

print("Total Sales:", sum(sales.values()))
print("Average Sales:", sum(sales.values())/len(sales))
print("Lowest Sales Day:", min(sales, key=sales.get))
print("Highest Sales Day:", max(sales, key=sales.get))

print("Days with sales above KSh 5,000:")
for day, amount in sales.items():
  if amount > 5000:
    print(day, amount)
~~~

Output:

~~~
Total Sales: 29000
Average Sales: 5800.0
Lowest Sales Day: Wednesday
Highest Sales Day: Thursday
Days with sales above KSh 5,000:
Tuesday 6000
Thursday 8000
Friday 7000
~~~

## Notes

- `pop(2)` removes by position and `remove(800)` removes by value. Using both on the same list fails, because 800 is already gone.
- `sort()` changes the list in place and returns None.
- Assigning to a new key adds a record. Assigning to an existing key updates it.
- `employees.pop("John")` removes the key and returns its value.
- The employees dictionary is recreated before the filter so it uses the original records.
- `>` leaves out values that are exactly equal to the limit.

## Running it

Open `Lists_and_Dictionaries_for_Data_Manipulation.ipynb` in Google Colab or Jupyter and run the cells in order. Nothing to install.

Instagram: @virel_digital
