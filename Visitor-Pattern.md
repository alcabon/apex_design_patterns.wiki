# Visitor Pattern

The Visitor pattern is a behavioral design pattern that allows adding new operations to existing object structures without modifying them. In Apex, this pattern can be particularly useful for performing operations on complex object structures, such as hierarchies of Salesforce objects.

## Key concepts of the Visitor pattern:

* Visitor Interface: Declares visit methods for each type of concrete element.
* Concrete Visitor: Implements the visitor interface with specific behaviors for each element type.
* Element Interface: Declares an accept method that takes a visitor as an argument.
* Concrete Elements: Implement the element interface and define how they accept visitors.

Here's an example implementation of the Visitor pattern in Apex:

```apex
// Element interface
public interface IElement {
    void accept(IVisitor visitor);
}

// Concrete elements
public class Account implements IElement {
    public String name;
    public void accept(IVisitor visitor) {
        visitor.visitAccount(this);
    }
}

public class Contact implements IElement {
    public String firstName;
    public String lastName;
    public void accept(IVisitor visitor) {
        visitor.visitContact(this);
    }
}

// Visitor interface
public interface IVisitor {
    void visitAccount(Account account);
    void visitContact(Contact contact);
}

// Concrete visitor
public class DataExportVisitor implements IVisitor {
    public void visitAccount(Account account) {
        System.debug('Exporting account: ' + account.name);
    }
    
    public void visitContact(Contact contact) {
        System.debug('Exporting contact: ' + contact.firstName + ' ' + contact.lastName);
    }
}

// Usage
public class VisitorDemo {
    public static void runDemo() {
        List<IElement> elements = new List<IElement>{
            new Account(name = 'Acme Corp'),
            new Contact(firstName = 'John', lastName = 'Doe')
        };
        
        IVisitor exportVisitor = new DataExportVisitor();
        
        for (IElement element : elements) {
            element.accept(exportVisitor);
        }
    }
}
```

This pattern is beneficial in Apex for:

1. Adding new operations to existing object structures without modifying them.
1. Separating algorithms from the objects on which they operate.
1. Implementing operations that need to be performed on complex object structures.
1. Extending functionality in Salesforce applications without altering existing code.

The Visitor pattern allows for more flexible and maintainable code, especially when dealing with complex hierarchies of Salesforce objects or when new operations need to be added frequently to existing structures.