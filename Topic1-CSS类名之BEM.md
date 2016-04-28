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
.article
.bg
.cart
.heading{ }
.search{ }
.media{}
.mod{}
.modal{ }
.message{}
.inner { }
.landing{ }
.talk { }
.widget{ }
.share{}
.form-login{ }
.checkout
.adjust-qty
/* Variation of part inside Module */
.talk .inner { }

```

### element

```
title
copy
content
divider
item
icon
label
img
submit
login
main
top-part
right_sidebar
control
img-wrapper
add
price
desc
name
heart
amount 
```

### modifier
with shape

```
small
large
rounded
```

with color

```
green
blue
gray
```

with type
```
mobile
spacer
trash
```

with state
```
parimay
greeting
save
delete
error
disable
invalid
fixed
open
dropdown
loading
top
middle
```


