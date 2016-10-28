### Responsive image
- `srcset` and `sizes` attribute for <img> and the <picture> element. 

```css
<img srcset="examples/images/image.jpg 1x, 
  examples/images/image@2x.jpg 2x" alt="…">
```

One image for 1x displays, a larger image for 2x displays. If we wanted to do that same thing, only as a background-image in CSS, we could do:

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