# Javascript

## Initialize

```javascript
var io = require('exampleurl.com'); // io will be used to access the socket
```

## Sending information

```javascript
data = "could be json or just example string"
io.emit('shortcode', data); // replace shortcode with the required shortcode
```

## Receiving information

```javascript
io.on('shortcode', function(inputdata){
console.log(inputdata);
}
);

// shortcode is the shortcode that activates the function
// inputdata could be a json or whatever. You can pass the data to an external function if needed
```

Shortcodes can be accessed [here](./Website-Server-Communication)


---

You can access all of the documentation for socket.io [here](https://socket.io/docs/).
