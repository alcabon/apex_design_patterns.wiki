# Static Factory Method pattern

The Static Factory Method pattern in Apex is a creational design pattern that uses a static method to create and return instances of a class. This pattern provides an alternative to constructors for object creation, offering more flexibility and control over the instantiation process.

## Key Concepts

* Static method: A class method that creates and returns an instance of the class.
* Encapsulation: The object creation logic is encapsulated within the static method.
* Flexibility: Allows for returning different subtypes or implementations based on parameters.

## Implementation Example

Here's an example of the Static Factory Method pattern in Apex:

## Implementation Example

Here's an example of the Static Factory Method pattern in Apex:

```apex
public class Shape {
    private String type;
    
    private Shape(String type) {
        this.type = type;
    }
    
    public static Shape createCircle() {
        return new Shape('Circle');
    }
    
    public static Shape createSquare() {
        return new Shape('Square');
    }
    
    public void draw() {
        System.debug('Drawing a ' + type);
    }
}
```

Usage:

```apex
Shape circle = Shape.createCircle();
circle.draw(); // Outputs: Drawing a Circle
```

## Benefits
* Provides meaningful names for different ways of creating objects.
* Can return an instance of any subtype of the return type.
* Allows for caching and reusing instances, improving performance.
* Offers flexibility to change the class of the created object without affecting client code.
The Static Factory Method pattern is particularly useful in Apex when dealing with complex object creation, especially when you need to create different variations of objects or when you want to control the instantiation process more precisely[1](https://www.sfdcblogs.com/post/factory-design-pattern-in-apex)[2](https://stackoverflow.com/questions/929021/what-are-static-factory-methods)