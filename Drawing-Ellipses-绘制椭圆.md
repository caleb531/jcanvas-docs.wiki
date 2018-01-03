# Ellipses 椭圆
An ellipse in jCanvas is, essentially, an elongated circle. The size of an ellipse is determined by its `width` and `height` properties.  
jCanvas中的椭圆，实质上是一个加长了的圆。椭圆的尺寸取决于它的`width`和`height`属性。  

## Basic Usage 基本用法
You can draw an ellipse using the drawEllipse() method.  
你可以用`drawEllipse()`方法来绘制一个椭圆  

```javascript
$('canvas').drawEllipse({
  fillStyle: '#c33',
  x: 150, y: 100,
  width: 200, height: 100
});
$('canvas').drawEllipse({
  strokeStyle: '#36c',
  strokeWidth: 4,
  x: 150, y: 100,
  width: 200, height: 100
});
```