### 属性简写

### background

background 它包含以下属性：

`background-color:color||#hex||RGB(%||0-255)||RGBa;`

`background-image:url();`

`background-repeat:repeat||repeat-x||repeat-y||no-repeat;`

`background-position:X Y|| (top||bottom||center) (left||right||center);`

`background-attachment:scroll||fixed;`

background的简写可以大大的提高css的效率

```css
background:#fff url(img.png) no-repeat 0 0;  
```
background的简写也有些默认值：
`background:transparent none repeat scroll top left ;` 
background属性的值不会继承，你可以只声明其中的一个，其它的值会被应用默认的。


#### font 
font包含以下属性：

`font-style:normal||italic||oblique;`

`font-variant:normal||small-caps;`

`font-weight:normal||bold||bolder|| ||lighter|| (100-900);`

`font-size: (number+unit) || (xx-small-xx-large);`

`line-height:normal|| (number+unit);`

`font-family:name,"more names";`

font的各个属性也都有默认值，记住这些默认值相对来说比较重要：

```css
font-style: normal;  
font-variant:normal;  
font-weight: normal;  
font-size: inherit;  
line-height: normal;  
font-family:inherit;  
```
事实上，font的简写是这些简写中最需要小心的一个，稍有疏忽就会造成一些意想不到的后果，所以，很多人并不赞成使用font缩写。

![font property 简写](http://img.imooc.com/5594a63c0001fcc005000360.jpg)


### 元素隐藏
```css
{ display: none; /* 不占据空间，无法点击 */ }
{ visibility: hidden; /* 占据空间，无法点击 */ }
{ position: absolute; clip:rect(1px 1px 1px 1px); /* 不占据空间，无法点击 */ }
{ position: absolute; top: -999em; /* 不占据空间，无法点击 */ }
{ position: relative; top: -999em; /* 占据空间，无法点击 */ }
{ position: absolute; visibility: hidden; /* 不占据空间，无法点击 */ }
{ height: 0; overflow: hidden; /* 不占据空间，无法点击 */ }
{ opacity: 0; filter:Alpha(opacity=0); /* 占据空间，可以点击 */ }
{ position: absolute; opacity: 0; filter:Alpha(opacity=0); /* 不占据空间，可以点击 */ }
```
### 关于隐藏元素display:none与visibility:hidden的区别?
目前，我所知道的不同有三点（欢迎补充）：
- 空间占据
- 回流与渲染
- 株连性
display:none,会使子孙元素全部消失。
visibility:hidden则具有人道主义关怀，虽然不得已搞死子孙，但是子孙可以通过一定手段避免（伪株连性），而且死后全尸，墓地俱全（占据空间），国内民众比较淡然（无渲染与回流）。

### height:0和overflow:hidden的组合
height:0和overflow:hidden组合隐藏“失效”的条件如下：祖先元素没有position:relative/absolute/fixed声明，同时内部子元素应用了position:absolute/fixed声明。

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

http://bennettfeely.com/filters/resources/spongebob.jpg
