# jCanvas Object 对象jCanvas
jCanvas includes a `jCanvas` object as part of the `jQuery` object.  
jCanvas包含jCanvas对象，它是jQuery对象的一部分  

`$.jCanvas`

The `jCanvas` object contains the following properties/methods:  
jCanvas对象包含了下边的属性/方法：  
`defaults`: an object containing jCanvas's default properties  
`defaults`：包含了jCanvas默认属性的对象。 
 
`prefs`: a clone of the defaults object, which can be modified by the jCanvas function.  
`prefs`：`defaults`对象的副本，它会被jCanvas的函数修改。  

`extend`: a method for extending jCanvas with custom methods.  
`extend`：用来扩展jCanvas自定义方法的方法  

## Overriding jCanvas defaults 覆盖jCanvas默认设置

If you wish to override any of jCanvas’s default property values, set the properties explicitly or use jQuery’s `$.extend`:    
如果你想覆盖jCanvas的默认属性值的话，就显式地设置那些属性，或者使用jQuery的`$.extend`方法：    

```javascript
$.jCanvas.defaults.fromCenter = false;
```
```javascript
$.extend($.jCanvas.defaults, {
  fromCenter: false,
  inDegrees: false
});
```