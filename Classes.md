Things start to get a little bit more complex. If you're not familiar with classes, you might say "_What the hell is a class?_".<br/>
Well, a class is a just a distinct group of functions which we now call them <i>methods</i>, and a bunch of class variables.

```ruby
class Person (name, age, address) {
    func position (self) {
        # GPS.locate(self.address);
    }

    func increment_age (self, amount) {
         self.age(self.age + amount);
    }
}

var obj = Person.new("John", 50, "St. Foo");
say obj.age;               # prints: 50
say obj.name;              # prints: "John"

obj.name("Bar");           # changes name to "Bar"
say obj.name;              # prints: "Bar"

obj.increment_age(1);      # increments age by 1
say obj.age;               # prints: 51
```

Classes in Sidef are a little bit different than traditional classes. Values of a class are accessible via a method call which can either `get` or `set` a value, so the programmer don't need to worry about creating separated `get_*` and `set_*` methods.