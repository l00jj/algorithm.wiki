# numpy
### count_nonzero
科学型count，遇到0的情况自动none
```python
import numpy as np
class Solution:
    def maxDivScore(self, nums: List[int], divisors: List[int]) -> int:
        nums = np.array(nums, dtype=np.int32)
        score = [np.count_nonzero(nums % i) for i in divisors]
        i = min(range(len(divisors)), key=lambda x: (score[x], divisors[x]))
        return divisors[i]
```