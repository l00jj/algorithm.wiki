# 模板
容易理解的版本：https://zhuanlan.zhihu.com/p/83334559
容易记忆的版本：https://blog.csdn.net/weixin_52622200/article/details/110563434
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