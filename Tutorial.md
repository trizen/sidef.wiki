### What is Sidef?

Sidef is an interpreted programming language, written in Perl and influenced by Ruby, Go, and JavaScript.

## Installation

To install Sidef, download the [latest version](https://github.com/ioanaf/sidef/archive/Home.zip), unzip it and follow the installation steps:
> `perl Build.PL`<br/>
> `./Build test`<br/>
> `sudo ./Build install --install_path script=/usr/bin`
***

For packaging Sidef, run:<br/>
> `perl Build.PL --destdir "/my/package/path" --installdirs vendor`<br/>
> `./Build test`<br/>
> `./Build install --install_path script=/usr/bin`
***

If the installation succeeded, you should be able to run the <i>sidef</i> command:
> `sidef -h`
***

## Creating the first Sidef script

A Sidef script can be written in any text editor, and, by convention, it has the **.sf** extension.

The content of a simple _Hello World_ program looks like this:

```ruby
#!/usr/bin/sidef

say "Hello, 世界";
```
***

If we save the content in a new file, called **hello.sf**, we can execute the code by running:
> sidef hello.sf
***

## Syntax

The syntax of Sidef looks very much like the syntax of Ruby or JavaScript, but we'll see that there are important differences compared to other programming languages syntax.

In Sidef, the whitespace is relevant, especially in separating operators from objects:
```ruby
1+2 * 3+4;    # means: (1+2) * (3+4)
```

<br/>Be very careful at the `=` operator. It's <b>NOT</b> an operator, nor a special token. It's a method. In fact, Sidef is made only from <i>objects</i> and <i>methods</i>. I lied when I said that `+` and `*` are operators. I may write <i>operator</i>, but I really mean <i>method</i>. Keep in mind that there is no such thing as <i>operator precedence</i> in Sidef.

```ruby
var x = 1 + 2;     # WRONG!!! It means: ((var x = 1) + 2);
var x = (1 + 2);   # Correct.
var x = 1+2;       # Also correct.
```

### Keywords

There are some keywords in Sidef, which are better described as built-in functions.

```ruby
print                                    # print a list of arguments to the standard output
println                                  # same as 'print' but with a newline character at the end
printf                                   # formats and prints a string to the standard output
say                                      # alias for 'println'

nil                                      # 'not initialized' value
true                                     # boolean representation for a true value
false                                    # boolean representation for a false value

if                                       # 'if' condition
while                                    # 'while' condition
for                                      # 'for' loop
foreach                                  # alias for 'for'
try                                      # 'try/catch' statement
switch                                   # 'switch/case' statement
given                                    # alias for 'switch'
continue                                 # fall-through in a 'switch/case' statement
return                                   # stop anything and return a value from a function
break                                    # break the current loop
next                                     # go to the next loop iteration

require                                  # load a Perl module
include                                  # load a Sidef module
```

### Unary operators

Unary operators are those operators which can take only one argument. In Sidef we have the following unary operators:

```ruby
+                                        # same object
-                                        # the negative value of a number
~                                        # the 'not' value of a number
&                                        # takes reference to a variable
\                                        # alias for '&'
*                                        # dereference
:                                        # initializes a new hash
!                                        # the negation of a boolean value
```

Examples:
```ruby
var x = 42;

say +x;            #  42
say -x;            # -42
say ~x;            # -43
say !(true);       # false

# Create a new hash with ':'
var hash = :(
   "key" => "value"
);

var ref = \hash;         # referencing
var original = *ref;     # dereferencing
```

### Core objects

This objects deal with the data types in Sidef and implements the useful methods visible to the user.

```ruby
Array
File
Fcntl
Dir
Arr Array
Hash
Str String
Num Number
Math
Pipe
Byte Bytes
Chr Char
Chrs Chars
Bool
Sys
Sig
Regex
Time
```

Ignoring the performance differences, a string `""` is just the same thing as `String.new()`.

```ruby
[1,2,3];                   # same as: Array.new(1,2,3);
                           # same as: 1..3;

true;                      # same as: Bool.new(1);
false;                     # same as: Bool.new();

say "hello";               # same as: Sys.say("hello");
/^some[regex]?/i;          # same as: Regex.new('^some[regex]?', 'i');
:("key" => "value");       # same as: Hash.new("key", "value");
```

### Methods

Methods are not statically defined inside the compiler, so they can be anything you like, even expressions which evaluates to a string.

```ruby
obj.method(arg);
```

There are two method separators in Sidef: `.` and `->`.

```ruby
20 + 5.sqrt;    # means: (20 + (5.sqrt))
20 + 5->sqrt;   # means: ((20 + 5).sqrt)
```

`->` will make everything, from the left side of it, a single expression and applies the method on the result returned by the expression, but `.` will just apply the method on the object which precedes the dot.

Space is also important in separating methods from objects:

```ruby
20 + 5 . sqrt;  # means: ((20 + 5).sqrt)
20 + 5 sqrt;    # same as above
```

In the above example, the methods are linear and are executed sequentially.

As said above, Sidef supports run-time defined methods as well, so we can write something like this when is really needed:
```ruby
say ( 50->( ['+', '-'][2.rand] )(30) );   # prints 20 or 80
```

When a method is not found for a given object, Sidef will warn you about this at run-time.

## Variables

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

Any method applied to a variable is applied to the object stored inside the variable.<br/>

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

Special `:` at the end of a method returns the original variable.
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

Appending the `=` sign at the end of arithmetic operators, the variable will be changed in place:
```ruby
var x = 5;
x += 10;
say x;       # prints: 15
```

### Variable types

In Sidef exists three kinds of variables: <b>static variables</b>, <b>stack variables</b> and <b>run-time</b> variables.<br/>


<b>STATIC VARIABLES</b>

This way of declaring variables is the fastest and the most efficient way, but are very rarely used. A variable of this kind is static, declared at compile-time and block-scoped.<br/>

```ruby
static someName = "Sidef";
```

<b>STACK VARIABLES</b>

This variables are also declared at compile-time, but are more dynamically. They have a stack hidden inside them, which helps with recursive blocks and recursive functions.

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

They are semi-declared at compile-time, but brings into existence only at run-time. Their scope is determined based on the place on which they are declared. They are best used inside recursive functions.<br/>

Run-time variable declaration:
```ruby
x = 23;    # x is 23
(y = 10);  # y is undefined outside the parentheses!
my z;      # run-time declaration, but not defined!
```
***
