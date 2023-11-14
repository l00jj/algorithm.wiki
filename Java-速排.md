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
    // 数组, 左边界, 右边界, 目标下标
    static int quickSelect(int[] nums, int left, int right, int target) {
        if (left == right) return nums[target];
        
        // 随机化
        // Random random = new Random();
        // int index = left + random.nextInt(right - left + 1);
        // swap(nums, index, left);

        int x = nums[left], i = left - 1, j = right + 1;
        while (i < j) {
            do i++; while (nums[i] < x);
            do j--; while (nums[j] > x);
            if (i < j) swap(nums, i, j);
        }
        if (target <= j) return quickSelect(nums, left, j, target);
        else return quickSelect(nums, j + 1, right, target);
    }

    static void swap(int[] nums, int i, int j) {
        int tmp = nums[i];
        nums[i] = nums[j];
        nums[j] = tmp;
    }
```

## 旧版 - 会被用例针对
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

# 数列转数组
```java []
// List<Integer> -> int[]
list.stream().mapToInt(Integer::intValue).toArray();
// List<Long> -> long[]
list.stream().mapToLong(Integer::longValue).toArray();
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
[List改内置-骚操作](https://github.com/l00jj/algorithm/wiki/Java-List-%E6%8B%86%E8%A7%A3)

# Long 优先堆
```java []
Queue<Integer> queueA = new PriorityQueue<>((v1, v2) -> v2 - v1);
queueA.offer(1);
queueA.poll();
Long.compare(disB, disA);
queueA.size();
```
