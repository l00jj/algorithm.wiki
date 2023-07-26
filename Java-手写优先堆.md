# 简易 - 支持索引

只能取最小，支持 `int`， `list[0]` 为结尾下标。

```java []
    static void swap(int[] arr, int i, int j) {
        int tmp = arr[i];
        arr[i] = arr[j];
        arr[j] = tmp;
    }
    static void heapOffer(int[] list, int[] item,  int val) {
        list[++list[0]] = val;
        heapUp(list, item, list[0]);
    }
    static void heapUp(int[] list, int[] item, int cIndex) {
        int pIndex = cIndex >> 1;
        while (cIndex > 1 && item[list[cIndex]] < item[list[pIndex]]) {
            swap(list, cIndex, pIndex);
            cIndex >>= 1;
            pIndex = cIndex >> 1;
        }
    }
    static int heapPoll(int[] list, int[] item) {
        final int res = list[1];
        swap(list, 1, list[0]--);
        heapDown(list, item, 1);
        return res;
    }
    static void heapDown(int[] list, int[] item, int cIndex) {
        final int end = list[0];
        int lIndex, rIndex, tIndex;
        while (cIndex < end) {
            lIndex = cIndex << 1;
            rIndex = cIndex << 1 | 1;
            if (lIndex > end) break;
            if (rIndex > end || item[list[lIndex]] < item[list[rIndex]]) tIndex = lIndex;
            else tIndex = rIndex;
            if (item[list[cIndex]] > item[list[tIndex]]) {
                swap(list, cIndex, tIndex);
                cIndex = tIndex;
            } else break;
        }
    }
```
```java []
    static void swap(int[] arr, int i, int j) {
        arr[i] ^= arr[j];
        arr[j] ^= arr[i];
        arr[i] ^= arr[j];
    }
```