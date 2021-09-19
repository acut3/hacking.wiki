# Alternative ways of doing similar things

Assuming `this` is either `window` (client-side) or `global` (server-side).

```js
eval(x)
Function(x)()
```

```js
Function

Object.constructor

// Using <any function>.constructor
(function(){}).constructor
(()=>{}).constructor
atob.constructor
[].at.constructor

// Using 'Function' as a string, which can be encoded/constructed to bypass filters
this['Function']
Object.getOwnPropertyDescriptor(this, 'Function').value
Reflect.getOwnPropertyDescriptor(this, 'Function').value
```