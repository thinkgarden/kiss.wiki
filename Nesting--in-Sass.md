### Un-nesting with &

The un-nesting example is perhaps the most confusing way to nest CSS.

```
.child {
  .parent & { }
}
```

### BEM nesting with &

Nesting for BEM—or any other flavor CSS architecture—is helpful at first, but comes as a cost.

```
.block {
  &__element { }
  &--modifier { }
}
```

While you’re saving a few bytes in your source file by not writing .block each time, you lose out on the ability search for your classes. When you’re debugging something with a browser’s Inspector, you only see the final, compiled class. So, when you need to search your code base for .block__element, you won’t find it. That’s easy enough to get around, but that’s unnecessary cognitive overhead.

Instead, keep it simple and just write it all out:

.block__element { }
.block--modifier { }
Easy to read, easy to search, and with no sacrifice to your compiled CSS.

### Nesting pseudo-classes with &

Nesting with pseudo-classes feels like the only practical way to nest your CSS.

```
.btn {
  &:hover,
  &:focus { }

  &:active { }
}
```

What makes it different from the previous example is that this is all one element and class, just with different states. It’s not multiple half-classes that do different things. That means searching your codebase for it is super easy and more intuitive—just find .btn.

Moreover, and perhaps more helpful, is this makes your code more mixin- and extend-friendly (though the true merits of the latter are up for debate).