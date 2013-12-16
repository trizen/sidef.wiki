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
.toUpperCase            # uppercase the string
.toLowerCase            # lowercase the string
.wordcase               # capitalize each word
.capitalize             # capitalize the string
.reverse                # reverse the string
.trim()                 # removes leading and trailing whitespace

.length                 # string size, in characters
.isEmpty                # true if string has 0 length

.div(N)                 # divide the string in N chunks
.split(N)               # split the string by N characters
.split('str')           # split the string by 'str'
.split(/regex/)         # split the string by a regular expression
.each{|c| ...}          # iterate over string characters

.charAt(3)              # returns the character at the specified index
.substring(beg, len)    # returns a sub-string from position beg
.beginsWith('str')      # true if string begins with 'str'
.endsWith('str')        # true if string ends with 'str'
.contains('str')        # returns true if string contains 'str'
.matches(/regex/)       # returns true if string matches the regexp

.sub(/regex/, 'str')    # regexp substitution (returns a new string)
.gsub(/regex/, 'str')   # global regexp substitution (returns a new string)
```

For more methods, see: [String.pod](https://github.com/ioanaf/sidef/blob/master/lib/Sidef/Types/String/String.pod)