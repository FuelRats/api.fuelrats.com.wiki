This is xlexious' crash course to JavaScript decorators.
Decorator's are just a fancy way to wrap functions in another function. Let's take a look at an example.

Here we have a function that outputs "Snickers" to console.
```javascript
function snickers () {
  console.log('Snickers')
}

snickers()
```

But what if we are an equal opportunist chocolate fan and want to output "Mars bars" as well?

We can wrap it in another function.

```javascript
function allTheChocolates (func) {
  console.log('Mars bars')
  return func.apply(this)
}

function snickers () {
  console.log('Snickers')
}

allTheChocolates(snickers)
```

But all this code around it sucks, let's write a decorator instead.

```javascript
function allTheChocolates (target) {
  console.log('Mars bars')
  target.apply(this)
}

@allTheChocolates
function snickers () {
  console.log('Snickers')
}

snickers()
```


These examples are functionally equivalent, but decorators makes things much easier since we don't need to remember the wrapper function, all instances of snickers are automatically wrapped in our decorator. And also it just looks nicer.

Our decorator can take arguments by returning a function.

```javascript
function chocolates (target) {
  return function (...chocolates) {
    chocolates.forEach(console.log)
  }
}

@chocolates('Mars bars', 'Milky way')
function snickers () {
  console.log('Snickers')
}
```

If you allow arguments by returning a function you must always invoke the decorator with (). Just putting `@chocolates` will not work.

**BUT!**
Decorators are even more powerful, because they give us some reflection objects to play with.

A decorator is passed 3 arguments.  
* target: The function you are wrapping. 
* name: The name of the function you are wrapping. 
* descriptor: A [property descriptor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty). 

There is no magic going on here. In a regular wrapping function you could have gotten the same using `Object.getOwnPropertyDescriptors` but decorator's just makes it super convenient. Let's try to use it in an example.

Let's say we are a heretic who hates snickers and don't want it to output at all. We will redirect the function entirely to just say "Mars bars" instead.

```javascript
function chocolateHeresy(target, name, descriptor) {
  descriptor.value = function () {
    console.log('Mars bars')
  }
}

@chocolateHeresy
function snickers () {
  console.log('Snickers')
}
```

Now the actual snickers() function will never be called at all, because we overrode the property descriptor. Again, there is no magic here. we could have done the same in a wrapper function using getOwnPropertyDescriptors, decorators just makes it super convenient.

Let's show a real world example to see the cool things you can do with decorators.
This @IPAuthenticated decorator from the Fuel Rats API will only let the function be called if the connection's IP is in a designated whitelist.
```javascript
/**
 * ESNext Decorator for requiring IP address authentication on an endpoint
 */
export function IPAuthenticated (target, name, descriptor) {
  const endpoint = descriptor.value

  descriptor.value = function (...args) {
    const [ctx] = args
    if (config.whitelist.includes(ctx.inet)) {
      return endpoint.apply(this, args)
    } else {
      throw new UnauthorizedAPIError({})
    }
  }
}
```
