# Create new interpreter instance
```javascript
const newinterpreter = new Interpreterv1()
``` 

# Set variable
```javascript
interpreter.evaluate(interpreter.parse('let x = 5'))
``` 

# Set const
```javascript
interpreter.evaluate(interpreter.parse('const z = true'))
``` 

# Log to the console
```javascript
interpreter.evaluate(interpreter.parse('print 4'))
``` 

# Create function
```javascript
interpreter.evaluate(interpreter.parse('fn add (a, b) { let result = a + b; print result }'))
``` 

# Calling a function
```javascript
interpreter.evaluate(interpreter.parse('call add 3, 4'))
``` 

# Calling javascript
```javascript
interpreter.evaluate(interpreter.parse('call js console.log(\'aa\')'))
``` 

# Closing a process
```javascript
interpreter.evaluate(interpreter.parse('call close 0'))
``` 
