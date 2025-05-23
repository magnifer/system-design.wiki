### The Strategy Pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

![image](https://github.com/user-attachments/assets/7441eab5-e921-4702-bec6-f974a48d9672)

### When to Implement:
* Use the Strategy pattern when you want to use different variants of an algorithm within an object and be able to switch from one algorithm to another during runtime.
* Use the Strategy pattern when you want to use different variants of an algorithm within an object and be able to switch from one algorithm to another during runtime.
* Use the Strategy pattern when you want to use different variants of an algorithm within an object and be able to switch from one algorithm to another during runtime.
* Use the pattern when your class has a massive conditional statement that switches between different variants of the same algorithm.

### How to Implement:
* In the context class, identify an algorithm that’s prone to frequent changes. It may also be a massive conditional that selects and executes a variant of the same algorithm at runtime.
* Declare the strategy interface common to all variants of the algorithm.
* One by one, extract all algorithms into their own classes. They should all implement the strategy interface.
* In the context class, add a field for storing a reference to a strategy object. Provide a setter for replacing values of that field. The context should work with the strategy object only via the strategy interface. The context may define an interface which lets the strategy access its data.
* Clients of the context must associate it with a suitable strategy that matches the way they expect the context to perform its primary job.

### Pros:
* You can swap algorithms used inside an object at runtime.
* You can isolate the implementation details of an algorithm from the code that uses it.
* You can replace inheritance with composition.
* Open/Closed Principle. You can introduce new strategies without having to change the context.

### Cons:
* Clients must be aware of the differences between strategies to be able to select a proper one.
* If you only have a couple of algorithms and they rarely change, there’s no real reason to overcomplicate the program with new classes and interfaces that come along with the pattern.