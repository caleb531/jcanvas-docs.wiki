## Clear Canvas 清空画布

This `clearCanvas()` clears all or any part of the canvas. Note that this method *cannot* be used on jCanvas layers.  
这个`clearCanvas()`命令会清除画布上所有或任意部分（的内容）。注意这个方法 *不能* 被使用在jCanvas的层上。  

### Clear Entire Canvas 清除整个画布

If nothing is passed, the entire canvas is cleared.  
如果不传入任何参数，那整个画布就会被清除。  

```javascript
$("canvas").clearCanvas()
```

### Clear a Section 清除一部分

Clearing a section works in the same way as [drawing a rectangle](rectangles.md), with the rectangle being drawn from its center (by default).  
清除一部分的工作方法与[画矩形](rectangle.md文件)一样，使用一个（默认）从其中心开始绘制的矩形（作为参数）。

```javascript
$("canvas")
.drawEllipse({
    fillStyle: "#000",
    x: 200, y: 100,
    width: 200, height: 100,
})
.clearCanvas({
    x: 200, y: 100,
    width: 50,
    height: 50
});
