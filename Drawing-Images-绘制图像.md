# Images 图像

```javascript
$('canvas').drawImage({
  source: 'images/fish.jpg',
  x: 150, y: 150
});
```

## Custom width/height 自定义宽高

```javascript
$('canvas').drawImage({
  source: 'images/fish.jpg',
  x: 50, y: 50,
  width: 80,
  height: 100,
  fromCenter: false
});
```

If you want to maintain proportions of an image, use the scale property (the scale is a multiple, with 1 as the baseline).  
如果你想保持图像的比例，就要使用`scale`属性（`scale`是个倍数，1是基本量）  

```javascript
$('canvas').drawImage({
  source: 'images/fish.jpg',
  x: 150, y: 150,
  scale: 0.5
});
```

## Using an image element 使用image元素
You can also use an image DOM element as the value for the source property.  
你也可以使用一个图像的DOM元素作为`source`属性的值。  

```javascript
$('canvas').drawImage({
  source: $('#fish')[0],
  x: 50, y: 50,
  width: 100,
  fromCenter: false
});
```

## The load event（调用完成）load事件
In jCanvas, images are drawn asynchronously because they must load before they can be drawn. In some cases, this isn't an issue because the image loads fast enough, however this isn't always the case.  
在jCanvas中，图像的绘制是异步的，因为在绘制之前，它们必须调用。在某些情况中，这不是个问题，因为图像的调用足够快，但并非总是如此。  
To address this, jCanvas allows you to run a callback function once the image has loaded, using the load event.  
为了解决这个问题，jCanvas允许你使用`load`事件来在图像调用之后运行一次回调函数。  

```javascript
// Function for drawing an arc用来画圆弧的函数
function arc() {
  $('canvas').drawArc({
    strokeStyle: '#6f9',
    strokeWidth: 4,
    x: 155, y: 155,
    radius: 40
  });
}

// Run the arc() function after the image has loaded 在图像调用完后运行arc函数
$('canvas').drawImage({
  source: 'images/ladybug.jpg',
  x: 150, y: 150,
  load: arc
});
```

Note that the load event fires when the image is initially drawn, but also when it is redrawn. Therefore, dragging the image (for example) will cause the load event to fire continuously (as you are dragging).  
注意，这个`load`事件是在图像初始化绘制完成之后才触发的，但重绘时也会触发。因此，拖拽图像（例如）会引发`load`事件的连续性触发（在你拖拽的时候）。  

## Cropping 修剪
Including the sx, sy, sWidth, or sHeight properties allows you to choose which section of the image to crop.  
包含了`sx`，`sy`，`sWidth`或`sHeight`属性，可以让你选择修剪图像的哪个区域。  

sWidth: Defines the width of the crop region  
`sWidth`：定义了修剪区的宽  
sHeight: Defines the height of the crop region  
`sHeight`：定义了修剪区的高  
sx: Defines the x-position of the crop region  
`sx`：定义了修剪区的x位置  
sy: Defines the y-position of the crop region  
`sy`：定义了修剪区的y位置  

```javascript
$('canvas').drawImage({
  source: 'images/ladybug.jpg',
  x: 150, y: 150,
  sWidth: 50,
  sHeight: 50,
  sx: 116, sy: 75
});
```

By default, the sx and sy properties defines the center of the crop region (for consistency). To change this, set the cropFromCenter property to false.  
默认`sx`和`sy`属性定义的是修剪区的中心（为了保持一致）。要改变这个特点的话，就要把`cropFromCenter`属性设置为`false`。

```javascript
$('canvas').drawImage({
  source: 'images/fish.jpg',
  x: 150, y: 150,
  sWidth: 100,
  sHeight: 50,
  sx: 100, sy: 70,
  cropFromCenter: false
});
```

Now, the sx and sy properties define the top-left corner of the crop region, as you might expect.  
现在，`sx`和`sy`属性定义的就是修剪区的左上角，就如同你期望的那样。  

## Images and Layers 图像与层
```html  
<!--本段已删除
Beginning with version 13.04.05, image layers will always load completely before successive layers are drawn.  
从13.04.05版本开始，在绘制连续的层之前，图像层会完全调用。  
-->
```
Beginning with version 13.04.05, image layers will always load completely before successive layers are drawn, as long as you use `addLayer()` in conjunction with `drawLayers()`:   
从13.04.15版本开始，图像层恒在成功绘制层之前被完全调用，只要你使用了`addLayer()`紧连一个`drawLayers()`方法的话：   

```javascript
$('canvas').addLayer({
  type: 'image',
  source: 'images/big-fish.jpg',
  x: 150, y: 150,
  width: 200, height: 125
})
.addLayer({
  type: 'arc',
  fillStyle: '#69f',
  strokeStyle: '#000',
  strokeWidth: 2,
  x: 250, y: 100,
  radius: 50
})
// Redraw layers to ensure correct ordering 重绘层，以保证正确的顺序
.drawLayers();
```

## Notes 注意
Internet Explorer 9 has a bug which prevents images from drawing on the canvas if they have not loaded. To fix this, use an existing <img>DOM element as the value for the source property.  
IE9有个bug，如果图像没调用完成的话，会阻止图像绘制在画布上。为了修正这项，请使用一个已经存在的img的DOM元素作为`source`属性的值。  
