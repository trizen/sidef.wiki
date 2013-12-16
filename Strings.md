```ruby
"I am a string"
```

A string is a group of characters which exists in the same object.<br/>

```ruby
var newStr = ("a" + "b");
say newStr;  # prints: "ab"
```

A Sidef-string have many methods which will really help working with strings in a new exciting way.<br/>

Most used methods are:
```ruby
.uc                     # uppercase the string
.lc                     # opposite of 'uc'
.wordcase               # capitalize each word
.beginsWith('str')      # true if string begins with 'str'
.endsWith('str')        # true if string ends with 'str'
.length                 # returns the number of characters
.div(N)                 # divide the string in N chunks
.split(N)               # split the string by N characters
.split('str')           # split the string by 'str'
.split(/regex/)         # split the string by a regular expression
.contains('str')        # returns true if string contains 'str'
.matches(/regex/)       # returns true if string matches the regexp
.each{|c| ...}          # iterate over string characters
.sub(/regex/, 'str')    # regexp substitution (returns a new string)
.gsub(/regex/, 'str')   # global regexp substitution (returns a new string)
```

For more methods, see: [String.pod](https://github.com/ioanaf/sidef/blob/master/lib/Sidef/Types/String/String.pod)