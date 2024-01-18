# Python 版本

这个版本来自 [3008. 找出数组中的美丽下标 II](https://leetcode.cn/problems/find-beautiful-indices-in-the-given-array-ii/) - [第 380 场周赛](https://leetcode.cn/contest/weekly-contest-380) ；

如果单次 KMP 可以直接合并里面的环节，代码是找到全部重叠的开头下标列表；


```python []
class Solution:

    def createNext(self, target: str) -> List[int]:
        n, left, right = len(target), 0, 1
        next = [-1] * n
        while right < n:
            while right < n and target[left] == target[right]:
                next[right], left, right = next[left], left + 1, right + 1
            if right < n: next[right], left = left, next[left]
            left, right = left + 1, right + 1
        return next

    def kmp(self, source: str, target: str) -> List[int]:
        n, m = len(source), len(target)
        next = self.createNext(target)

        # 单独对 target 自身做一次 kmp 找到匹配后最近一个重启前缀点
        reStart = -1
        for tHeadChar in target[1:]:
            reStart += 1
            while reStart > -1 and target[reStart] != tHeadChar: reStart = next[reStart]

        tIndex = 0
        res = []
        for sIndex, sChar in enumerate(source):
            if target[tIndex] == sChar:
                if tIndex == m - 1:
                    # 单次 kmp 直接反馈 即可 即可
                    res.append(sIndex - m + 1)
                    # 由于需要继续检测下个位置，这里人为加入一次错误并回到最近一个前缀点
                    tIndex = reStart
            else:
                while tIndex > -1 and target[tIndex] != sChar: tIndex = next[tIndex]
            tIndex += 1
        return res
```

灵神的理解（可以不看）：https://www.zhihu.com/question/21923021/answer/37475572  
容易理解的版本：https://zhuanlan.zhihu.com/p/83334559  
容易记忆的版本：https://blog.csdn.net/weixin_52622200/article/details/110563434  

# 要点记忆

主要流程
1. 理解为动态规划，需要造一个 $next[]$，表示匹配失败是匹配字符下标往前跳到什么地方；
2. $next[]$ 实际代表就是当前位置前面位置都是适配的字符，反过来，造 $next[]$时也适用；
3. 造 $next[]$的分支判断是先判断当前是否符合，再一起进行，起始为 `left=-1, right=0`；

优化流程
1. 造 $next[]$中若一起前进后还是相等，是 `next[right] = next[left]`，因为之前都一致，如果错一个都错，理解为并集查；
2. 由于第 $1$点导致除了下标 $0$以外还有大量 $-1$跳转，所以如果进行并集优化，在使用时不能按照逐步分解使用需要在跳转后下标 $+1$；


# 不使用并集查优化的模板

上面优化流程实际会导致使用时需要双循环，如果字符串中只要小量的重复前缀，实际可能不优化会更好。

```java []
    private int[] createNext(char[] list) {
        final int end = list.length - 1; 
        int[] next = new int[list.length];
        int left = -1, right = 0;
        next[0] = -1;

        while (right < end) {
            if (left == -1 || list[left] == list[right]) {
                if (list[++left] == list[++right]) {
                    next[right] = left;
                } else {
                    next[right] = left;
                    left = next[left];
                }
            } else left = next[left];
        }

        return next;
    }

    private int kmp(int[] source, char[] target, int[] next) {
        int sIndex = 1, tIndex = 0;
        while (sIndex <= source[0] && tIndex < target.length) {
            if (source[sIndex] == target[tIndex]) {
                sIndex++;
                tIndex++;
            } else {
                if (tIndex == 0) sIndex++;
                else tIndex = next[tIndex];
            }
        }
        return tIndex;
    }
```

# 力扣官方模板
[力扣官方模板](https://leetcode.cn/problems/find-the-index-of-the-first-occurrence-in-a-string/solution/shi-xian-strstr-by-leetcode-solution-ds6y/)  

```java []
class Solution {
    public int strStr(String haystack, String needle) {
        int[] next = getNext(needle);
        char[] hChar = haystack.toCharArray();
        char[] nChar = needle.toCharArray();
        for (int i = 0, j = 0; i < hChar.length; i++) {
            if (nChar[j] == hChar[i]) {
                j++;
                if (j == nChar.length) return i - nChar.length + 1;
            } else {
                while (j > -1 && nChar[j] != hChar[i]) j = next[j];
                j++;
            }
        }

        // 另外一个双循环版本
        // while (sIndex <= source[0] && tIndex < target.length) {
        //     while (tIndex > -1 && source[sIndex] != target[tIndex]) tIndex = next[tIndex];
        //     sIndex++;
        //     tIndex++;
        // }
        return -1;
    }

    public int[] getNext(String needle) {
        char[] arr = needle.toCharArray();
        int[] next = new int[arr.length];
        int left = -1, right = 0;
        next[0] = -1;
        while (right < arr.length - 1) {
            if (left == -1 || arr[left] == arr[right]) {
                if (arr[++left] == arr[++right]) {
                    next[right] = next[left];
                } else {
                    next[right] = left;
                    left = next[left];
                }
            } else left = next[left];
        }
        return next;
    }   
}
```