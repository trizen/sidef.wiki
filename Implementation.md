This page tries to describe the actual implementation of Sidef language and how the code is parsed and executed, along with other internal details of the language.

- The most elementary data types of Sidef, are:
 - bool
 - nil
 - string
 - number
 - char
 - byte
 - regexp
 - file
 - directory
 - pipe

- From this types, more complex types can be created, like:
 - array
 - pair
 - chars
 - bytes
 - hash
 - block
 - file handle
 - file stat
 - directory handle
 - pipe handle

## Parsing of data-type objects

The elementary types are created at compile-time, while the complex types brings into existence only at run-time. To understand how the parser works, please assume the following code:
```ruby
'this is a string'.say;
```

- The main phases of the parser are:
 1. object (+indices)?
 2. (method (+arguments)? (+indices)?)(s?)

Which means that in the main phase, the parser expects and object, followed by zero ore more optional array-like indices (`[]`), then it expects zero or more methods for the self object. Each method can have arguments and/or array-like indices for the returned object.

The **object-phase** parses all the data types of the language, including other objects about we will talk in a moment.

* Here is an example of some data types:
```ruby
'abc';               # string
false;               # bool
1234.56;             # number
[1,2,3,4];           # array
/^[a-z_]+/;          # regex
```
_...and some others._

The Perl code for the `String` object looks like this:
```perl
package Sidef::Types::String::String {
    sub new {
        my (undef, $str) = @_;
        bless \$str;
    }

   # ... more methods here ...

    sub say {
        my ($self) = @_;
        print "$$self\n";
    }
}
```

The parser starts from the beginning of the provided code and looks for an object.

```ruby
'this is a string'.say;
^
```

When `'` is encountered, it already knows that this must be a string, so it takes its content:

```ruby
'this is a string'.say;
 ^--------------^
```

and returns a new string object:
```perl
Sidef::Types::String::String->new('this is a string');
```

The position is advanced with length of the parsed code and the object is then appended to the data structure, as:
```perl
{
    self => Sidef::Types::String::String->new('this is a string')
}
```

Now, the parser enters the second phase where it expects one or more methods for the `self` object:
```ruby
'this is a string'.say;
                  ^
```

* In Sidef we have three method separators: `.`, `->` and whitespace, each with a special meaning:
 - dot (`.`) appends the method to the object that precedes the dot
 - arrow (`->`) appends the method to the object returned by the whole left-side expression
 - whitespace appends the method on the left-side object (almost like `.`)

In our code, we have `.` which tell the parser to add the method to the object which precedes the dot.

```ruby
'this is a string'.say;
                   ^-^
```

so it adds the method to the data structure as:
```perl
{
    call => [{method => 'say'}],
    self => Sidef::Types::String::String->new('this is a string')
}
```

If it encounters `;`, it knows that this is the end of an expression, so it starts over from the _object-phase_, expecting an object, but now it encounters the end of code. Before returning the data structure, it makes some checks (and some optimizations, optionally), then it returns:
```perl
my $structure = {
    main => [
        {
            call => [{method => 'say'}],
            self => Sidef::Types::String::String->new('this is a string'),
        }
    ]
};
```

Next, the data structure is sent to the executor which will traverse the data structure step-by-step and execute the code by calling the object-methods. First, it starts in the `main` namespace and iterates over statements. If a `self` object is encountered, it checks whether it has a `call` keyword, then iterates over the methods of this array, calling each method on the object returned by previous method.

A basic implementation of the executor looks like this:
```perl
foreach my $statement (@{$structure->{main}}) {
    if (exists $statement->{self}) {
        my $self = $statement->{self};
        if (exists $statement->{call}) {
            foreach my $call (@{$statement->{call}}) {
                my $method = $call->{method};
                $self = $self->$method;
            }
        }
    }
}
```

## Parsing of abstract objects

This phase also includes some abstract objects, like `if`, `while`, `break`, `return`, etc..., which are not data types, but are objects.

To parse an abstract object, the parser does not consume its input. It looks ahead for a keyword and returns the corresponding Perl object.

After the _object-phase_ comes the _method-phase_, and while we are still at the same position, the method will have same name as that of the self-object.

To understand this process, let's parse the following `return` statement:
```ruby
return('abc');
```

1. The parser enters the _object-phase_:
```ruby
Input:    return('abc');
Output:   Sidef::Types::Block::Return->new;
```

* Structure after the _object-phase_:
```perl
{
    self => Sidef::Types::Block::Return->new
}
```

2. The parser enters the _method-phase_:
```ruby
Input:    return('abc');
Output:   'return'
```

* Structure after the _method-phase_:
```perl
{
    call => [{method => 'return'}],
    self => Sidef::Types::Block::Return->new
}
```

3. After the _method-phase_, the parser enters the _argument-phase_:
```ruby
Input:    ('abc');
Output:   Sidef::Types::String::String->new('abc')
```

* The final structure of the `return` statement:
```perl
{
    call => [{method => 'return', arg => [Sidef::Types::String::String->new('abc')]}],
    self => Sidef::Types::Block::Return->new
}
```

***

Let's look at some more complicated code which includes more features of the language:
```ruby
func fib(n) {
    if (n < 2) { return n };
     fib(n-2) + fib(n-1);
}
```

Now, the parser encounters a keyword, which is `func`. This tells us that this is a function definition, we expect an optional name for our function, optional parameters the function can take, and a required body of the function, which is enclosed in curly braces.

The block is a sub-program which can include zero or more statements, including other blocks.

## BE CONTINUED...