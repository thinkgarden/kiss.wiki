### 属性简写

#### background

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


### common concept

The gradients "axis" can go from left-to-right, top-to-bottom, or at any angle you chose.

Not declaring an angle will assume top-to-bottom:


### Question
How to calculate the reg?

```
background-image: linear-gradient(45deg,#e7e879,#50b584);
```
What's the mean of percentage?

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