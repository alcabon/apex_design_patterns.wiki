# Observer Pattern

The Observer pattern is a behavioral design pattern that establishes a one-to-many relationship between objects, allowing multiple objects (observers) to be notified automatically when the state of a single object (subject) changes.

## Key Concepts

* Subject: The object that holds the state and notifies observers of changes.
* Observer: Objects that want to be informed about changes in the subject.
* Subscription mechanism: Allows observers to register and unregister for notifications.
* Implementation Example

Here's an example of the Observer pattern in Apex:

```apex
// Observer interface
public interface IObserver {
    void update(String message);
}

// Subject class
public class Subject {
    private List<IObserver> observers = new List<IObserver>();
    
    public void registerObserver(IObserver observer) {
        observers.add(observer);
    }
    
    public void removeObserver(IObserver observer) {
        observers.remove(observers.indexOf(observer));
    }
    
    public void notifyObservers(String message) {
        for (IObserver observer : observers) {
            observer.update(message);
        }
    }
}

// Concrete Observer classes
public class EmailObserver implements IObserver {
    public void update(String message) {
        System.debug('Email sent: ' + message);
    }
}

public class LogObserver implements IObserver {
    public void update(String message) {
        System.debug('Logged: ' + message);
    }
}

// Usage
public class ObserverDemo {
    public static void runDemo() {
        Subject subject = new Subject();
        IObserver emailObserver = new EmailObserver();
        IObserver logObserver = new LogObserver();
        
        subject.registerObserver(emailObserver);
        subject.registerObserver(logObserver);
        
        subject.notifyObservers('Important update!');
    }
}
```

This implementation demonstrates the core concepts of the Observer pattern:
* The Subject class maintains a list of observers and provides methods to register, remove, and notify observers.
* The IObserver interface defines the update method that concrete observers must implement.
* Concrete observer classes (EmailObserver and LogObserver) implement the update method with specific behaviors.
* The Observer pattern is particularly useful in Apex for scenarios such as:
* Updating multiple UI components when data changes
* Implementing event-driven systems
* Maintaining consistency between related objects
* Decoupling objects that interact with each other

By using the Observer pattern, Salesforce developers can create more flexible and maintainable systems, especially when dealing with complex interactions between objects or implementing event-driven architectures[3](https://sfdclesson.com/2023/12/13/code-like-a-pro-with-apex-design-patterns/)7.