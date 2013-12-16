Hashes are used to quickly locate a data record (e.g., a dictionary definition) given its search key.

```ruby
var hash = :(
    "name" => "foo",
    "age"  => -1,
);
```

Working with hashes is just like working with arrays, but instead of number index, a string is required instead.

```ruby
say hash['name'];   # fetches the value for 'name'
```

Changing a value:
```ruby
hash['age'] = 99;
```

### Splices

Just like arrays, hashes supports splices too.

```ruby
var splice = hash["key1", "key2", "key3"];

# changing the value in the original hash
splice["key1"] = 123;
```

### Working with hashes

Hashes, like everything else, are objects which have many methods built-in, helping in dealing with hash tables.<br/>

Sorting by value:
```ruby
# Sorting in ascending order
var asc_array = hash.sort_by{|__,b| b};

# Sorting in descending order
var des_array = hash.sort_by{|__,b| b}.reverse;
```

For sorting the keys based on values, you can use traditional key-sorting:
```ruby
# Sorting in ascending order
var keys_array = hash.keys.sort({|a,b| hash[a] <=> hash[b]});

# Sorting in descending order
var keys_array = hash.keys.sort({|a,b| hash[b] <=> hash[a]});
```

For more methods, see: [Hash.pod](https://github.com/ioanaf/sidef/blob/master/lib/Sidef/Types/Hash/Hash.pod)