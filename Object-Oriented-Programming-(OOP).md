# Classes & Objects
### Class Definition
A class is a blueprint for creating objects. An object is an instance of a class.
```
class Car:
    def __init__(self, brand, model):
        self.brand = brand  # Instance variable
        self.model = model  # Instance variable

# Creating objects (instances)
car1 = Car("Toyota", "Corolla")
car2 = Car("Honda", "Civic")

print(car1.brand, car1.model)  # Accessing instance attributes
print(car2.brand, car2.model)
```
```
# Output:
Toyota Corolla
Honda Civic
```