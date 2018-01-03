# Vectors 向量
Besides using the `drawLine()` method for drawing line segments on the canvas, you can also use the `drawVector()` method, which works differently, but produces the same result (contiguous lines).  
除了使用`drawLine()`方法来在画布上画线段之外，你还可以使用`drawVector()`方法，它的运行方式不同，但产生一样的结果（连续的线）。  
Using the `drawVector()` method, each line segment is created from an angle and a length. These segments are defined using `a1`, `l1`, `a2`, `l2`, and so on.  
使用`drawVector()`方法时，每个线段都由一个角度和一个长度来创建。这些线段使用`a1`,`l1`,`a2`,`l2`等等来定义。

```javascript
// Draw a line that is 100px long at 45deg from the north
//画一条线，100像素长，从北方转45度角
$('canvas').drawVector({
  strokeStyle: '#000',
  strokeWidth: 4,
  a1: 135, l1: 100
});
```

## Defining a starting point 定义一个起始点
Additionally, you can specify a starting point for your vector using the `x` and `y` properties.  
再有，你可以给向量指定一个起始点，使用`x` `y`属性。  

```javascript
$('canvas').drawVector({
  strokeStyle: '#000',
  strokeWidth: 4,
  x: 50, y: 50,
  a1: 120, l1: 100
});
```

## Combining vectors 联合向量
Of course, you can create multiple vectors. Keep in mind that no matter where any vector is positioned, its angle is always relative to the north (or 12:00 according to any analog clock).  
当然，你可以创建多重向量，要记住，无论向量定位于何处，它的角度永远都是相对于北方的（或是依照针式钟表的12点方向）  

```javascript
// Draw a bent path 画一个弯曲的路径
$('canvas').drawVector({
  strokeStyle: '#000',
  strokeWidth: 4,
  x: 50, y: 150,
  a1: 45, l1: 100,
  a2: 135, l2: 220
});
```

## Using line properties 使用直线属性
Because the `drawVector()` method creates line segments just like the `drawLine()` method, the `drawVector()` method accepts many of the same properties as `drawLine()`. These properties include (but are not limited to) `closed` and `rounded`.  
因为`drawVector()`方法创建线段，就像`drawLine()`方法一样，所以`drawVector()`方法接受许多与`drawLine()`方法一样的参数。这些属性包括（但不限于）`closed`和`rounded`。  

```javascript
// Draw a closed path (making a triangle) 画一个闭合路径（制造一个三角形）
$('canvas').drawVector({
  strokeStyle: '#000',
  strokeWidth: 4,
  rounded: true,
  closed: true,
  x: 50, y: 150,
  a1: 45, l1: 100,
  a2: 135, l2: 220
});
```

Details on the usage of these properties can be found in the [Lines](https://projects.calebevans.me/jcanvas/docs/lines/) section.  
这些属性的详细的使用方法，可以在“直线”部分找到。  

## Notes 注意
Angles are specified in degrees by default. However, if you wish you specify your angles in radians, set the `inDegrees` property to `false`.  
默认情况下角是以角度值定义的，但如果你想用弧度值指定角的话，把`inDegrees`属性设置成`false`。  
