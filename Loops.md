Creating loops in Sidef is simple as it can get.

`while` loop:
```ruby
while (true) {
  println( "Sidef is looping!" );
}
```

Repetition block:
```ruby
{ |n|
  say "Hello there! (#{n})";
} * 10;
```

Recursive block:
```ruby
{
  say "Hello, World!";
  __BLOCK__.run;
}.run;
```

`for` loop:
```ruby
for (var i = 0; i <= 10; i++) {
   say i;
}
```

Iteration over arrays:
```
var arr = [2, 3, 5, 7, 11];
for arr { |item|
    say item;
}
```

Things to remember:
 1. `run` is used for running blocks of code.
 2. `for` loop is used for iteration.
 3. `while` is used to run the block as long as the condition is `true`.
 4. `|x,y,z|` is used to capture the block arguments in variables.
 5. Any block is an object, so it can be stored in variables and executed at any time.