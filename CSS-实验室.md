### css filter
```css
.grayscale {
    -webkit-filter: grayscale(1);
    filter: grayscale(1);
}
.sepia {
    -webkit-filter: sepia(1);
    filter: sepia(1);
}
.saturate {
    -webkit-filter: saturate(4);
    filter: saturate(4);
}
.hue-rotate {
    -webkit-filter: hue-rotate(90deg);
    filter: hue-rotate(90deg);
}
.invert {
    -webkit-filter: invert(.8);
    filter: invert(.8);
}
.opacity {
    -webkit-filter: opacity(.5);
    filter: opacity(.5);
}
.brightness {
    -webkit-filter: brightness(.5);
    filter: brightness(.5);
}
.contrast {
    -webkit-filter: contrast(3);
    filter: contrast(3);
}
.blur {
    -webkit-filter: blur(5px);
    filter: blur(5px);
}
.tint {
    -webkit-filter: sepia(1) hue-rotate(200deg);
    filter: sepia(1) hue-rotate(200deg);
}
.multiple-filters {
    -webkit-filter: contrast(1.4) saturate(1.8) sepia(.6);
    filter: contrast(1.4) saturate(1.8) sepia(.6);
}
.inkwell {
    -webkit-filter: grayscale(1) brightness(0.45) contrast(1.05);
    filter: grayscale(1) brightness(0.45) contrast(1.05);
}
```

![img](http://bennettfeely.com/filters/resources/spongebob.jpg)


### Responsive Image
`srcset` and `sizes` attribute for <img> and the <picture> element. 

```css
<img srcset="examples/images/image.jpg 1x,
  examples/images/image@2x.jpg 2x" alt="…">
```

One image for 1x displays, a larger image for 2x displays. If we wanted to do that same thing, only as a `background-image` in CSS, we could do:

```css
.img {
  background-image: url(examples/images/image.jpg); 
}
@media 
  (-webkit-min-device-pixel-ratio: 2), 
  (min-resolution: 192dpi) { 
  .img {
    background-image: url(examples/images/image@2x.jpg);
  }
}
```

There is another way as well, that is actually closer to how `srcset` works, and that's using the `image-set()` function in CSS:
```css
.img {
  background-image: url(examples/images/image-384.jpg);
  background-image: 
    -webkit-image-set(
      "examples/images/image-384.jpg" 1x,
      "examples/images/image-768.jpg" 2x,
    );
  background-image: 
    image-set(
      "examples/images/image-384.jpg" 1x,
      "examples/images/image-768.jpg" 2x,
    );
}
```

### sizes in CSS 

The `sizes` attribute in HTML is very directly related to CSS.In fact, it basically says: "This is how I intend to size this image in CSS, I'm just letting you know right now because you might need this information right this second and cannot wait for CSS to download first."

```css
<img
  sizes="(min-width: 400px) 80vw, 100vw"
  srcset="examples/images/small.jpg 375w,
          examples/images/big.jpg 1500w"
  alt="…">
```

Which assumes something like this in the CSS:

```css
img {
  width: 100%;
}
@media (min-width: 40em) {
  /* Probably some parent element that limits the img width */
  main {
    width: 80%;
  }
}
```

`sizes` alone doesn't work,it must be combine with `srcset` attribute.

### picture in CSS

```css
<picture>
  <source srcset="extralarge.jpg" media="(min-width: 1000px)">
  <source srcset="large.jpg" media="(min-width: 800px)">
  <img srcset="medium.jpg" alt="…">
</picture>
```
This kind of thing is a fairly straight-forward conversion to media queries. The exact media queries are right there to copy:

```css
.img {
  background-image: url(medium.jpg);
}
@media (min-width: 800px) {
  .img {
    background-image: url(large.jpg);
  }
}
@media (min-width: 1000px) {
  .img {
    background-image: url(extralarge.jpg);
  }
}
```
- [Reference](https://css-tricks.com/responsive-images-css/)


### CSS Blend

- `background-blend-mode` property [reference](http://daveshea.com/2016/10/24/photo-toning.html)

```css
.image {
  /* setup properties omitted */
  background-image: 
    linear-gradient(
      to bottom,
      rgba(#33767e, 0.9) 0%,
      rgba(#33767e, 0.9) 100%
    ),
    url(beer.jpg);

  background-blend-mode: color,normal; 
}
```