# Event Hooks 事件钩子
Event hooks are, essentially, event callbacks that apply to all jCanvas layers. They do not override any existing event callbacks, but rather, complement them.  
事件钩子实质上就是事件的回调，它应用于所有的jCanvas层。它不重载已有的任何事件回调，但是会完善它们。  

## Canvas Event Hooks 画布事件钩子
jCanvas supports a type of event hook called a canvas event hook. Canvas event hooks apply only to layers on the selected canvases.  
jCanvas支持一种叫作画布事件钩子的事件钩子。画布事件钩子只应用在已选画布的层上。  
To define an event hook, call the `setEventHooks()` method with the event hooks you would like to set. If you wish to remove an existing event hook, simply set its value to null.  
要定义事件钩子，需要调用`setEventHooks()`方法，并附以你想要设置的事件钩子。如果你想删除一个已存在的事件钩子，简单地把它的值设置成`null`就行。  

```javascript
$('canvas').setEventHooks({
  add: function() {
    // code to run whenever a layer is added 当层被添加时要运行的代码
  }
});
```

Similarly, to retrieve the object containing all event hooks for a canvas, use the `getEventHooks()` method.  
相似地，要访问包含所有画布事件钩子的对象的话，要使用`getEventHooks()`方法。  

`$('canvas').getEventHooks();`

## Global Event Hooks 全局事件钩子
jCanvas supports another type of event hook called a global event hook. Global event hooks apply to all layers on all canvases, and do not override canvas event hooks.
jCanvas支持另外一种叫作全局事件钩子的事件钩子。全局事件钩子应用于所有画布的所有层上，且也不会重载画布事件钩子。

```javascript
$.jCanvas.eventHooks.add = function() {
    // code to run when any layer on any canvas is added 当有层加到画布上时运行
};
```

## Event Bubbling 事件冒泡
With the addition of event hooks, all jCanvas events bubble up, meaning for any jCanvas event that is triggered:  
事件钩子的附加内容，所有的jCanvas事件都冒泡，意思是对于触发的任意jCanvas事件（都适用，也就是都是冒泡的）。  
1.The layer event callback runs first (if it exists)  
层事件回调最先运行（如果存在的话）  
2.The canvas event hook runs second (if it exists)  
画布事件钩子第二运行（如果存在的话）  
3.The global event hook runs last (if it exists)  
全局事件钩子最后运行（如果存在的话）  

## Notes 注意
Event hooks can also be leveraged by jCanvas plugin developers to give their plugins tighter integration with jCanvas   
事件钩子也可以被jCanvas插件开发者改变，来把它们的插件与jCanvas高度整合。   
