```ruby
var array = [1, 2, 3, 4, 5];

array[0] = 6;
array[1] = 7;

say array.dump;
```

Array are simple objects which can store other objects. In Sidef, an array can grow as long as the system memory permits it.<br/>

Array autovivification:
```ruby
var array = [];
array[3][4] = "hei";
say array.dump;
```

If you're familiar with Perl, you already know about autovivification. It's the feature responsible for dynamic creation of data structures.

### Array filtering

As said, an array is an object, so it has methods which can take arguments and can return values or change the array in-place.<br/>

`grep`ing some elements from an array:
```ruby
var newArr = arr.grep { _ > 10 };
```

`map`ing an array:
```ruby
var newArr = arr.map {|n| 2*n + n**2};
```

`sort`ing an array:
```ruby
# generic sort
var newArr = arr.sort;

# case insensitive sort
var newArr = arr.sort {|a,b| a.lc <=> b.lc};
```

### Splices

A splice is a sub-array, just like a sub-string is for a string.<br/>

```ruby
var arr = ["foo", "bar", "baz"];
var splice = arr[0,1];

splice[0] = "sidef";
splice[1] = "perl";

say arr.dump;   # prints: ['sidef', 'perl', 'baz'];
```