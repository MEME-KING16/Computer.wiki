# Create new interpreter instance
```javascript
console.log('')
``` 
`const newinterpreter = new Interpreterv1()`

# Set variable
`interpreter.evaluate(interpreter.parse('let x = 5'))`

# Set const
`interpreter.evaluate(interpreter.parse('const z = true'))`

# Log to the console
`interpreter.evaluate(interpreter.parse('print 4'))`

# Create function
`interpreter.evaluate(interpreter.parse('fn add (a, b) { let result = a + b; print result }'))`

# Calling a function
`interpreter.evaluate(interpreter.parse('call add 3, 4'))`

# Calling javascript
`interpreter.evaluate(interpreter.parse('call js console.log(\'aa\')'))`

# Closing a process
`interpreter.evaluate(interpreter.parse('call close 0'))`