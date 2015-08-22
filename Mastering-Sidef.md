### Introduction

There are many <i>secrets</i> and idioms that are not described in the main documentation, therefore this page has been created to show as many as possible of the <i>hidden</i> features of the language.


### Obfuscation

Can Sidef code be obfuscated? The answer is definitely <b>YES</b>! There are many built-in operators and fancy delimiters which help you do this:

```ruby
(:«2 A 4 H 1 J 3 S»...)[1..4]map{static(ß)=+<tsu rehton fedi
rekca>,.+(ß<<1pop.reverse+(?ß.len ?32.chr :%\,\))}.'join'say
```

Or learn some useful shortcuts, and do this:

```ruby
var tree = :Just::another::Sidef::hacker::;

{{ say tree.first }
    do while {tree = tree.second -> is_a(Pair)}
}.capture.split.join(' ').say;
```

instead of this:

```ruby
Pair.new(
    "Just" => Pair.new(
        "another" => Pair.new(
            "Sidef" => Pair.new(
                "hacker" => "END"
            )
        )
    )
);

var strings = [];
while (true) {
    strings.append(tree.first);
    if (tree.second.is_a(Pair)) {
        tree = tree.second;
    } else {
        break;
    }
};
say strings.join(' ');
```

## Shortcuts

Let's look at some alternatives for writing faster and easier to read Sidef code:

### Arrays

Literal array of words:
```ruby
['hello', 'world'];
«hello world»;
<hello world>;
```

Array with consecutive numbers: 
```ruby
[1,2,3,4];
1..4;
```

Array contains `obj`:
```ruby
[1,2,3].contains(2);
2 ~~ 1..3;            # exists in array
2 ~~ 1...Math.inf;    # exists in range
```

### Strings

Quoting a single word:
```ruby
'word';
:word;
```

Quoting a string:
```ruby
"this is a string";
%!this is a string!;
%(this is a string);
```

### Hash

Creating a new hash with `Hash.new`
```ruby
Hash.new('key', 'value');
Hash.new(key => 'value');
```

Because hashes are used so often, `:` is an alias for `Hash.new`:
```ruby
:(key => :value);
:(:key, 'value');
:(key: 'value');
:(key: :value);
```

New hash from array:
```ruby
<a 1 b 2 c 3>.to_hash;
:(<a 1 b 2 c 3>...);
```

### Regex

Captured values from regular expressions:
```ruby
var match = ("Sidef <3 Perl" =~ /^(\S+)/);
if (match.is_successful) {
   say match.cap[0];
}
```

Same thing, using the `$1` variable:
```ruby
if ("Sidef <3 Perl" =~ /^(\S+)/) {
   say $1;
}
```

### Functions

Functions, classes and structures support fancy delimiters around the list of parameter names:
```ruby
func add „x, y” {
   x + y;
}
```

However, you can't use the curly brackets `{}` to enclose the parameter names because the parser gets confused.

Call function with named parameters:
```ruby
add(x: 13, y: 29);   # x = 13; y = 29;
add(y: 29, x: 13);   # x = 13; y = 29; (the order doesn't matter)
```

Named parameters stored inside an `Hash`:
```ruby
var h = :(
   x: 13,
   y: 29,
);

say add(h.pairs...);
```

### Classes

Accessing instance variables:
```ruby
class Person(name, age) {

}

var pers = Person(name: "John Smith", age: 34);
say pers[:name];    # same as: pers.name;
say pers[:age];     # same as: pers.age;
```