Like mathematically functions, Sidef's functions can be recursive, take arguments and return values.

```ruby
func hello (name) {
   say "Hello, #{name}!";
}

hello("Sidef");
```

Recursive functions:
```ruby
func factorial (n) {
   (n > 1) && (
       return (n * factorial(n - 1));
   );
   return n;
}

say factorial(5);  # prints: 120
```

Anonymous functions:
```ruby
{ # fibonacci
    func (n) {
        n < 2 ? n
              : ((__FUNC__(n-2)) + (__FUNC__(n-1)));
    }(_).to_s.say;
} * 10;
```