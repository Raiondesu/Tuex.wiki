## A Native JavaScript Concept

As it was said [previously](https://github.com/Raiondesu/Tuex/wiki/Core-Concepts), Tuex relies moslty on native JS concepts, which feel intuitive, if you already know JavaScript, and help to adapt to any desirable internal store architecture.

One of such concepts is called **Value**.

## What is it?

**Value** is, basically, what it sounds like - it's a pure property of an object that isn't a pointer nor a reference (more on those later).
So, simply put, values can only be one of what's called [**primitive types**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Primitive_values).

 For example, if we were to convert a specific object to a Tuex-store:
```js
const obj = {
  // This one is a value
  value: 12,

  // This one is a value
  valueToo: 'foobar',

  // This one is not
  notValue: () => 12
}
```

## Tuex-Enhanced Values

Tuex 