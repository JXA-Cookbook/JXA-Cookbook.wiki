From my experimentation, it turned out that JXA supports __some__ ES6 features!


Spread operator
------

Allows you to explode array into arguments:

```javascript
var array = [1, 2, 3]
f(...array)
```

```javascript
var a = [1, 2, 3, 4]
var b = [5, 6, 7, 8]
var concated = [...a, ...b]

concated
#    => [1, 2, 3, 4, 5, 6, 7, 8]
```

But you cannot do it the other way around, sadly.


Array and Object Destructuring
------------------------------

```javascript
var a = 1
var b = 2

[a, b] = [b, a]
#    => [2, 1]

a
#    => 2
b
#    => 1
```

```javascript
var object = { cat: 1, dog: 2 }
var { cat, dog } = object

cat
#    => 1
dog
#    => 2
```

String Interpolation
--------------------

You can use ES6 string templates in JXA.

```javascript
var name = "Brandon"
console.log(`Hi, ${name}!`)
#    =>  Hi, Brandon!
```