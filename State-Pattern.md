# State Pattern

The State pattern is a behavioral design pattern that allows an object to alter its behavior when its internal state changes. In Apex, this pattern is particularly useful for managing complex state-dependent behaviors in Salesforce applications.

## Key concepts of the State pattern:

* Context: The object that holds the current state and delegates state-specific behavior to the current state object.
* State Interface: Defines a common interface for all concrete states.
* Concrete States: Implement the State interface, providing specific behavior for each state.

## Here's an example implementation of the State pattern in Apex:

```apex
// State Interface
public interface OrderState {
    void process(Order order);
}

// Concrete States
public class NewOrderState implements OrderState {
    public void process(Order order) {
        System.debug('Processing new order');
        order.setStatus('In Progress');
        order.transitionTo(new InProgressOrderState());
    }
}

public class InProgressOrderState implements OrderState {
    public void process(Order order) {
        System.debug('Processing in-progress order');
        order.setStatus('Completed');
        order.transitionTo(new CompletedOrderState());
    }
}

public class CompletedOrderState implements OrderState {
    public void process(Order order) {
        System.debug('Order already completed');
    }
}

// Context
public class Order {
    private OrderState currentState;
    private String status;
    
    public Order() {
        this.currentState = new NewOrderState();
        this.status = 'New';
    }
    
    public void processOrder() {
        currentState.process(this);
    }
    
    public void transitionTo(OrderState newState) {
        this.currentState = newState;
    }
    
    public void setStatus(String status) {
        this.status = status;
    }
    
    public String getStatus() {
        return this.status;
    }
}

// Usage
public class StatePatternDemo {
    public static void runDemo() {
        Order order = new Order();
        System.debug('Initial state: ' + order.getStatus());
        
        order.processOrder();
        System.debug('After first process: ' + order.getStatus());
        
        order.processOrder();
        System.debug('After second process: ' + order.getStatus());
        
        order.processOrder();
        System.debug('After third process: ' + order.getStatus());
    }
}
```

This implementation demonstrates how the State pattern can be used to manage the lifecycle of an order in a Salesforce application. 

The pattern is beneficial for:
* Encapsulating state-specific behavior in separate classes.
* Simplifying complex conditional logic related to state transitions.
* Making it easier to add new states without modifying existing code.
* Improving code organization and maintainability in state-dependent systems.