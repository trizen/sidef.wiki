### Variables

Variables can be declared like so:
```ruby
var num = 42;
var str = "42";
var bool = true;
```

Declaring multiple variables on the same line works exactly like expected:

```ruby
var (x, y, z) = (3.14, false, "foo");
```

### Manipulating variables

Any method applied to a variable is applied to the method stored inside the variable.<br/>

```ruby
var x = "sidef";
say x.toUpperCase;   # prints "SIDEF"
```

Special `!` at the end of a method changes the variable in-place (just like in Ruby):
```ruby
var x = "sidef";
x.toUpperCase!;   # notice the '!'
say x;            # prints "SIDEF"
```

Special `:` at the end of a method returns a variable which contains the object returned by the method just called.
```ruby
var x = "sidef";
x.say:.split!('').sort!.join!('');   # prints "sidef" and returns the original variable for 'split'
say x;                               # prints "defis"
```

Special `?` at the end of a method will test the object in boolean context and returns `true` or `false`.
```ruby
var x = "something";
say x.len?;          # true
```

Appending the `=` sign at the end of almost any operator, the variable will be changed in place:
```ruby
var x = 5;
x += 10;
say x;       # prints: 15
```

### Variable types

In Sidef exists two kinds of variables: <b>run-time</b> and <b>compile-time</b> variables.<br/>


<b>COMPILE-TIME VARIABLES</b>

This kind of variable declaration is the most used one and is the most efficient way of declaring variables. A variable of this kind is static and block-scoped.<br/>

Compile-time variable declaration
```ruby
var x = 'o';

{
    x.say;              # o
    var x = 'm';
    x.say;              # m
    {
        x.say;          # m
        var x = 'b';
        x.say;          # b
    }.run;
    x.say;              # m
}.run;

x.say;                  # o
```

<b>RUN-TIME VARIABLES</b>

Its scope is very limited and is internally used for declaring a function's arguments, which helps in creating recursive functions.<br/>

Run-time variable declaration:
```ruby
x = 23;    # x is 23
(y = 10);  # y is undefined outside the parentheses!
```
***
