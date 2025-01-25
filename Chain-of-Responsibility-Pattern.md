# Chain of Responsibility Pattern

The Chain of Responsibility pattern is a behavioral design pattern that allows an object to pass a request along a chain of handlers. Each handler in the chain decides either to process the request or to pass it to the next handler[1](https://www.geeksforgeeks.org/chain-responsibility-design-pattern/).

## Key concepts of the Chain of Responsibility pattern in Apex:

* Handler Interface: Defines methods for handling requests and setting the next handler.
* Concrete Handlers: Implement the handler interface, processing specific requests or passing them along.
* Client: Initiates the request to the first handler in the chain.

## Example implementation in Apex:

```apex
// Handler Interface
public interface SupportHandler {
    void handleRequest(Request request);
    void setNextHandler(SupportHandler nextHandler);
}

// Concrete Handler
public class Level1SupportHandler implements SupportHandler {
    private SupportHandler nextHandler;

    public void setNextHandler(SupportHandler nextHandler) {
        this.nextHandler = nextHandler;
    }

    public void handleRequest(Request request) {
        if (request.getPriority() == Priority.BASIC) {
            System.debug('Level 1 Support handling basic request');
        } else if (nextHandler != null) {
            nextHandler.handleRequest(request);
        }
    }
}

// Client usage
public class SupportSystem {
    public static void processRequest(Request request) {
        SupportHandler level1 = new Level1SupportHandler();
        SupportHandler level2 = new Level2SupportHandler();
        SupportHandler level3 = new Level3SupportHandler();

        level1.setNextHandler(level2);
        level2.setNextHandler(level3);

        level1.handleRequest(request);
    }
}
```

This pattern is beneficial in Apex for:

* Decoupling request senders from receivers.
* Dynamically adding or removing responsibility handlers.
* Avoiding conditional complexity in request processing.
* Implementing flexible request handling in Salesforce applications[3](https://justasalesforceblog.wordpress.com/2023/10/29/routing-your-apex-rest-requests-using-chain-of-responsibility-pattern/).

The Chain of Responsibility pattern enhances code maintainability and scalability, particularly useful in complex Salesforce systems with multiple processing steps or approval chains.
