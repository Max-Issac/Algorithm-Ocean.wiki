总结一些binary search（一下简称bs）的题目。

1、 看到有sorted array要想到bs

2、 提到用小于O(n)的时间复杂度，要想到bs

3、 有一种找range的问题，也要想到用bs

#找range

这类题目咋看上去不是bs，但是他们的共同点是结果都在一个范围，并且要一个个试是否满足条件，那就可以用bs

模板
```
    public int minEatingSpeed(int[] piles, int H) {

        // Find the range
        int sum = 0, max = Integer.MIN_VALUE;
        for (int p : piles) {
            sum += p;
            max = Math.max(max, p);
        }
        
        // Use the range to find the answer. 
        int l = Math.max(1, sum/H), r = max;
        while (l < r) {
            int m = (l + r) / 2, total = 0;
            for (int p : piles) 
                total += (p+m-1)/m;
            if (total > H) 
                l = m + 1; 
            else 
                r = m;
        }
        return l;
    }
```
* [find-the-smallest-divisor-given-a-threshold](https://leetcode.com/problems/find-the-smallest-divisor-given-a-threshold/submissions/)
* [koko-eating-bananas](https://leetcode.com/problems/koko-eating-bananas/)
* [capacity-to-ship-packages-within-d-days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/discuss/256729/javacpython-binary-search/351188?page=3)
* [minimize-max-distance-to-gas-station](https://leetcode.com/problems/minimize-max-distance-to-gas-station/)
* [minimum-number-of-days-to-make-m-bouquets](https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/submissions/)
* [split-array-largest-sum](https://leetcode.com/problems/split-array-largest-sum/)
