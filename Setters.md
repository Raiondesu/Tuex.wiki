In a traditional Flux architecure, store values (i.e. "state") can be changed only through so called mutations.

Tuex has a simpler alternative to it: setters.

## A Native JavaScript Concept

As the most of Tuex's concepts, [setters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/set) are already a part of a modern JavaScript.

```js
const obj = {
  firstname: 'John',
  lastname: 'Smith',

  set FullName(value) {
    const name = value.split(' ');
    this.firstname = name[0];
    this.lastname = name[1];
    console.log(this.firstname);
    console.log(this.lastname);
  }
}

obj.FullName = 'Evan You';
// => 'Evan'
// => 'You'
```

## Tuex-Enhanced Setters

As it was with [getters](https://github.com/Raiondesu/Tuex/wiki/Getters) and [values](https://github.com/Raiondesu/Tuex/wiki/Values), setters in Tuex are plain JS setters, that can reference their context as `this`.

Similar to getters, Tuex tracks everything that is done inside of the setter:

```js
const tuex = new Tuex.Store({
  num: 0,
  set Num(value) {
    this.num = value;
  }
});

tuex.store.Num = 10;
```

In this example Tuex knows that the setter `Num` was called with the argument `10` and that it has assigned `10` to `num`.

## Why plain JS setters?
I hear you say.

Well, most Flux implementations (including Vuex) use **functions** to call "mutation handlers" (which are also **functions**).
The thing with these handlers is that they MUST be synchronous in order to keep the whole store predictable (which is the very reason the Flux pattern exists).

And this is the problem for a JS-programmer. This is the pitfall of any JS Flux implementation, because functions in JS, even though synchronous by default, tend to become asynchronous very easily. And it's the final developer's pain to know how to prevent this from happening. This is also the very reason Tuex exists.

Tuex uses setters in a much more predictable fashion, as it is much harder for the setters' code to run asynchronously, so the developer would never even think about that problem anymore.

> In the future versions it's planned that Tuex will synchronize the setters' code, so this will be even less of a problem.

## Property-Merging And Pseudo-Values

In plain JavaScript a getter and a setter that have the same name are combined into a pseudo-property: an object's field that behaves like a normal property, but functions differently under the hood:


```js
const obj = {
  firstname: 'John',
  lastname: 'Smith',

  set FullName(value) {
    const name = value.split(' ');
    this.firstname = name[0];
    this.lastname = name[1];
  }
  get FullName() {
    return this.firstname + ' ' + this.lastname;
  }
}

console.log(obj.FullName);
// => John Smith

obj.FullName = 'Evan You';
// => firstname: 'Evan'
// => lastname: 'You'
```

The same is true for Tuex - a pair of a **getter** and a **setter **with the same name behaves like a **value**