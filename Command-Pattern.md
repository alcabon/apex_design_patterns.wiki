# Command pattern

The Command pattern, also known as the Action pattern, is a behavioral design pattern that encapsulates a request as an object, allowing for parameterization of clients with different requests, queuing of requests, and support for undoable operations.

## Key concepts of the Command pattern in Apex:

* Command Interface: Defines a common interface for all concrete commands, typically with an execute() method.
* Concrete Command: Implements the Command interface and contains the actual logic for performing the action.
* Invoker: Holds the Command object and triggers its execution.
* Receiver: Contains the business logic to carry out the requested action.
* Client: Creates and configures concrete Command objects.

## Example implementation in Apex:

```apex
// Command Interface with undo
public interface ICommand {
    void execute();
    void undo();
}

// Concrete Command
public class CreateAccountCommand implements ICommand {
    private Account account;
    private AccountReceiver receiver;
    
    public CreateAccountCommand(Account acc, AccountReceiver rcv) {
        this.account = acc;
        this.receiver = rcv;
    }
    
    public void execute() {
        receiver.createAccount(account);
    }
    
    public void undo() {
        receiver.deleteAccount(account);
    }
}

// Receiver
public class AccountReceiver {
    public void createAccount(Account acc) {
        insert acc;
        System.debug('Created account: ' + acc.Name);
    }
    
    public void deleteAccount(Account acc) {
        delete acc;
        System.debug('Deleted account: ' + acc.Name);
    }
}

// Invoker with command history
public class AccountInvoker {
    private List<ICommand> commandHistory = new List<ICommand>();
    
    public void executeCommand(ICommand cmd) {
        cmd.execute();
        commandHistory.add(cmd);
    }
    
    public void undoLastCommand() {
        if (!commandHistory.isEmpty()) {
            ICommand lastCommand = commandHistory.remove(commandHistory.size() - 1);
            lastCommand.undo();
        }
    }
}

// Client usage
public class CommandPatternDemo {
    public static void runDemo() {
        Account newAccount = new Account(Name = 'Test Account');
        AccountReceiver receiver = new AccountReceiver();
        ICommand createCommand = new CreateAccountCommand(newAccount, receiver);
        
        AccountInvoker invoker = new AccountInvoker();
        
        // Execute command
        invoker.executeCommand(createCommand);
        
        // Undo last command
        invoker.undoLastCommand();
    }
}
```

The CreateAccountCommand implements both execute() and undo() methods.
The AccountReceiver now has methods for both creating and deleting accounts.
The AccountInvoker maintains a history of executed commands and provides an undoLastCommand() method.

This implementation allows for:
* Executing commands (creating accounts)
* Undoing the last executed command (deleting the last created account)
* Maintaining a history of executed commands

This pattern is particularly useful in Salesforce for:

* Implementing complex, multi-step processes that may need to be reversed.
* Creating audit trails of actions performed.
* Building undo/redo functionality in custom Salesforce applications.
* Managing transactions that span multiple objects or operations.

By incorporating do/undo functionality, the Command pattern becomes even more powerful for handling complex business logic and user interactions in Salesforce applications.

This pattern is beneficial in Apex for:
* Decoupling the object that invokes the operation from the object that performs the operation.
* Implementing undo/redo functionality.
* Queueing and executing requests at different times.
* Structuring business logic into discrete actions.

The Command pattern enhances flexibility and extensibility in Salesforce applications, particularly when dealing with complex workflows or operations that need to be parameterized[1](https://www.sfdcblogs.com/post/command-design-pattern-in-apex)[3](https://www.salesforcechacha.com/p/design-patterns-salesforce-c33f).
