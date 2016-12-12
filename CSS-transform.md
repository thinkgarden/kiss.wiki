
```css
.box1 {
    width:100px;
    height:100px;
    background:red;
    transform:perspective(100px) translate3d(0, 0, 100px);
}
.box2 {
    width:100px;
    height:100px;
    background:blue;
    transform:perspective(100px) translate3d(0, 0, 200px);
}

```

实际效果是，看不到它们，然后我们再设置 perspective 为 201px，这时可以很明显地看到，.box2 占据了整个屏幕，而 .box1 宽高约为 200px，唯有设置 translate3d(0,0,0) 时，宽高才为 100px。

现在可以来理解下 perspective 和 translate3d 的关系，perspective 可以比作镜头和 DOM 的距离，实际上设置多少都没影响，因为它通过跟 z-axis 上的数值比例来影响样式，它更像是一个刻度，而 translate3d 的 z-axis 则表示了 DOM 和屏幕的距离。假定镜头跟屏幕的距离固定了，z-axis 越大，DOM 逐渐远离屏幕，靠近镜头，这时 DOM 看起来也就越大，当 z-axis 大于或等于 perspective 时，DOM元素已经在我们镜头的后面了，所以也就看不到它了。

![index与transform配图说明](http://cdn.w3cplus.com/cdn/farfuture/SFnXhLt61UF7yzw8uYPgniHXHfB0EvRbt9CWnsbz3OU/mtime:1471536004/sites/default/files/blogs/2016/1608/z-index-translatez-4.png)

现在也就好理解为什么 perspective 和 translate3d 能够影响 DOM 的层级了，它们在屏幕和镜头之间的距离不同，所以就有了层次，移动端设备很好地表现了这个结论，但在 PC 的 Chrome 上测试则不然，我们仍需要 z-index 才会表现出我们需要的 层次关系。


# Matrix

`matrix(a, b, c, d, e, f)` does everything that the previously listed transformation do.

The two arguments, `a` and `d` are for scaling the element in the X-direction and the Y-direction, respectively. Identically to that of the `scale(a, d)` method.

The second and third arguments `b` and `c` are for skewing the element. The two values work identically to that of the `skew(b, c)` method.

Finally, the last two arguments `e` and `f` are for translating the element in the X-direction and the Y-direction, respectively. Identically to that of the `translate(e, f)` method.