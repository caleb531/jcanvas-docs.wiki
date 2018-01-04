# Patterns 样式
The `createPattern()` method returns a canvas pattern object, which can be used as a fill or stroke style for any drawing.  
`createPattern()`方法返回一个画布样式对象，它可以用作任意绘图的填充或描边样式。  

```javascript
function draw(patt) {
  $('canvas').drawEllipse({
    fillStyle: patt,
    x: 160, y: 100,
    width: 250, height: 100
  });
}

var patt = $('canvas').createPattern({
  source: 'images/water.jpg',
  repeat: 'repeat',
  // Draw ellipse when pattern loads 当样式调用完成后绘制椭圆
  load: draw
});
```

## Referencing an Image Element 引用一个图像元素
You can also use an image DOM element as the value for the source property.  
你也可以使用一个图像的DOM元素作为`source`属性的值。  

```javascript
function draw(patt) {
  $('canvas').drawEllipse({
    fillStyle: patt,
    x: 200, y: 100,
    width: 250, height: 100
  });
}

var patt = $('canvas').createPattern({
  source: $('#water')[0],
  repeat: 'repeat',
  // Draw ellipse when pattern loads 当样式调用后绘制椭圆
  load: draw
});
```

## Creating a pattern using a function 使用函数来创建样式
As of version 5.3, anything that can be drawn on the canvas can also be used as a pattern.  
在版本5.3中，任何画在画布上的东西都可以用作样式。  
To do so, use a function as the value of the `source` property. In your function, you may draw using jCanvas methods, or utilize the given canvas context. Also ensure you give the pattern a `width` and a `height`.  
为了达到这点，要使用一个函数作为`source`属性的值。在你的函数中，你可以使用`jCanvas`方法或使用给定的画布语境画图，你同时要保证给定了样式的`width`和`height`属性。  
Finally, if you would rather use a existing canvas element, feel free to do so using the source property.  
最后，如果你想要使用一个已有的画布元素，可以使用`source`属性来随意达到这种效果。  

```javascript
// Create pattern 创建样式
var patt = $('canvas').createPattern({
  // Define width/height of pattern (before repeating) 定义样式宽高（在重复之前）
  width: 40, height: 40,
  source: function(context) {
    // Draw rectangle (which will repeat) 画矩形（会重复绘制）
    $(this).drawRect({
      fillStyle: '#bcdeb2',
      strokeStyle: '#009c56',
      strokeWidth: 1,
      x: 0, y: 0,
      width: 40, height: 40,
      fromCenter: false,
      cornerRadius: 6
    });
  }
});

// Draw ellipse with pattern as fill style 画一个使用样式作为填充样式的椭圆
$('canvas').drawEllipse({
  fillStyle: patt,
  strokeStyle: '#009c56',
  x: 200, y: 100,
  width: 300, height: 100
});
```

## Notes 注意
By default, the pattern repeats on both the X- and Y-axis  
默认情况下，样式在`X`轴和`Y`轴上都重复。  
