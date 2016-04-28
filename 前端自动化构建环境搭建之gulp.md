常见构建任务基于gulp

### 模板拼接 
//Foundation panini: A super simple flat file generator for use with Gulp.

### 编译SASS

### 编译检查JS

```
var gulp = require("gulp");
var sourcemaps = require("gulp-sourcemaps");
var babel = require("gulp-babel");
var concat = require("gulp-concat");
var if = require("gulp-if");

gulp.task("default", function () {
  return  gulp.src(PATHS.javascript)
    .pipe(sourcemaps.init())
    .pipe(babel())
    .pipe(concat('app.js'))
    .pipe(if(PRODUCTION, $.uglify()
      .on('error', e => { console.log(e); })
    ))
    .pipe(if(!PRODUCTION, $.sourcemaps.write()))
    .pipe(gulp.dest(PATHS.dist + '/assets/js'));
});
```

 ### 图片合并

 gulp-imagemin

 ### 压缩CSS

 gulp-cssnano

 ### 压缩JS

 ### 版本控制 

 ```
  var rev = require("gulp-rev");
  var revReplace = require("gulp-rev-replace");
  gulp.task("revision", ["dist:css", "dist:js"], function(){
  return gulp.src(["dist/**/*.css", "dist/**/*.js"])
    .pipe(rev())
    .pipe(gulp.dest(opt.distFolder))
    .pipe(rev.manifest())
    .pipe(gulp.dest(opt.distFolder))
  })
 
  gulp.task("revreplace", ["revision"], function(){
    var manifest = gulp.src("./" + opt.distFolder + "/rev-manifest.json");
   
    return gulp.src(opt.srcFolder + "/index.html")
      .pipe(revReplace({manifest: manifest}))
      .pipe(gulp.dest(opt.distFolder));
  });
```
 

