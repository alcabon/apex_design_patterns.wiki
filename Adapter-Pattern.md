# Adapter Pattern

The Adapter pattern is a structural design pattern that allows objects with incompatible interfaces to work together. In Apex, this pattern is particularly useful for integrating external systems or legacy code with Salesforce.

## Key Concepts

* Target Interface: The interface that the client code expects to work with.
* Adaptee: The existing class with an incompatible interface.
* Adapter: A class that implements the target interface and wraps the adaptee.

## Implementation Example

Here's an example of the Adapter pattern in Apex, integrating a legacy external payment system with Salesforce:

```apex
// Target Interface
public interface IPaymentProcessor {
    void processPayment(Decimal amount);
}

// Adaptee (Legacy Payment System)
public class LegacyPaymentSystem {
    public void makePayment(String amount) {
        System.debug('Processing payment of $' + amount + ' through legacy system');
    }
}

// Adapter
public class PaymentSystemAdapter implements IPaymentProcessor {
    private LegacyPaymentSystem legacySystem;
    
    public PaymentSystemAdapter() {
        this.legacySystem = new LegacyPaymentSystem();
    }
    
    public void processPayment(Decimal amount) {
        String amountString = String.valueOf(amount);
        legacySystem.makePayment(amountString);
    }
}

// Client code
public class PaymentProcessor {
    private IPaymentProcessor paymentProcessor;
    
    public PaymentProcessor(IPaymentProcessor processor) {
        this.paymentProcessor = processor;
    }
    
    public void executePayment(Decimal amount) {
        paymentProcessor.processPayment(amount);
    }
}
```

Usage:

```apex
IPaymentProcessor adapter = new PaymentSystemAdapter();
PaymentProcessor processor = new PaymentProcessor(adapter);
processor.executePayment(100.50);
```

This implementation allows the Salesforce system to work with the legacy payment system without modifying the existing code. The Adapter pattern is particularly useful in Salesforce when integrating external systems or working with incompatible APIs[7](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_commercepayments_adapter_intro.htm).