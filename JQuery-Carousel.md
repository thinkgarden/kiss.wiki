参考[flarum.org](http://flarum.org/)
```
<script>
  $(function() {
    var $carousel = $('.Carousel');
    $carousel.wrapInner($('<div class="CarouselGroup"/>'));
    var $group = $('.CarouselGroup');
    var $group2 = $group.clone().appendTo($carousel);

    var animate = function() {
      $group.css({marginLeft: 0}).animate({marginLeft: -$group.width()}, 70000, 'linear').promise().done(function() {
        animate();
      });
    };

    animate();

    if (window.devicePixelRatio > 1) {
      var $screenshot = $('.Home-screenshot img');

      $screenshot.attr('src', $screenshot.attr('src').replace('.', '_2x.'));
    }
  });
</script>
```