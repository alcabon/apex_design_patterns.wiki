# Builder Pattern

The Builder pattern is a creational design pattern in Apex that allows for the construction of complex objects step by step. It separates the construction of an object from its representation, enabling the creation of different variations of an object without changing the construction process.
## Key Concepts
* Builder Interface: Defines the methods for building parts of the product.
* Concrete Builder: Implements the Builder interface and constructs the product.
* Product: The complex object being built.
* Director: Orchestrates the building process using the Builder interface.

## Implementation Example
Here's an example of the Builder pattern in Apex:

```apex
// Product
public class Employee {
    public String firstName;
    public String lastName;
    public String email;
    public String phone;
    public String address;
}

// Builder Interface
public interface IEmployeeBuilder {
    IEmployeeBuilder setFirstName(String firstName);
    IEmployeeBuilder setLastName(String lastName);
    IEmployeeBuilder setEmail(String email);
    IEmployeeBuilder setPhone(String phone);
    IEmployeeBuilder setAddress(String address);
    Employee build();
}

// Concrete Builder
public class EmployeeBuilder implements IEmployeeBuilder {
    private Employee employee;

    public EmployeeBuilder() {
        this.employee = new Employee();
    }

    public IEmployeeBuilder setFirstName(String firstName) {
        this.employee.firstName = firstName;
        return this;
    }

    public IEmployeeBuilder setLastName(String lastName) {
        this.employee.lastName = lastName;
        return this;
    }

    public IEmployeeBuilder setEmail(String email) {
        this.employee.email = email;
        return this;
    }

    public IEmployeeBuilder setPhone(String phone) {
        this.employee.phone = phone;
        return this;
    }

    public IEmployeeBuilder setAddress(String address) {
        this.employee.address = address;
        return this;
    }

    public Employee build() {
        return this.employee;
    }
}

// Director
public class EmployeeDirector {
    private IEmployeeBuilder builder;

    public EmployeeDirector(IEmployeeBuilder builder) {
        this.builder = builder;
    }

    public Employee constructBasicEmployee(String firstName, String lastName) {
        return builder.setFirstName(firstName)
                      .setLastName(lastName)
                      .build();
    }

    public Employee constructFullEmployee(String firstName, String lastName, String email, String phone, String address) {
        return builder.setFirstName(firstName)
                      .setLastName(lastName)
                      .setEmail(email)
                      .setPhone(phone)
                      .setAddress(address)
                      .build();
    }
}
```

Usage

```apex
IEmployeeBuilder builder = new EmployeeBuilder();
EmployeeDirector director = new EmployeeDirector(builder);

Employee basicEmployee = director.constructBasicEmployee('John', 'Doe');
Employee fullEmployee = director.constructFullEmployee('Jane', 'Smith', 'jane@example.com', '123-456-7890', '123 Main St');
```

This pattern offers several advantages:
* Flexible object construction with different property combinations[1](https://technogeeksfdc.com/2023/02/14/building-flexible-and-maintainable-objects-with-the-builder-pattern-in-apex/).
* Improved code readability and maintainability[1](https://technogeeksfdc.com/2023/02/14/building-flexible-and-maintainable-objects-with-the-builder-pattern-in-apex/).
* Encapsulation of object construction process[1](https://technogeeksfdc.com/2023/02/14/building-flexible-and-maintainable-objects-with-the-builder-pattern-in-apex/).
* Simplified handling of objects with many optional parameters[3](https://www.apexhours.com/builder-pattern-in-salesforce/).
The Builder pattern is particularly useful in Apex when dealing with complex object creation, especially when objects have numerous properties or when you need to create different representations of the same object[3](https://www.apexhours.com/builder-pattern-in-salesforce/)5.