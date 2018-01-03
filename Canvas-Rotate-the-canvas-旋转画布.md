# Rotate the canvas 旋转画布
## Rotating the canvas context 旋转画布语境
The `rotateCanvas()` method rotates the canvas from the included point.  
`rotateCanvas()`方法将画布从一个（画布）包含的点（绕点）旋转（一定角度）  
The `x` and `y` properties define the center of rotation.  
属性`x`和`y`定义的是旋转的中心。  

```javascript
$('canvas').rotateCanvas({
  rotate: 45,
  x: 100, y: 100
})
.drawRect({
  fillStyle: '#000',
  x: 100, y: 100,
  width: 100, height: 50
})
.restoreCanvas();
```

## Rotating an individual shape 旋转一个独立的图形
Rather than rotating the entire canvas, you can rotate an individual shape using the `rotate` properties.
你可以不用旋转整个画布，而是用`rotate`属性来旋转一个单独的形状。  

```javascript
// Rotate this rectangle by 30 degrees 旋转矩形30度
$('canvas').drawRect({
  fillStyle: '#c33',
  x: 200, y: 100,
  width: 150, height: 80,
  rotate: 30
});
```

Please note that you can offset the center of rotation by specifying the `translateX` and `translateY` properties.  
请注意，你可以通过指定`translateX`及`translateY`属性来偏移旋转中心。    
```javascript
// Rectangle rotates from its center 从中心旋转的矩形 
$('canvas').drawRect({
  fillStyle: '#c33',
  x: 150, y: 100,
  width: 150, height: 80,
  rotate: 30
});
// Rectangle rotates from its top-left corner 从左上角旋转的矩形 
$('canvas').drawRect({
  fillStyle: '#6c3',
  x: 150, y: 100,
  width: 150, height: 80,
  translateX: 75, // width / 2
  translateY: 40, // height / 2
  rotate: 30
});
``` 

## Layers 层
Although it may seem slightly counterintuitive, the `rotateCanvas()` method can actually be drawn as a layer. This allows for applying canvas transformations when drawing layers.   
尽管这似乎有些违反直觉，但`rotateCanvas()`方法实际上可以以一个层的方式被绘制。这个特点允许在绘制层时应用画布转换。   

To do this, set the `layer` property to `true`, just as you would to make any other shape a layer. In addition, just as you can with any other type of layer, you can give this layer a name using the `name` property.  
为了做到这点，要把`layer`属性设置为`true`，就像你把任意其它图形设置为层一样。再有，就像你在其它类型的层上（做的）那样，你可以使用`name`属性给这个层一个名称。  

```javascript
$('canvas').rotateCanvas({
  layer: true,
  name: 'rotate1'
});
```

However, whenever you're done rotating the canvas, you must restore the transformation using the `restoreCanvas()` method.  
但，无论何时你在旋转完画布后，你都必须要使用`restoreCanvas()`方法恢复转换（变形）。  

```javascript
$('canvas').restoreCanvas({
  layer: true
});
```

## Notes 注意
To revert to the canvas's previous state, call the `restoreCanvas()` method. However, you do not need to call this method when rotating an individual shape.   
为了转化至画布之前的状态，我们要调用[`restoreCanvas()`](https://github.com/caleb531/jcanvas-docs/wiki/Canvas-Restore-the-canvas-%E6%81%A2%E5%A4%8D%E7%94%BB%E5%B8%83)方法，但在旋转单独的图形时不需要调用它。  
