# 查对象原型链
输入obj和class，查询obj是否是class生成的对象，或者是class超类生成的对象
```javascript
var checkIfInstanceOf = function(obj, classFunction) {
    if (obj === null || obj === undefined) return false;
    while (obj = Object.getPrototypeOf(obj)) {
        if (obj.constructor === classFunction) return true;
    }
    return false;
};
```

`isPrototypeOf`是一个可用于`Object.prototype`对象上的函数，它允许测试一个特定的对象是否在另一个对象的原型链中。由于此方法定义在`Object.prototype`上，因此它对所有对象都可用。但是这个方法是反向的，类查对象

`instanceof`是测试传递的函数原型属性是否存在于对象的链中，但仅在Function对象中可用，如果输入的对象是原生类型就无法使用这一方法。还有就是如果手动修改了原型链也是无法找到正确的原型链。

```javascript
function A() { };
function B() { };
B.prototype = Object.create(A.prototype);
B.prototype.constructor = A;
// 同于
class A {}; 
class B extends A{};
```