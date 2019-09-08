# Standard Use Case

Suppose you have a java class like this:
```
class Person {
    private String firstName;
    private String lastName;
}
```
Usually you would write getter and setter methods for the fields to allow read and write access.
There are at least two feature that are impossible to implement now:
* immutability  
Having setters on a class makes it possible to change the instances at any time.
* validation
Since there's no defined change phase for an object, there is no defined time to check whether the object is valid.  

One solution is the definition of a constructor that sets all fields and validates the objects state.
The drawback is a constructor that's virtually unreadable. Check out '''javax.ws.rs.core.NewCookie``` for a stunning example. The alternative ist the use of a separate builder class that constructs the object.

There is no single standard pattern for the design of builders. The builder generator provides one
possible design with some variations. You might want to generate a separate Builder class that looks like this:
```
public class PersonBuilder {
    private Person product;

    public PersonBuilder() {
        product = new Person();
    }

    public PersonBuilder withFirstName(String firstName) {
        product.firstName = firstName;
        return this;
    }

    public PersonBuilder withLastName(String lastName) {
        product.lastName = lastName;
        return this;
    }

    public Person build() {
        return product;
    }
}
```
The Builder has several parts:
1. A constructor that creates a builder
2. A field `product` to hold the instance the builder shall produce 
3. A mutator function that changes the content of a single field
4. A build method that returns the object created and configured

A typical use for th builder looks like this:
```
Person pysicist = new PersonBuilder() //
    .withFirstName("Albert") //
    .withLastName("Einstein") //
    .build();
```
This builder implementation has several properties
* The productclass (`Person`) does not need a monster constructor
* The mutator methods can be chained in a fluent like manner
* The build method can be used to perform validation

The builder method can be called several times and will always return the same object.  
  
