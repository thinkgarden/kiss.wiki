#### Remove Gray Highlight When Tapping Links in Mobile
```
* {
  -webkit-touch-callout:none;                /* prevent callout to copy image, etc when tap to hold */
  -webkit-text-size-adjust:none;             /* prevent webkit from resizing text to fit */
  -webkit-tap-highlight-color:rgba(0,0,0,0); /* prevent tap highlight color / shadow */
  -webkit-user-select:none;                  /* prevent copy paste, to allow, change 'none' to 'text' */
}


<meta name="format-detection" content="telephone=no">


-webkit-min-device-pixel-ratio

min--moz-device-pixel-ratio:1.5


@media only screen and (-webkit-min-device-pixel-ratio:1.5), only screen and (min--moz-device-pixel-ratio:1.5), only screen and (min-resolution:240dpi)


html {
    font-family: sans-serif;
    -ms-text-size-adjust: 100%;
    -webkit-text-size-adjust: 100%
}

 -webkit-touch-callout: none;
 -webkit-user-select: none;
 -webkit-overflow-scrolling: touch;
 -webkit-tap-highlight-color: rgba(0, 0, 0, 0);
 -webkit-backface-visibility: hidden;

```