In a traditional Flux architecure, store values (i.e. "state") can be changed only through so called mutations.

Tuex has a simpler alternative to it: setters.

## A Native JavaScript Concept

As the most of Tuex's concepts, [setters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/set) are already a part of a modern JavaScript.

```js
const obj = {
  foo: 'bar',

  set Foo(value) {
    console.log(this.foo);
    this.foo = value;
    console.log(this.foo);
  }
}

obj.Foo = 'foo';
// => 'bar'
// => 'foo'
```

## Tuex-Enhanced Setters

As it was with [getters](https://github.com/Raiondesu/Tuex/wiki/Getters) and [values](https://github.com/Raiondesu/Tuex/wiki/Setters), setters in Tuex are plain JS setters, that can reference their context as `this`.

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

Tuex uses setters in a much more predictable fashion, as it MAKES the setters' code to run synchronously, so the developer would never even think about that problem anymore.

## Flux-Compatible

Setters in Tuex are Flux-compatible - there's still a commit function on a generated store object, in case you prefer such an approach:

```js
const tuex = new Tuex.Store({
  num: 0,
  set Num(value) {
    this.num = value;
  }
});

// Both Vuex's commit overloads are supported
tuex.commit('Num', 10);

tuex.commit({
  type: 'Num',
  payload: 10
});
```

This is especially useful when going full-Flux with [strict](https://github.com/Raiondesu/Tuex/wiki/Strict-Mode) mode.