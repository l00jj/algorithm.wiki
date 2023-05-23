# 自定义比较器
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
# 快排模版
基本思想是基于随机取一个数，把小于等这个数的安排在左侧，大于的安排在右侧，逐步细分
这个是较优的代码方案，记忆点，tail最后会落在<=target最后一个下标上
```java
    static void quicksort(int[] list, int[] item, int left, int right) {
        if (left >= right) return;
        int head = left - 1, tail = right + 1;
        int target = item[list[head + tail >> 1]];
        while (head < tail) {
            do head++; while (item[list[head]] < target);
            do tail--; while (item[list[tail]] > target);
            if (head < tail) swap(list, head, tail);
        }
        quicksort(list, item, left, tail); quicksort(list, item, tail + 1, right);
    }

    static void swap(int[] arr, int i, int j) {
        int tmp = arr[i];
        arr[i] = arr[j];
        arr[j] = tmp;
    }
```

# 数组分界排序
```java
// arr 数组, target 预设判定位置, low 范围左界, high 范围右界
    public void rangeSort(int[] arr, int target, int low, int high) {
        if (target == high) return;

        while(low < high){
            int position = toSort(arr, low ,high);
            if(position == target){
                break;
            } else if (position < target) {
                low = position + 1;
            } else {
                high = position - 1;
            }
        }
    }

    public int toSort(int[]arr, int low, int high){
        int key = arr[low];
        while(low < high){
            while(low < high && arr[high] >= key) high--;
            arr[low] = arr[high];
            while(low < high && arr[low] < key) low++;
            arr[high] = arr[low];
        }
        arr[low] = key;
        return low;
    }
```
# Map和TreeMap配合模板
```java
var groups = new HashMap<Integer, TreeMap<Integer, Integer>>();
for (int x : nums) groups.computeIfAbsent((x % k), key -> new TreeMap<>()).merge(x, 1, Integer::sum);
```
# 浮点值转int不会出现越界
Math.floor()存在一定的int保护机制，原理是浮点值转int时不会出现越界，最后一个硬转int会出现越界负数，数值不正确
```java
System.out.println((int)Math.floor(1e10));
System.out.println((int)Math.floor(10000000000l));
System.out.println((int)1e10);
System.out.println((int)10000000000l);
```
# List改内置-骚操作
```java
class Solution extends java.util.AbstractList<List<Integer>> {

    private static final AnsElement ANS_ELEMENT = new AnsElement();
    private static final int[] EMPTY_TMPL = new int[1000];
    private static final int[] CONTAINER = new int[1001];
    private static int size;

    private int[][] items1, items2;
    private int pos = 1;

    public List<List<Integer>> mergeSimilarItems(int[][] items1, int[][] items2) {
        if (items1.length > items2.length) {
            this.items1 = items1;
            this.items2 = items2;
        } else {
            this.items1 = items2;
            this.items2 = items1;
        }
        return this;
    }

    @Override
    public List<Integer> get(int index) {
        while (CONTAINER[pos] == 0) {
            ++pos;
        }
        ANS_ELEMENT.value = pos;
        ANS_ELEMENT.weight = CONTAINER[pos];
        CONTAINER[pos] = 0;
        return ANS_ELEMENT;
    }

    @Override
    public int size() {
        if (items2 != null) {
            if (size != 0) {
                // 不是第一次调用，清空容器
                System.arraycopy(EMPTY_TMPL, 0, CONTAINER, 0, size);
            }
            size = items1.length;
            for (int[] item : items1) {
                CONTAINER[item[0]] = item[1];
            }
            items1 = null;
            for (int[] item : items2) {
                if (CONTAINER[item[0]] == 0) {
                    // 初次记录
                    ++size;
                    CONTAINER[item[0]] = item[1];
                } else {
                    // 再次记录
                    CONTAINER[item[0]] += item[1];
                }
            }
            items2 = null;
        }
        return size;
    }

    /** 答案元素 */
    private static class AnsElement extends java.util.AbstractList<Integer> {

        private int value, weight;

        @Override
        public Integer get(int index) {
            return index == 0 ? value : weight;
        }

        @Override
        public int size() {
            return 2;
        }
    }
}
```

