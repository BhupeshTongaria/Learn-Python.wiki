```markdown
# Employee Class and Subclasses

This Python code defines an `Employee` class and uses **inheritance** to create different types of employees: **Salaried**, **Weekly**, and **Hourly** employees. Each class has a method to calculate and return the weekly paycheck of the employee.

## Employee Class

The base class `Employee` defines the common attributes for all employees, such as their name.

```python
class Employee:
    def __init__(self, employee_name_value):
        self.employee_name = employee_name_value
```

- **Attributes**:
  - `employee_name`: The name of the employee.

## SalaryEmployee Class

The `SalaryEmployee` class inherits from `Employee`. This class represents employees who have a fixed annual salary, and the `calc_paycheck()` method calculates their weekly salary by dividing the annual salary by 52 (weeks in a year).

```python
class SalaryEmployee(Employee):
    def __init__(self, employee_name_value, salary_value):
        super().__init__(employee_name_value)
        self.salary = salary_value

    def calc_paycheck(self):
        # Calculating weekly salary for a salaried employee
        return self.salary / 52
```

- **Attributes**:
  - `salary`: The annual salary of the employee.
- **Methods**:
  - `calc_paycheck()`: Calculates the weekly paycheck by dividing the salary by 52.

## WeeklyEmployee Class

The `WeeklyEmployee` class also inherits from `Employee`, but represents employees who have a fixed weekly salary. The `calc_paycheck()` method simply returns the `salary` attribute.

```python
class WeeklyEmployee(Employee):
    def __init__(self, employee_name_value, salary_value):
        super().__init__(employee_name_value)
        self.salary = salary_value

    def calc_paycheck(self):
        # Calculating weekly salary for a weekly employee
        return self.salary
```

- **Attributes**:
  - `salary`: The fixed weekly salary.
- **Methods**:
  - `calc_paycheck()`: Returns the weekly salary.

## HourlyEmployee Class

The `HourlyEmployee` class represents employees who are paid based on their hourly work. The `calc_paycheck()` method calculates the weekly salary by multiplying the weekly hours worked by the hourly rate.

```python
class HourlyEmployee(Employee):
    def __init__(self, employee_name_value, weekly_hours_value, hourly_rate_value):
        super().__init__(employee_name_value)
        self.weekly_hours = weekly_hours_value
        self.hourly_rate = hourly_rate_value

    def calc_paycheck(self):
        # Calculating paycheck for an hourly employee
        return self.weekly_hours * self.hourly_rate
```

- **Attributes**:
  - `weekly_hours`: The number of hours the employee works each week.
  - `hourly_rate`: The hourly pay rate of the employee.
- **Methods**:
  - `calc_paycheck()`: Calculates the weekly salary by multiplying weekly hours by the hourly rate.

## Example Usage

Here is an example of how to create instances of each type of employee and calculate their weekly paychecks:

```python
# Create instances of different employee types
nikhil = SalaryEmployee('Nikhil', 25000)
priansh = SalaryEmployee('Priansh', 50000)
print(f'{nikhil.employee_name} - Weekly Salary: ${nikhil.calc_paycheck():.2f}')
print(f'{priansh.employee_name} - Weekly Salary: ${priansh.calc_paycheck():.2f}')

print("\n")

# Weekly employee example (let's assume their weekly salary is fixed)
weekly_employee = WeeklyEmployee('John', 600)
print(f'{weekly_employee.employee_name} - Weekly Salary: ${weekly_employee.calc_paycheck():.2f}')

print("\n")

# Hourly employee example (calculating based on hours worked and hourly rate)
piyush = HourlyEmployee('Piyush', 40, 15)  # Worked 40 hours at a rate of $15/hr
print(f'{piyush.employee_name} - Weekly Salary: ${piyush.calc_paycheck():.2f}')
```

### Example Output:

```text
Nikhil - Weekly Salary: $480.77
Priansh - Weekly Salary: $961.54

John - Weekly Salary: $600.00

Piyush - Weekly Salary: $600.00
```

## Summary

- **Employee Class**: A base class for all employees with a name attribute.
- **SalaryEmployee**: A subclass for salaried employees with a method to calculate their weekly salary.
- **WeeklyEmployee**: A subclass for employees with a fixed weekly salary.
- **HourlyEmployee**: A subclass for hourly employees where the weekly paycheck is based on hours worked and hourly rate.

This example demonstrates the use of **inheritance** to extend functionality and calculate weekly salaries for different types of employees.
```

### Key Features of the Git Wiki Conversion:
- **Headers**: Used Markdown headers (like `#` and `##`) to structure the content for better readability.
- **Code Blocks**: Enclosed Python code in triple backticks (```) for proper formatting in the Git wiki.
- **Explanations**: Provided detailed explanations of the classes, methods, and attributes with examples of how to use them.
- **Example Output**: Showed what the output would look like for better clarity on the functionality.

This format should work well for displaying code and documentation in a Git wiki, making it easy for others to understand the purpose and usage of the classes.