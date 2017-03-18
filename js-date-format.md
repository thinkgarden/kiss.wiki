### js 时间格式化

```js
Date.prototype.format = function(fmt){
var o = {
    "M+" : this.getMonth()+1,                 //月份
    "d+" : this.getDate(),                    //日
    "h+" : this.getHours(),                   //小时
    "m+" : this.getMinutes(),                 //分
    "s+" : this.getSeconds(),                 //秒
    "q+" : Math.floor((this.getMonth()+3)/3), //季度
    "S"  : this.getMilliseconds()             //毫秒
};

if(/(y+)/.test(fmt))
    fmt=fmt.replace(RegExp.$1, (this.getFullYear().toString()).substr(4 - RegExp.$1.length));
for(var k in o)
    if(new RegExp("("+ k +")").test(fmt))
        fmt = fmt.replace(RegExp.$1, (RegExp.$1.length==1) ? (o[k]) : (("00"+ o[k]).substr((""+ o[k]).length)));
return fmt;
};
```

### 时间操作

```js
// js获取month月的天数 
var iDays  = new Date(year, month, 0).getDate();
// js 获取month月的第一天是星期几 
var iFirstDay = new Date(year, month - 1, 1).getDay();
```