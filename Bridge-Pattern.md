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