# Iterator Pattern

The Iterator pattern is a behavioral design pattern that provides a way to access elements of a collection sequentially without exposing its underlying representation. In Apex, this pattern is particularly useful for traversing complex data structures or when dealing with large datasets.

## Key Concepts

Iterator Interface: Defines methods for traversing a collection, typically including hasNext() and next().
Concrete Iterator: Implements the Iterator interface for a specific collection type.
Aggregate Interface: Defines a method for creating an Iterator object.
Concrete Aggregate: Implements the Aggregate interface and returns an instance of the Concrete Iterator.

## Implementation Example

Here's an example of the Iterator pattern in Apex:

```apex
public interface ItemIterator {
    Boolean hasNext();
    SObject next();
}

public class ContactIterator implements ItemIterator {
    private List<Contact> contacts;
    private Integer index = 0;
    
    public ContactIterator(List<Contact> contacts) {
        this.contacts = contacts;
    }
    
    public Boolean hasNext() {
        return index < contacts.size();
    }
    
    public Contact next() {
        if (!hasNext()) {
            throw new NoSuchElementException('No more contacts to iterate.');
        }
        return contacts[index++];
    }
}

public class ContactCollection {
    private List<Contact> contacts;
    
    public ContactCollection() {
        this.contacts = [SELECT Id, Name FROM Contact LIMIT 100];
    }
    
    public ItemIterator createIterator() {
        return new ContactIterator(contacts);
    }
}

// Usage
public class IteratorDemo {
    public static void runDemo() {
        ContactCollection collection = new ContactCollection();
        ItemIterator iterator = collection.createIterator();
        
        while (iterator.hasNext()) {
            Contact contact = (Contact)iterator.next();
            System.debug('Processing Contact: ' + contact.Name);
        }
    }
}
```

This implementation demonstrates the core concepts of the Iterator pattern:

* The ItemIterator interface defines the hasNext() and next() methods.
* ContactIterator is a concrete iterator that implements the traversal logic for a list of contacts.
* ContactCollection acts as the aggregate, providing a method to create an iterator.

The Iterator pattern is beneficial in Apex for:

* Providing a uniform way to traverse different types of collections.
* Simplifying client code by abstracting the complexity of collection traversal.
* Supporting multiple concurrent traversals on the same collection.
* Improving performance when dealing with large datasets by allowing lazy loading of elements.

By using the Iterator pattern, Salesforce developers can create more flexible and maintainable code, especially when working with complex data structures or implementing custom traversal logic for collections.