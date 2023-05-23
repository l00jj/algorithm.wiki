# 查对象原型链
```javascript
var checkIfInstanceOf = function(obj, classFunction) {
    if (obj === null || obj === undefined) return false;
    while (obj = Object.getPrototypeOf(obj)) {
        if (obj.constructor === classFunction) return true;
    }
    return false;
};
```