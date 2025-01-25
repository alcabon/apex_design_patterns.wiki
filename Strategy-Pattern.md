# Strategy Pattern

The Strategy pattern is a behavioral design pattern that allows you to define a family of algorithms, encapsulate each one, and make them interchangeable. It lets the algorithm vary independently from clients that use it.

## Key Concepts

* Strategy Interface: Defines a common interface for all concrete strategies.
* Concrete Strategies: Implement the strategy interface, providing specific algorithms.
* Context: Maintains a reference to a Strategy object and can switch between different strategies.

## Implementation Example

Here's an example of the Strategy pattern in Apex, representing different sorting algorithms:

```apex
// Strategy Interface
public interface SortStrategy {
    List<Integer> sort(List<Integer> numbers);
}

// Concrete Strategies
public class BubbleSort implements SortStrategy {
    public List<Integer> sort(List<Integer> numbers) {
        // Bubble sort implementation
        System.debug('Sorting using Bubble Sort');
        return numbers;
    }
}

public class QuickSort implements SortStrategy {
    public List<Integer> sort(List<Integer> numbers) {
        // Quick sort implementation
        System.debug('Sorting using Quick Sort');
        return numbers;
    }
}

// Context
public class Sorter {
    private SortStrategy strategy;
    
    public void setStrategy(SortStrategy strategy) {
        this.strategy = strategy;
    }
    
    public List<Integer> performSort(List<Integer> numbers) {
        return strategy.sort(numbers);
    }
}
```

Usage:

```apex
Sorter sorter = new Sorter();
List<Integer> numbers = new List<Integer>{3, 1, 4, 1, 5, 9, 2, 6, 5, 3};

// Using Bubble Sort
sorter.setStrategy(new BubbleSort());
List<Integer> bubbleSorted = sorter.performSort(numbers);

// Using Quick Sort
sorter.setStrategy(new QuickSort());
List<Integer> quickSorted = sorter.performSort(numbers);
```

## Benefits
* Flexibility: Allows for easy switching between algorithms at runtime[1](https://jetbi.com/blog/apex-design-patterns-singleton-strategy-decorator-facade-composite-bulk-state-transition)[3](https://technogeeksfdc.com/2023/01/31/strategy-pattern-in-apex-a-guide-to-better-code-design-in-salesforce/).
* Encapsulation: Each algorithm is encapsulated in its own class, promoting better organization[3](https://technogeeksfdc.com/2023/01/31/strategy-pattern-in-apex-a-guide-to-better-code-design-in-salesforce/).
* Reusability: Strategies can be reused across different contexts[3](https://technogeeksfdc.com/2023/01/31/strategy-pattern-in-apex-a-guide-to-better-code-design-in-salesforce/).
* Scalability: New strategies can be added without modifying existing code[3](https://technogeeksfdc.com/2023/01/31/strategy-pattern-in-apex-a-guide-to-better-code-design-in-salesforce/).

The Strategy pattern is particularly useful in Apex when dealing with complex conditional statements or when multiple algorithms need to be supported for the same operation[1](https://jetbi.com/blog/apex-design-patterns-singleton-strategy-decorator-facade-composite-bulk-state-transition)[3](https://technogeeksfdc.com/2023/01/31/strategy-pattern-in-apex-a-guide-to-better-code-design-in-salesforce/). It's especially valuable in scenarios where different sorting, calculation, or processing methods need to be applied based on runtime conditions or user preferences