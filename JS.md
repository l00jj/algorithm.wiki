# 特性测试

[babeljs在线测试](https://babeljs.io/repl#?)  
[babeljs 核心包 core-js](https://github.com/zloirock/core-js/)  
[es规范文件](https://tc39.es/ecma262/#sec-promise.all)  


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

`instanceof`是测试传递的函数原型属性是否存在于对象的链中，但仅在Function对象中可用，如果输入的对象是原生类型就无法使用这一方法。还有就是如果手动修改了原型链也是无法找到正确的原型链。它只能用来检查对象是否是某个类的实例，或者是否是某个类的超类。它不能用来检查基本类型（如数字、字符串和布尔值）是否属于某个类。对于基本类型，可以使用`typeof`操作符来检查它们的类型。例如，你可以使用`typeof 0 === 'number'`来检查`0`是否是一个数字。

```javascript
function A() { };
function B() { };
B.prototype = Object.create(A.prototype);
B.prototype.constructor = A;
// 同于
class A {}; 
class B extends A{};
```

另外
```javascript
class A {}; 
class B extends A{};
var b = new B();
Object.getPrototypeOf(b) === B.prototype // true b的原型是和B.prototype是致的都是指b对象的原型，而如果继续翻这个原型可以找到A的原型，因为B继承A
```

# 防抖
事件延迟`T`ms执行，期间触发重新计算延迟`T`，执行时永远采用新参数执行
```javascript
var debounce = function(fn, t) {
    let time = 0;
    return function(...args) {
        clearTimeout(time);
        time = setTimeout(() => fn(...args), t);
    }
};
```

# 节流
无任务时首次触发正常执行，完毕后进入`T`ms冷却状态，如期间有触发，不马上执行，记录最后一次传入参数，在`T`ms计时结束后用最新的参数执行，并再次进入冷却状态。
```
/**
 * @param {Function} fn
 * @param {number} t
 * @return {Function}
 */
var throttle = function(fn, t) {
    let open = true;
    let lastArgs = null;

    function check() {
        if (lastArgs) {
            trigger(...lastArgs);
            lastArgs = null;
        } else open = true
    }

    function trigger(...args) {
        setTimeout(check, t);
        return fn(...args);
    }

    return function(...args) {
        if (open) {
            open = false;
            trigger(...args);
        } else {
            lastArgs = args;
        }
    }
};
```