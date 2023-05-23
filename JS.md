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