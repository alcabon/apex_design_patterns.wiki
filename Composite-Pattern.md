# Composite Pattern

The Composite pattern is a structural design pattern that allows you to compose objects into tree-like structures and work with these structures as if they were individual objects. This pattern is particularly useful in Apex for representing hierarchical structures.

## Key Concepts

* Component: An abstract class or interface that defines common operations for both simple and complex objects in the composition.
* Leaf: A basic element that has no sub-elements.
* Composite: An element that can have sub-elements (other composites or leaves).

## Implementation Example

Here's an example of the Composite pattern in Apex, representing an organizational structure:

```apex
public abstract class OrganizationalComponent {
    public String name { get; set; }
    
    public OrganizationalComponent(String name) {
        this.name = name;
    }
    
    public abstract void add(OrganizationalComponent component);
    public abstract void remove(OrganizationalComponent component);
    public abstract void display();
}

public class Employee extends OrganizationalComponent {
    public Employee(String name) {
        super(name);
    }
    
    public override void add(OrganizationalComponent component) {
        throw new UnsupportedOperationException();
    }
    
    public override void remove(OrganizationalComponent component) {
        throw new UnsupportedOperationException();
    }
    
    public override void display() {
        System.debug('Employee: ' + name);
    }
}

public class Department extends OrganizationalComponent {
    private List<OrganizationalComponent> components = new List<OrganizationalComponent>();
    
    public Department(String name) {
        super(name);
    }
    
    public override void add(OrganizationalComponent component) {
        components.add(component);
    }
    
    public override void remove(OrganizationalComponent component) {
        components.remove(component);
    }
    
    public override void display() {
        System.debug('Department: ' + name);
        for (OrganizationalComponent component : components) {
            component.display();
        }
    }
}
```

Usage:

```apex
Department company = new Department('Company');
Department sales = new Department('Sales');
Department marketing = new Department('Marketing');

Employee john = new Employee('John');
Employee jane = new Employee('Jane');

company.add(sales);
company.add(marketing);
sales.add(john);
marketing.add(jane);

company.display();
```

This implementation allows you to create complex hierarchical structures while treating individual objects and compositions uniformly[3](https://technogeeksfdc.com/2023/02/08/composite-design-pattern-in-apex-for-salesforce-organizational-structure/)[5](https://sfdcarjuna.com/2021/02/28/composite-design-pattern/).

The Composite pattern is beneficial in Apex for:

* Representing part-whole hierarchies of objects.
* Simplifying client code by allowing uniform treatment of individual objects and compositions.
* Making it easier to add new types of components without changing existing code[5](https://sfdcarjuna.com/2021/02/28/composite-design-pattern/)[7](https://jetbi.com/blog/apex-design-patterns-singleton-strategy-decorator-facade-composite-bulk-state-transition).

By using the Composite pattern, you can create flexible and extensible hierarchical structures in your Salesforce applications, which is particularly useful for modeling organizational structures, file systems, or any tree-like data structures[1](https://studysection.com/blog/composite-pattern-in-salesforce-ape/)[3](https://technogeeksfdc.com/2023/02/08/composite-design-pattern-in-apex-for-salesforce-organizational-structure/).