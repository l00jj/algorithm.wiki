算法博客

longluo http://www.longluo.me/  

机器学习入门科普 https://illustrated-machine-learning.github.io/index.html#/  


# Java Console.log
```java


class console {
    public static void log(Object... args) {
        StringBuilder sb = new StringBuilder();
        for (Object arg : args) {
            sb.append(arg);
            sb.append(", ");
        }
        if (sb.length() > 0) sb.setLength(sb.length() - 2);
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

# 位运算
## 获取二进制数位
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
取对数，y是x的i次方，知道y和x，求i
```java
Math.log10(y) / Math.log10(x)
```

# 数学
## 四舍五入
公式：
$\left\lceil\dfrac{\textit{purchaseAmount}+5}{10}\right\rceil\cdot 10$
```python []
class Solution:
    def accountBalanceAfterPurchase(self, purchaseAmount: int) -> int:
        return 100 - (purchaseAmount + 5) // 10 * 10
```

## 以n为底的对数
python 的以2为底写法 `log2(n)` 如果需要特定底 `floor(log(num) / log(n))`  
java 的以 n 为底的写法 `(int) (Math.log(num) / Math.log(n));`  
```java []
(int) (Math.log(num) / Math.log(n));
```
验证可行，64以内都是正常：
```python []
for i in range(64):            
    num = floor(log(1 << i) / log(2))
    print(num, num == i)
```

## 余数技巧
如果需要 $\bmod\ n$ 但又需要保留 $n$ ，即 $n\bmod n$ 希望得到不是 $0$ 是 $n$，可以这样处理`(x - 1) % n + 1`  

## 步进数 $2^{?}$ 余数技巧
如果步进数为 $1$ 的数需对 $\bmod\ 2^{?}$ 因为 $2$ 方数的二进制都是只有一个 $1$ ，可以直接用位运算转化， $num = num \oplus x$

## 语言技巧
### 利用数组作为哈希值
Java中使用`List`存放数字，相同顺序相同值的`List`可被`Map`认为是一致的键
Python中使用元组`tuple`作为键，如果两个元组元素和顺序一致，也可被认为是同一个键


## Java

## Python
### 便捷模板
```python []
num = 5
formatted_num = '{:08b}'.format(num)
print(formatted_num) 0000
```
上面的代码会输出`00000101`，这是一个长度为8的二进制字符串。其中`{:08b}`是一个格式化字符串，其中0表示用0填充，8表示总长度为8，b表示以二进制格式输出。

```python []
dic = defaultdict(int)
dic = defaultdict(lambda i:-1)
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