# Decorator Pattern

The Decorator pattern is a structural design pattern that allows adding new behaviors to objects dynamically by placing them inside wrapper objects. In Apex, this pattern is particularly useful for extending functionality without modifying existing code.

## Key Concepts

* Component Interface: Defines the interface for objects that can have responsibilities added to them dynamically.
* Concrete Component: The basic object that can have responsibilities added to it.
* Decorator: Maintains a reference to a Component object and defines an interface that conforms to Component's interface.
* Concrete Decorator: Adds responsibilities to the component.

## Implementation Example

Here's an example of the Decorator pattern in Apex, using a weather reporting system:

```apex
// Component Interface
public interface IWeatherReport {
    String getReport();
}

// Concrete Component
public class BasicWeatherReport implements IWeatherReport {
    public String getReport() {
        return 'Basic weather report';
    }
}

// Decorator
public abstract class WeatherDecorator implements IWeatherReport {
    protected IWeatherReport weatherReport;
    
    public WeatherDecorator(IWeatherReport report) {
        this.weatherReport = report;
    }
    
    public virtual String getReport() {
        return weatherReport.getReport();
    }
}

// Concrete Decorators
public class TemperatureDecorator extends WeatherDecorator {
    public TemperatureDecorator(IWeatherReport report) {
        super(report);
    }
    
    public override String getReport() {
        return super.getReport() + ', Temperature: 25°C';
    }
}

public class HumidityDecorator extends WeatherDecorator {
    public HumidityDecorator(IWeatherReport report) {
        super(report);
    }
    
    public override String getReport() {
        return super.getReport() + ', Humidity: 60%';
    }
}
```

Usage:

```apex
IWeatherReport basicReport = new BasicWeatherReport();
IWeatherReport withTemperature = new TemperatureDecorator(basicReport);
IWeatherReport fullReport = new HumidityDecorator(withTemperature);

System.debug(fullReport.getReport());
// Output: Basic weather report, Temperature: 25°C, Humidity: 60%
```

This implementation allows for flexible composition of weather reports with different pieces of information, without modifying the existing classes[1](https://jetbi.com/blog/apex-design-patterns-singleton-strategy-decorator-facade-composite-bulk-state-transition)[3](https://studysection.com/blog/decorator-pattern-in-salesforce-apex/).

The Decorator pattern in Apex is particularly useful when:

* You need to add responsibilities to objects dynamically and transparently[5](https://sfdcarjuna.com/2021/02/27/decorator-design-pattern/).
* You want to extend functionality without subclassing[1](https://jetbi.com/blog/apex-design-patterns-singleton-strategy-decorator-facade-composite-bulk-state-transition).
* You need to display temporary information on a Visualforce page that isn't needed beyond the context of the interaction[5](https://sfdcarjuna.com/2021/02/27/decorator-design-pattern/).

By using the Decorator pattern, Salesforce developers can create more flexible and maintainable code, especially when dealing with complex object structures or when needing to add functionality to existing classes without modifying their code[1](https://jetbi.com/blog/apex-design-patterns-singleton-strategy-decorator-facade-composite-bulk-state-transition)[3](https://studysection.com/blog/decorator-pattern-in-salesforce-apex/)[5](https://sfdcarjuna.com/2021/02/27/decorator-design-pattern/).