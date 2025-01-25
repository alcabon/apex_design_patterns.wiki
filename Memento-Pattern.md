# Memento Pattern

The Memento pattern is a behavioral design pattern that allows capturing and restoring an object's internal state without violating encapsulation. In Apex, this pattern can be particularly useful for implementing undo functionality or saving snapshots of an object's state.

## Key Concepts

* Originator: The object whose state needs to be saved and restored.
* Memento: An object that stores the internal state of the Originator.
* Caretaker: Manages and stores Memento objects without modifying their contents.

## Implementation Example

Here's an example of the Memento pattern in Apex:

```apex
// Memento class
public class TextEditorMemento {
    private String content;
    
    public TextEditorMemento(String content) {
        this.content = content;
    }
    
    public String getContent() {
        return content;
    }
}

// Originator class
public class TextEditor {
    private String content;
    
    public void setContent(String content) {
        this.content = content;
    }
    
    public String getContent() {
        return content;
    }
    
    public TextEditorMemento save() {
        return new TextEditorMemento(content);
    }
    
    public void restore(TextEditorMemento memento) {
        content = memento.getContent();
    }
}

// Caretaker class
public class History {
    private List<TextEditorMemento> mementos = new List<TextEditorMemento>();
    
    public void push(TextEditorMemento memento) {
        mementos.add(memento);
    }
    
    public TextEditorMemento pop() {
        if (!mementos.isEmpty()) {
            return mementos.remove(mementos.size() - 1);
        }
        return null;
    }
}

// Usage
public class MementoDemo {
    public static void runDemo() {
        TextEditor editor = new TextEditor();
        History history = new History();
        
        editor.setContent('First version');
        history.push(editor.save());
        
        editor.setContent('Second version');
        history.push(editor.save());
        
        editor.setContent('Third version');
        
        System.debug('Current content: ' + editor.getContent());
        
        editor.restore(history.pop());
        System.debug('After first undo: ' + editor.getContent());
        
        editor.restore(history.pop());
        System.debug('After second undo: ' + editor.getContent());
    }
}
```

This implementation demonstrates how the Memento pattern can be used to implement an undo feature in a text editor. The pattern is beneficial in Apex for:

* Implementing undo/redo functionality in complex Salesforce applications.
* Saving and restoring object states without exposing internal details.
* Creating snapshots of object states for versioning or checkpointing.
* Simplifying rollback mechanisms in multi-step processes or workflows.

By using the Memento pattern, Salesforce developers can create more robust and user-friendly applications, especially when dealing with complex state management scenarios.