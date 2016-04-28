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
.breadcrumbs
.cart
.heading{ }
.search{ }
.setting
.media{}
.mod{}
.modal{ }
.message{}
.inner { }
.logo
.landing{ }
.talk { }
.widget{ }
.share{}
.social
.form-login{ }
.checkout
.adjust-qty
.result
.main-page
.categories
.tag
.channel
.security
.frequent
.forums
/* Variation of part inside Module */
.talk .inner { }

```

### element

```
title
copy
content
divider
separator
list
item
icon
label
img
taps
menu
submit
login
main
top-part
right_sidebar
control
img
add
remove
price
desc
name
heart
amount
button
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
help
list
```

with state
```
parimary
greeting
save
delete
error
invalid
disable
active
fixed
open
hidden
loading
loaded
dropdown
top
middle
empty
fullpage
```

