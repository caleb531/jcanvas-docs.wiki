# Clear Canvas 清空画布
## Basic Usage 基本用途
This clearCanvas() clears all or any part of the canvas.
clearCanvas方法清除画布上所有的，或任意部分（的内容）。

## Clear Entire Canvas 清空整个画布 
If nothing is passed, the entire canvas is cleared.  
如果不传入任何参数，则整个画布会被清除。  

`$('canvas').clearCanvas();`  

## Clear a Section 清空一个区域
Clearing a section works in the same way as drawing a rectangle, with the rectangle being drawn from its center (by default).  
清空一个区域，运行方法与画矩形一样，（默认）从矩形中心开始画一个矩形。  

```javascript
$('canvas')
.drawEllipse({
  fillStyle: '#000',
  x: 200, y: 100,
  width: 200, height: 100,
})
.clearCanvas({
  x: 200, y: 100,
  width: 50,
  height: 50
});
```