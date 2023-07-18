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