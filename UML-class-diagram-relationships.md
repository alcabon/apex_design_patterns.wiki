Here's an example of UML class diagram relationships implemented in Apex:

```apex
// Inheritance (Generalisation)
public virtual class Animal {
    public virtual void makeSound() {}
}

public class Dog extends Animal {
    public override void makeSound() {
        System.debug('Woof!');
    }
}

// Implementation (Realisation)
public interface Shape {
    Double calculateArea();
}

public class Rectangle implements Shape {
    public Double calculateArea() {
        // Implementation specific to Rectangle
        return length * width;
    }
}

// Dependency
public class OrderProcessor {
    public void processOrder(Order order) {
        // OrderProcessor depends on Order class
    }
}

// Association
public class Student {
    public List<Course> enrolledCourses;
}

public class Course {
    public List<Student> registeredStudents;
}

// Aggregation
public class University {
    public List<Department> departments; // Departments can exist independently
}

public class Department {
    // Can exist without University
}

// Composition
public class House {
    public List<Room> rooms; // Rooms cannot exist without House
}

public class Room {
    // Dependent on House for existence
}
```
