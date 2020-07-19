Hashtable
拿一个hashtable记录下出现过的sum
* [two-sum](https://leetcode.com/problems/two-sum/submissions/)
用hashmap记录下前面出现过的值，这样再出现就用sum-target，就是subarray的数量
* [subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/)
拿hashtable记录下prefixsum % k
* [continous-subbary-sum](https://leetcode.com/problems/continuous-subarray-sum/)
拿hashtable记录下prefixSum % K，但是有一点要注意，就是这里array可能有负数，所以在计算mod到时候要加上一个K
* [subarray-sums-divisible-by-k](https://leetcode.com/problems/subarray-sums-divisible-by-k/)

这个没有hashtable，但是有product（集合）， 如果producte大于target，那种将有j-i+1个subarray
* [subarray-product-less-than-k](https://leetcode.com/problems/subarray-product-less-than-k/submissions/)
也是一个prefixsum的题目，这里注意中间的pivot是不算值的，所以在计算两边值时还要减去pivot
* [find-pivot-index](https://leetcode.com/problems/find-pivot-index/)
一个prefixSum的题目，


