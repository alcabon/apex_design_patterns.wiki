# Template Method Pattern

The Template Method pattern is a behavioral design pattern that defines the skeleton of an algorithm in a base class, allowing subclasses to override specific steps without changing the overall structure. In Apex, this pattern is particularly useful for creating reusable and extensible code structures.

## Key Concepts

* Abstract Base Class: Defines the template method and abstract methods for steps.
* Template Method: A final method that outlines the algorithm's structure.
* Abstract Methods: Placeholders for steps to be implemented by subclasses.
* Concrete Subclasses: Implement the abstract methods to provide specific behavior.

## Implementation Example

```apex
public abstract class BeverageMaker {
    // Template method
    public final void makeBeverage() {
        boilWater();
        brew();
        pourInCup();
        addCondiments();
    }
    
    // Common steps
    private void boilWater() {
        System.debug('Boiling water');
    }
    
    private void pourInCup() {
        System.debug('Pouring into cup');
    }
    
    // Abstract methods to be implemented by subclasses
    protected abstract void brew();
    protected abstract void addCondiments();
}

public class TeaMaker extends BeverageMaker {
    protected override void brew() {
        System.debug('Steeping the tea');
    }
    
    protected override void addCondiments() {
        System.debug('Adding lemon');
    }
}

public class CoffeeMaker extends BeverageMaker {
    protected override void brew() {
        System.debug('Dripping coffee through filter');
    }
    
    protected override void addCondiments() {
        System.debug('Adding sugar and milk');
    }
}
```

Usage:

```apex
BeverageMaker tea = new TeaMaker();
tea.makeBeverage();

BeverageMaker coffee = new CoffeeMaker();
coffee.makeBeverage();
```

This pattern is beneficial in Apex for:
* Defining a common structure for similar processes (e.g., trigger frameworks).
* Allowing customization of specific steps without altering the overall algorithm.
* Promoting code reuse and reducing duplication.
* Enforcing a consistent structure across related classes.

The Template Method pattern is widely used in Apex, particularly in frameworks like the Apex Common Library, where it's leveraged in classes like fflib_SObjectDomain for handling record operations[3](https://codingwiththeforce.com/soc-and-the-apex-common-library-tutorial-series-part-9-the-template-method-pattern/).