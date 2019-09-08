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
