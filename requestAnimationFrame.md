```js
document.getElementById("scrollButton").onclick = function() {
 var nowScroll = document.body.scrollTop,
  flag = "up";
 var funScroll = function() {
  var top = document.body.scrollTop;
  if (flag == "up") {
   top -= 20;
   if (top <= 0) {
    top = 0;
    flag = "down";
   }
  } else if (flag == "down") {
   top += 20;
   if (top >= nowScroll) {
    top = nowScroll;
    flag = "stop";
   }
  } else {
   return;
  }
  document.body.scrollTop = top;
  requestAnimationFrame(funScroll);
 };
 if (nowScroll) { funScroll() };
};
```