# Mediator Pattern

The Mediator pattern is a behavioral design pattern that reduces coupling between components of a program by making them communicate indirectly through a special mediator object. In Apex, this pattern can be particularly useful for managing complex interactions between different parts of a Salesforce application.

## Key Concepts

* Mediator Interface: Defines the communication contract for concrete mediators.
* Concrete Mediator: Implements the mediator interface and coordinates communication between colleagues.
* Colleague Classes: Objects that communicate through the mediator.

## Implementation Example

Here's an example of the Mediator pattern in Apex:

```apex
// Mediator Interface
public interface IChatMediator {
    void sendMessage(String message, User user);
    void addUser(User user);
}

// Concrete Mediator
public class ChatRoom implements IChatMediator {
    private List<User> users = new List<User>();
    
    public void addUser(User user) {
        users.add(user);
    }
    
    public void sendMessage(String message, User sender) {
        for (User user : users) {
            if (user != sender) {
                user.receive(message);
            }
        }
    }
}

// Colleague Abstract Class
public abstract class User {
    protected IChatMediator mediator;
    protected String name;
    
    public User(IChatMediator mediator, String name) {
        this.mediator = mediator;
        this.name = name;
    }
    
    public abstract void send(String message);
    public abstract void receive(String message);
}

// Concrete Colleague
public class ChatUser extends User {
    public ChatUser(IChatMediator mediator, String name) {
        super(mediator, name);
    }
    
    public override void send(String message) {
        System.debug(name + ' sends: ' + message);
        mediator.sendMessage(message, this);
    }
    
    public override void receive(String message) {
        System.debug(name + ' receives: ' + message);
    }
}

// Usage
public class MediatorDemo {
    public static void runDemo() {
        IChatMediator chatroom = new ChatRoom();
        
        User john = new ChatUser(chatroom, 'John');
        User jane = new ChatUser(chatroom, 'Jane');
        User bob = new ChatUser(chatroom, 'Bob');
        
        chatroom.addUser(john);
        chatroom.addUser(jane);
        chatroom.addUser(bob);
        
        john.send('Hello everyone!');
    }
}
```

This implementation demonstrates a chat room scenario where users can send messages to each other through a mediator (the chat room). 
The Mediator pattern is beneficial in Apex for:

* Reducing dependencies between objects in complex Salesforce applications.
* Centralizing control over object interactions.
* Simplifying communication between different components of a system.
* Making it easier to add new components without affecting existing ones.

By using the Mediator pattern, Salesforce developers can create more maintainable and flexible applications, especially when dealing with complex interactions between different parts of the system.