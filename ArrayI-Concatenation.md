[Array I - Concatenation](https://leetcode.com/problems/concatenation-of-array/)

Here's my simple, clean solution to this quick concatenation exercise.

```javascript
/**
 * @param {number[]} nums
 * @return {number[]}
 */

var getConcatenation = function(nums) {
    return [...nums, ...nums];
};
```
