# 静态线段树

针对某些数据是固定长度的情况而且不需要再更新的情况，直接使用 `tree.query(left, right)`，`left`表示左界下标，`right`右界下标。
案例：https://github.com/l00jj/algorithm/issues/65

```java []
class SegmentTree{  
    int[] tree;
    int n;

    SegmentTree(int[] nums) {
        this.n = nums.length;
        this.tree = new int[n << 1];
        
        for (int i = 0; i < n; i++) {
            tree[i + n] = nums[i];
        }

        for (int i = n - 1; i > 0; i--) {
            tree[i] = Math.max(tree[i << 1], tree[i << 1 | 1]);
        }
    }

    public int query(int left, int right){
        int low = left + n, high = right + n + 1, best = 0;
        while (low < high) {
            if ((low & 1) > 0) {
                best = Math.max(best, tree[low++]);
            }
            if ((high & 1) > 0) {
                best = Math.max(best, tree[--high]);
            }
            low >>= 1;
            high >>= 1;
        }
        return best;
    }
}
```


# 数组线段树
```java []
class Solution {
    public long[] handleQuery(int[] nums1, int[] nums2, int[][] queries) {
        int[] count = new int[nums1.length << 2];
        boolean[] lazy = new boolean[nums1.length  << 2];
        int right = nums1.length, tail = 0;
        
        build(1, 1, right, count, nums1);

        int ansLen = 0;
        for (int i = 0; i < queries.length; i++) {
            if (queries[i][0] == 3) ansLen++;
        }

        long[] ans = new long[ansLen];
        long sum = 0l;
        for (int i = 0; i < nums2.length; i++) sum += nums2[i];
        for (int i = 0; i < queries.length; i++) {
            switch(queries[i][0]) {
                case 1 :
                    edit(1, queries[i][1] + 1, queries[i][2] + 1, 1, right, count, lazy);
                    break;
                case 2 :
                    sum += (long)queries[i][1] * count[1];
                    break;
                default: ans[tail++] = sum;
            }
        }

        return ans;
    }

    public void build(int root, int left, int right, int[] count, int[] num){
        if(left == right){
            count[root] = num[left - 1];
            return;
        }
        int mid = (right + left) >> 1;
        int leftIndex = root << 1;
        int rightIndex = (root << 1) + 1;
        build(leftIndex, left, mid, count, num);
        build(rightIndex, mid + 1, right, count, num);
        count[root] = count[leftIndex] + count[rightIndex];
    }

    // 这里设定左边承担更多
    public void spread(int root, int len, int[] count, boolean[] lazy) {
        count[root] = len - count[root];
        lazy[root] = !lazy[root];
    }
    
    public void edit(int root, int LEFT, int RIGHT, int left, int right, int[] count, boolean[] lazy) {
        int len = right - left + 1;

        if (LEFT <= left && right <= RIGHT) {
            spread(root, len, count, lazy);
            return;
        }

        int mid = (left + right) >> 1;
        int leftIndex = root << 1;
        int rightIndex = (root << 1) + 1;

        // updateLazyTochild
        if (lazy[root]) {
            spread(leftIndex, (len + 1) >> 1, count, lazy);
            spread(rightIndex, len >> 1, count, lazy);
            lazy[root] = false;
        }
        
        if (LEFT <= mid) edit(leftIndex, LEFT, RIGHT, left, mid, count, lazy);
        if (mid < RIGHT) edit(rightIndex, LEFT, RIGHT, mid + 1, right, count, lazy);
        count[root] = count[leftIndex] + count[rightIndex];
    }

}
```