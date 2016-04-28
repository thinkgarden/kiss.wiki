### What is BEM

The Block, Element, Modifier methodology (commonly referred to as BEM) that helps you to achieve reusable components and code sharing  is a popular naming convention for classes in HTML and CSS. `block__element--modifier`

css code

```
/* Block component */
.btn {}

/* Element that depends upon the block */ 
.btn__price {}

/* Modifier that changes the style of the block */
.btn--orange {} 
.btn--big {}
```

html code

```
<a class="btn btn--big btn--orange" href="http://css-tricks.com">
  <span class="btn__price">$9.99</span>
  <span class="btn__text">Subscribe</span>
</a>
```

### common block name
```
.heading{ }

.search{ }

.mod { }

.inner { }

.landing{ }

.talk { }

/* Variation of part inside Module */
.talk .inner { }

```

### block modifier
use shape

```
small
large
rounded
```

color

```
green

blue
```

type
```
input
```

function
```
greeting
save
delete
disable
```


