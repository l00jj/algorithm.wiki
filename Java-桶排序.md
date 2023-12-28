```java []
        BitSet bitSet = new BitSet();
        for (int num : nums) bitSet.set(num);
        int[] list = new int[tail];
        int size = 0;
        for (int x = bitSet.nextSetBit(0); x > -1; x = bitSet.nextSetBit(x + 1)) list[size++] = x;
```