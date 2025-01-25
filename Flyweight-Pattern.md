# Flyweight Pattern

The Flyweight pattern is a structural design pattern that aims to minimize memory usage by sharing as much data as possible with similar objects. In Apex, this pattern can be particularly useful when dealing with large numbers of objects that have some shared state.

## Key Concepts

* Intrinsic State: The shared part of an object's state that can be stored in the flyweight.
* Extrinsic State: The unique part of the state that must be passed to the flyweight methods.
* Flyweight Factory: Manages a pool of existing flyweight objects.

## Implementation Example

Here's an example of the Flyweight pattern in Apex, using a scenario of managing multiple tree objects in a forest simulation:

```apex
// Flyweight
public class TreeType {
    private String name;
    private String color;
    private String texture;
    
    public TreeType(String name, String color, String texture) {
        this.name = name;
        this.color = color;
        this.texture = texture;
    }
    
    public void display(Integer x, Integer y) {
        System.debug('Tree of type ' + name + ' with color ' + color + ' and texture ' + texture + ' at (' + x + ',' + y + ')');
    }
}

// Flyweight Factory
public class TreeFactory {
    private Map<String, TreeType> treeTypes = new Map<String, TreeType>();
    
    public TreeType getTreeType(String name, String color, String texture) {
        String key = name + '_' + color + '_' + texture;
        if (!treeTypes.containsKey(key)) {
            treeTypes.put(key, new TreeType(name, color, texture));
        }
        return treeTypes.get(key);
    }
}

// Context
public class Tree {
    private Integer x;
    private Integer y;
    private TreeType type;
    
    public Tree(Integer x, Integer y, TreeType type) {
        this.x = x;
        this.y = y;
        this.type = type;
    }
    
    public void display() {
        type.display(x, y);
    }
}

// Client usage
public class Forest {
    private List<Tree> trees = new List<Tree>();
    private TreeFactory factory = new TreeFactory();
    
    public void plantTree(Integer x, Integer y, String name, String color, String texture) {
        TreeType type = factory.getTreeType(name, color, texture);
        Tree tree = new Tree(x, y, type);
        trees.add(tree);
    }
    
    public void displayForest() {
        for (Tree tree : trees) {
            tree.display();
        }
    }
}
```

In this example, TreeType is the flyweight object containing the intrinsic state (name, color, texture). The TreeFactory manages the pool of TreeType objects. The Tree class represents the context, holding the extrinsic state (x, y coordinates) and a reference to a TreeType.
This implementation allows for efficient memory usage when creating a large number of trees with shared characteristics, as the intrinsic state is shared among multiple tree objects[1](https://refactoring.guru/design-patterns/flyweight)[4](https://www.carloscaballero.io/understanding-the-flyweight-design-pattern/).

The Flyweight pattern in Apex is particularly useful when:
* The application needs to support a large number of objects.
* The objects contain duplicate state which can be extracted and shared.
* Memory usage is a concern, especially within Salesforce governor limits[5](https://salesforce.stackexchange.com/questions/424958/design-patterns-benefits-of-using-with-apex-code).

By using the Flyweight pattern, Salesforce developers can optimize memory usage and improve performance in scenarios involving large numbers of similar objects[6](https://www.linkedin.com/pulse/lighten-load-optimize-your-code-flyweight-pattern-stefano-santilli)