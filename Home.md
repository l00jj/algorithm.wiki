## 通用
### 位运算
#### 获取二进制数位
获取最低位第一个1
```java
num & -num
```
数列获取头一个1
```java
int max = 1;for (int num : nums)while (max <= num)max <<= 1;
```
获取第一个0、1
```java
(~num) & -(~num); // 获取第一个0
Integer.lowestOneBit​(~num); // 获取第一个0
Integer.lowestOneBit (num); // 获取第一个1
```

## Java
### 便捷模板
```java
class console {
    public static <T> void log(T... input){
        StringBuilder sb = new StringBuilder();
        for (T i: input) {
            sb.append(i.toString());
            sb.append(' ');
        }
        System.out.println(sb.toString());
    }
}
    public static String to2(int num) {
        int len = 32;
        char[] chars = new char[len];
        for (int i = 0; i < len; i++) {
            chars[len - i - 1] = (char)('0' + (num >> i & 1));
        }
        return new String(chars);
    }
}
```
```java
Deque<Integer> stack = new ArrayDeque();
stack.addLast();
stack.pollLast();
Queue<Integer> queue = new LinkedList();
queue.offer();
queue.poll();
while (!queue.isEmpty()) {}
Queue<Integer> queue = new PriorityQueue<>((o1, o2) -> o2 - o1);
queue.offer(1);
queue.poll();
// res = int[][]
console.log(Arrays.deepToString(res));
// res = int[]
console.log(Arrays.toString(res));
// res = ArrayList()
console.log(Arrays.toString(res.toArray()));
// res = HashSet()
HashSet<Integer> set = new HashSet();
int[] res = set.stream().mapToInt(Integer::intValue).toArray()
// res = HashMap()
map.forEach((k,v)->console.log("k="+k + "  v="+v));
```
### 自定义比较器
```java
@FunctionalInterface
interface Comp {
    boolean c(int a, int b);
}

class MyComparator {
    public boolean max(int a, int b) {
        return a > b;
    }
    public boolean min(int a, int b) {
        return a < b;
    }
}

class Solution {

    static MyComparator comp = new MyComparator();

    public int[] main(int[] nums) {
        todo(45, 12, comp::max);
    }
    
    public void todo(int a, int b, Comp comparator) {
        System.out.print(comparator.c(a, b));
    }
}
```
### Map和TreeMap配合模板
```java
var groups = new HashMap<Integer, TreeMap<Integer, Integer>>();
for (int x : nums) groups.computeIfAbsent((x % k), key -> new TreeMap<>()).merge(x, 1, Integer::sum);
```
### 浮点值转int不会出现越界
Math.floor()存在一定的int保护机制，原理是浮点值转int时不会出现越界，最后一个硬转int会出现越界负数，数值不正确
```java
System.out.println((int)Math.floor(1e10));
System.out.println((int)Math.floor(10000000000l));
System.out.println((int)1e10);
System.out.println((int)10000000000l);
```

## Python
### 倒序对比
`a == a[::-1]`，字符串头部与结尾双指针对比，常用于回文判断
### 使用defaultdict修改默认行为
```python
dic = defaultdict(int)
dic[0] += 1
dic[-1] = 1
```
### 二分查找bisect
`bisect_left` 是有相同值出现，优先插左边  
`bisect_right` 是有相同值出现，优先插右边，等于高效版`bisect_left(nums, target, key = lambda v: v - 1)`
#### 二分查找某一区域长度
`arr = [int...]`， 在arr内找出数值最小为`left`，最大为`right`，对应的最大区域长度或区域下标
```python
bisect_right(arr, right) - bisect_left(arr, left)
```
> [bisect API](http://study.yali.edu.cn/pythonhelp/library/bisect.html#module-bisect)  

### 内置函数
#### 排序指南
https://docs.python.org/zh-cn/3/howto/sorting.html#sortinghowto
通常情况下，如果不显式加入指示，默认是对比成员本身或成员的第一个成员，指南内有对应的说明如何更改这个情况。

#### Zip
> [Zip API](https://docs.python.org/zh-cn/3/library/functions.html#zip)  

在多个迭代器上并行迭代，从每个迭代器返回一个数据项组成元组。  
```python
print(list(zip(range(4),range(5),range(6),range(7))))
# [(0, 0, 0, 0), (1, 1, 1, 1), (2, 2, 2, 2), (3, 3, 3, 3)]
```

### 函数如何引入比较器
```python
import operator
operator.add
operator.xor
```
### 叠加器/累加器
```python
# http://study.yali.edu.cn/pythonhelp/library/itertools.html#itertools.accumulate
itertools.accumulate(iterable[, func, *, initial=None])
[v for v in enumerate(accumulate(list, operator.mul))]
# http://study.yali.edu.cn/pythonhelp/library/functools.html?highlight=reduce#functools.reduce
functools.reduce(function, iterable[, initializer])
```
#### 横表转竖表
```python
# 横表转竖表
t = []
t.append(list(accumulate((i[0] for i in col), initial = 0)))
```
### 如何定义参数和使用
(num=123,val) 报错，带默认值的参数必须放在最后
(val,\*,num=123)这个\*用于隔断之前的值，如果要修改最后num的值，需要在使用的时候fun(1,num=7)这样修改

https://www.cnblogs.com/happyyangyanghappy/p/17085375.html

### 优先堆的使用
它主要的特点是需要一个额外的数列，并且原地修改这个数列，如果是pop这种弹出操作，数列会真实减少长度
http://study.yali.edu.cn/pythonhelp/library/heapq.html

### List的下标取值范围
可以看到，-5%3本应是-2越界查询，但是python会识别出需要尽量在数列内找到一个下标所以自动+3找到下标1返回，但直接-2是表示倒数第二个的意思
```python
counter = [0] * 10
counter[-5 % 3] = 1
counter[-2] = 2
print(counter)
```