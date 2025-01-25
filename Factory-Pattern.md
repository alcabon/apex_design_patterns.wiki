# Factory Pattern

The Factory Pattern in Apex is a creational design pattern that provides an interface for creating objects without specifying their concrete classes. It's particularly useful for complex object creation and reducing dependencies in code[1](https://www.sfdcblogs.com/post/factory-design-pattern-in-apex)[3](https://salesforcecodex.com/salesforce/implement-factory-design-pattern-in-salesforce-apex/).

## Key Components

* Creator (Interface): Defines the factory method for creating products.
* ConcreteCreator: Implements the factory method to produce specific products.
* Product (Interface): Defines the interface for objects created by the factory.
* ConcreteProduct: Implements the Product interface[1](https://www.sfdcblogs.com/post/factory-design-pattern-in-apex).

## Implementation Example

Here's a simplified example of the Factory Pattern in Apex:

```apex
public interface IShape {
    void draw();
}

public class Circle implements IShape {
    public void draw() {
        System.debug('Drawing a circle');
    }
}

public class Square implements IShape {
    public void draw() {
        System.debug('Drawing a square');
    }
}

public class ShapeFactory {
    public static IShape getShape(String shapeType) {
        if (shapeType == 'CIRCLE') {
            return new Circle();
        } else if (shapeType == 'SQUARE') {
            return new Square();
        }
        return null;
    }
}
```


**Usage**

```apex
IShape circle = ShapeFactory.getShape('CIRCLE');
circle.draw(); // Outputs: Drawing a circle
```