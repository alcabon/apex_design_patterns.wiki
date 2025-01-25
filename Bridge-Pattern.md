# Bridge Pattern

The Bridge pattern is a structural design pattern that separates an abstraction from its implementation, allowing them to vary independently. In Apex, this pattern is particularly useful for decoupling complex class hierarchies and providing flexibility in system design.

## Key Concepts

* Abstraction: Defines the abstract interface and maintains a reference to the implementation.
* Refined Abstraction: Extends the abstraction, adding more refined operations.
* Implementor: Defines the interface for implementation classes.
* Concrete Implementor: Implements the Implementor interface.

## Implementation Example

Here's an example of the Bridge pattern in Apex, representing a toy manufacturing system:

```apex
// Implementor
public interface PaintAPI {
    void paintToy();
}

// Concrete Implementors
public class GreenPaint implements PaintAPI {
    public void paintToy() {
        System.debug('Painted green');
    }
}

public class RedPaint implements PaintAPI {
    public void paintToy() {
        System.debug('Painted red');
    }
}

// Abstraction
public abstract class Toy {
    protected PaintAPI paintAPI;
    
    public Toy(PaintAPI paintAPI) {
        this.paintAPI = paintAPI;
    }
    
    public abstract void createToy();
}

// Refined Abstractions
public class Car extends Toy {
    public Car(PaintAPI paintAPI) {
        super(paintAPI);
    }
    
    public override void createToy() {
        System.debug('Car created');
        paintAPI.paintToy();
    }
}

public class Train extends Toy {
    public Train(PaintAPI paintAPI) {
        super(paintAPI);
    }
    
    public override void createToy() {
        System.debug('Train created');
        paintAPI.paintToy();
    }
}
```

Usage:

```apex
PaintAPI greenPaint = new GreenPaint();
PaintAPI redPaint = new RedPaint();

Toy greenCar = new Car(greenPaint);
Toy redTrain = new Train(redPaint);

greenCar.createToy();  // Outputs: Car created, Painted green
redTrain.createToy();  // Outputs: Train created, Painted red
```

This implementation demonstrates how the Bridge pattern allows for independent variation of both the toy types (Car, Train) and their colors (Green, Red). The pattern facilitates easy addition of new toy types or colors without modifying existing code.

The Bridge pattern in Apex is beneficial for:

* Decoupling abstraction from implementation, allowing them to vary independently.
* Improving extensibility by enabling the addition of new abstractions and implementations separately.
* Hiding implementation details from clients.
* Organizing code into more manageable hierarchies, especially useful in complex Salesforce systems.

By using the Bridge pattern, Salesforce developers can create more flexible and maintainable systems, particularly when dealing with cross-cutting concerns or multiple dimensions of variability in their applications.