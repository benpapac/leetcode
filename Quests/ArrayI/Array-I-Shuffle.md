[Array I - Shuffle]()

Here's my simple solution to a quick shuffle puzzle. Nice to shake the rust off of js syntax.

```javascript
/**
 * @param {number[]} nums
 * @param {number} n
 * @return {number[]}
 */

var shuffle = function(nums, n) {
    const split = n-1;
    let result = [];
    for (let i = 0; i<n; i++) {
        result.push(nums[i], nums[i+n]);
    }

    return result;
}
```
### Journal
#### constraints
all right, an array will always have an event length of 2n.
values are always integers
n is between 1 an 500, inclusive (no big deal for memory or time)
any value in the list will always be less than 10^3, which again, isn't *really* an issue, given the operation involved.

#### unknowns
........
numbers could all be the same? In which case, in the real world, harder to know the function did what we wanted.
...... merp. 
#### output
we gotta shuffle 'em, a/b style. pretty clear.
given [1,2,3,3,2,1] we want [1,3,2,2,1,3].
improvements?

#### scratch
// step one: get the halfway mark in the array. remember we're zero indexed, so if n =4, we want index 3!!!
// slices cost memory, don't they? we're making copies. hm. well we can start there, anyway.
// can I get away with only passing the first arg in slice? let's see.
// Doi! Of course this wasn't right! Quick fix. Gotta alternate.
// okay. I overthought it with i+n-1. What's happening there?
i=0, n=3, i+n = 3. AH! n = the first number AFTER the split! So that's exactly where we want to start! Gotcha. Cool.
