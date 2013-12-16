Conditional expression are almost the same in most programming languages and _Sidef_ will not make an exception, so we'll have the classic `if`, `while` and `for` conditional expressions.


```
if (bool) {

}
elsif (bool) {

}
else {

}
```

```
while (bool) {

}
```

```
for (var i = 0; i <= 10; i++) {

}
```

Also, we have the ternary operator and the <i>case and switch statements</i>:
```
bool ? (true) : (false);
```

Given/when is recommended for `when`ing real objects:
```ruby
given (someChar)
  when ('a') do { say "a" }
  when ('b') do { say "b" }
  default { say "Unknown!" }
end
```

Switch/case is recommended for `case`ing boolean expressions:
```ruby
switch (var value = someFunction())
  case (value == 0) do {
       say "Null value!";
  }
  case (value < 0) do {
       say "Negative value!";
  }
  default {
       say "Positive value!";
  }
end;
```

`case` and `when` methods can be used together:
```ruby
switch (var value = someFunction())
  case (value < 0) do {
       say "Negative value!";
  }
  when (0) do {
       say "Null value!";
  }
  when (1) do {
       say "Value is: 1";
  }
  default {
       say "Value is greater than 1!";
  }
end;
```

When a value is found, the statement breaks automatically, but we have the `continue` keyword which will make the statement not to brake.

```ruby
switch (1)
   when (2 - 1) do {
      say "It's 2-1.";
      continue;       # will fall through
   }
   when (3 - 2) do {
      say "It's 3-2.";
   }
end
```

**NOTE**
>    `case` will execute the block if its argument is `true`.<br/>
>    `when` will execute the block it its argument is the same as the given/switch argument.<br/>
>    `end` is optional and exists for reading purposes only.<br/>
>    `given` and `switch` are synonyms.
***