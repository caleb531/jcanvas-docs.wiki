# Methods 方法
This is a reference of every jCanvas method, for quick access.    
以下是每个jCanvas方法的的参考   
> If there's no RETURNS information, it'll return jQuery object of the Canvas  
> 如果没写返回值的，就是返回jQuery对象  

addLayer(properties) 添加层  

addLayerToGroup(layerId, groupName) 将层添加到组  

animateLayer() 层动画  
    animateLayer( layerId, properties [, duration ] [, easing ] [, callback ] )  
    animateLayer( layerId, properties, options )  

animateLayerGroup() 层组动画  
    animateLayerGroup( groupId, properties [, duration ] [, easing ] [, callback ] )  
    animateLayerGroup( groupId, properties, options )  

clearCanvas(properties) 清除画布  

createGradient(properties) 创建过渡色  
_Returns: CanvasGradient_  

createPattern(properties) 创建样式  
_Returns: CanvasPattern_  

delayLayer(layerId [, duration ]) 延迟层  

delayLayerGroup(groupId [, duration ]) 延迟层组  

detectPixelRatio([ callback ]) 侦测像素比  

draw(properties) 绘图  

drawArc(properties) 画圆弧  

drawBezier(properties) 画贝塞尔曲线  

drawEllipse(properties) 画椭圆  

drawImage(properties) 画图像  

drawLayers() 清空画布并画所有层  

drawLine(properties) 画线  

drawPolygon(properties) 画多边形  

drawQuadratic(properties) 画二次曲线  

drawRect(properties) 画矩形  

drawSlice(properties) 画扇形  

drawText(properties) 画文本  

drawVector(properties) 画向量  

getCanvasImage([ imageType ]) 获取画布上的图像  
_Returns: String_  

getEventHooks() 获取事件钩子  
_Returns: Object_  

getLayer(layerId) 获取一个层  
_Returns: Layer_  

getLayerGroup(groupId) 获取层组  
_Returns: Layer_  

getLayerIndex(layerId) 获取层索引  
_Returns: Number_  

getLayers([ callback ]) 获取所有层  
_Returns: Array_  

jCanvas.extend(properties) 扩展  
_Returns: Function_  

measureText() 测量文本尺寸  
    measureText( properties )  
    measureText( layerId )  
_Returns: Object_  

moveLayer(layerId, groupName) 移动层  

removeLayer(layerId) 删除层  

removeLayerFromGroup(layerId, groupName) 将层从组中删除  

removeLayerGroup(groupId) 删除层组  

removeLayers() 删除所有层  

restoreCanvas(properties) 恢复画布状态  

rotateCanvas(properties) 旋转画布  

saveCanvas(properties) 保存画布状态  

scaleCanvas(properties) 缩放画布  

setEventHooks(properties) 设置事件钩子  

setLayer(layerId, properties) 设置一个层  

setLayerGroup(groupId, properties) 设置层组  

setLayers(properties [, callback ]) 设置所有层  

setPixels(properties) 设置像素点

stopLayer(layerId [, clearQueue ]) 停止层  

stopLayerGroup(groupId [, clearQueue ]) 停止层组  

translateCanvas(properties) 平移画布  

