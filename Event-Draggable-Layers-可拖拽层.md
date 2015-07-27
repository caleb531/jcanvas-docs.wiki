# Draggable Layers 可拖拽层
## Basic Usage 基本用法
Layers can be made draggable using the draggable property.  
层可以使用`draggable`属性来使其可被拖拽。  

```javascript
$('canvas')
.drawArc({
  layer: true,
  draggable: true,
  fillStyle: '#36c',
  x: 150, y: 150,
  radius: 50
})
.drawRect({
  layer: true,
  draggable: true,
  fillStyle: '#6c1',
  x: 100, y: 100,
  width: 100, height: 100
});
```

By default, draggable shapes will not move to the front when dragged. To change this behavior, set the bringToFront property to true.  
默认可拖拽形状在被拖拽时不会跑到前边来，要改变这个行为，请设置`bringToFront`属性为`true`。  

```javascript
$('canvas')
.drawArc({
  layer: true,
  draggable: true,
  bringToFront: true,
  fillStyle: '#36c',
  x: 150, y: 150,
  radius: 50
})
.drawRect({
  layer: true,
  draggable: true,
  bringToFront: true,
  fillStyle: '#6c1',
  x: 100, y: 100,
  width: 100, height: 100
});
```

## Drag Events（拖拽）drag事件
You can provide callbacks for when any drag event occurs by defining dragstart, drag, dragstop, and dragcancel callbacks.  
你可以在任意拖拽事件发生时，定义`dragstart`，`drag`，`dragstop`和`dragcancel`回调函数，来提供回调方法。  
dragstart: Triggers when you start dragging a layer  
`dragstart`：当你开始拖拽一个层时触发  
drag: Triggers as you drag a layer  
`drag`：你拖拽层时触发  
dragstop: Triggers when you stop dragging a layer  
`dragstop`：当你停止拖拽层时触发  
dragcancel: Triggers when you drag a layer off the edge of the canvas  
`dragcancel`：当你拖拽层脱离画布边缘时触发  

```javascript
$('canvas')
.drawArc({
  layer: true,
  draggable: true,
  bringToFront: true,
  fillStyle: '#36c',
  x: 150, y: 150,
  radius: 50,
  dragstart: function() {
    // code to run when dragging starts 开始拖拽时运行的代码
  },
  drag: function(layer) {
    // code to run as layer is being dragged 层被拖拽时运行的代码
  },
  dragstop: function(layer) {
   // code to run when dragging stops 停止拖拽时运行的代码
  }
});
```

## The dragging property（拖拽中）dragging属性
At any time, you can determine if a layer is currently being dragged by checking its dragging property. When the layer is being dragged, its value is true. Otherwise, its value is false.  
在任何时候你都可以通过检查层的`dragging`属性来判断层此刻是否被拖拽中。当层被拖拽时，它的值是`true`，否则是`false`。  

## Drag groups 拖拽组
jCanvas allows you to assign a drag group to a layer. This means that when the layer is dragged, all other layers in the same layer group will also be dragged.  
jcanvas允许你给层分配一个拖拽组，这意味着当层被拖拽时，同在一个组中的其它层也会被拖拽。  
This draggable grouping is achieved when you add the dragGroups property to any (typically all) layers in the same layer group.  
这个可拖拽分组效果，在你给同一层组中，任意（通常是所有的）层添加了`dragGroup`属性时，就能达到。  

```javascript
// Both layers will be dragged together 两个层会被一起拖拽
$('canvas')
.drawArc({
  layer: true,
  draggable: true,
  groups: ['shapes'],
  dragGroups: ['shapes'],
  fillStyle: '#36c',
  x: 150, y: 150,
  radius: 50
})
.drawRect({
  layer: true,
  draggable: true,
  groups: ['shapes'],
  dragGroups: ['shapes'],
  fillStyle: '#6c1',
  x: 100, y: 100,
  width: 100, height: 100
});
```

> 我做的实验：示例代码中，稍做修改，会出现下面的情况：  
> 1.当圆跟矩形都满足，groups=A，dragGroups=A时，两图形联动  
> 2.当两图，groups=A，圆dragGroups=A，draggable任意，矩形dragGroups=B，draggable任意或dragGroups不设置，draggable=true时，拖圆联动，拖矩形自己动  
> 3.当两图，groups=A，dragGroup=B（或不同）时，自己可动，不联动  
> 4.基于2，当矩形的draggable=false时，拖圆联动，拖矩形两个都不动  
> 5.只要有dragGroups时就可以动，无论draggable为何值  
