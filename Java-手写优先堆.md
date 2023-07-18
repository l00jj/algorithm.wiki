# 简易

只能取最小，支持 `int`， `list[0]` 为结尾下标。

```java []
static void heapOffer(int[] list, int val) {
        list[++list[0]] = val;
        heapUp(list, list[0]);
    }
    static void heapUp(int[] list, int cIndex) {
        int pIndex = cIndex >> 1;
        while (pIndex > 0 && list[cIndex] < list[pIndex]) {
            swap(list, cIndex, pIndex);
            cIndex = pIndex;
            pIndex = cIndex >> 1;
        }
    }
    static int heapPoll(int[] list) {
        final int res = list[1], end = --list[0];
        swap(list, 1, end + 1);
        int cIndex = 1, lIndex, rIndex, tIndex;
        while (cIndex > end) {
            lIndex = cIndex << 1;
            rIndex = cIndex << 1 | 1;
            if (lIndex > end) break;
            if (rIndex > end) tIndex = lIndex;
            else if (list[])
        }
        return res;
    }
    static void heapDown(int[] list, int index) {
        if list
    }
```

# 支持索引

```java []
    static void heapOffer(int[] list, int[] item,  int val) {
        list[++list[0]] = val;
        heapUp(list, list[0]);
    }
    static void heapUp(int[] list, int[] item, int cIndex) {
        int pIndex = cIndex >> 1;
        while (pIndex > 0 && item[list[cIndex]] < item[list[pIndex]]) {
            swap(list, cIndex, pIndex);
            cIndex = pIndex;
            pIndex = cIndex >> 1;
        }
    }
    static int heapPoll(int[] list, int[] item) {
        final int res = list[1], end = --list[0];
        swap(list, 1, end + 1);
        heapDown(list, item, 1);
        return res;
    }
    static void heapDown(int[] list, int[] item, int index) {
        int cIndex = 1, lIndex, rIndex, tIndex;
        while (cIndex > end) {
            lIndex = cIndex << 1;
            rIndex = cIndex << 1 | 1;
            if (lIndex > end) break;
            if (rIndex > end || item[list[lIndex]] < item[list[rIndex]]) tIndex = lIndex;
            else tIndex = lIndex;
            if (item[list[cIndex]] > item[list[tIndex]]) {
                swap(list, cIndex, tIndex);
                cIndex = tIndex;
            } else break;
        }
    }
```