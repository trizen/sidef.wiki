Conditional expression are almost the same in most programming languages and _Sidef_ will not make an exception, so we'll have the classic <b>if</b>, <b>while</b> and <b>for</b> conditional expressions.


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

Given/when is recommended for <i>when</i>ing real objects:
```
given (someChar)
  when ('a') do { say "a" }
  when ('b') do { say "b" }
  default { say "None!" }
end
```

Switch/case is recommended for <i>casing</i> boolean expressions:
```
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

<b>case</b> and <b>when</b> methods can be used together:
```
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

**NOTE**
>    `case` will execute the block if its argument is `true`.<br/>
>    `when` will execute the block it its argument is the same as the given/switch argument.<br/>
>    `given` and `switch` are synonyms.