Problem Statement: We are given a number and we need to transform that number into '0' by taking one of two steps - either decreasing the number by 1 (consider method #1) or by finding two factors of the number in question and taking the larger of the two (method #3, e.g. 16 can turn into 8 because 8*2 == 16).

This problem started off with a greedy solution. For the number we are given - find the closest set of factors such that the impact of the step is maximized. So this complexity looks like n*sqrt(n) because for each number, we need to atleast consider all numbers up to the square root of n in order to find the the number that will decrease n by the most. 

This solution didn't work because greedy algorithms won't work in this case - the path taken isn't always the largest decrease, since intermediate numbers may have more factors down the road. If you move from a large number to a prime number, that is likely worse than moving to a slightly larger number with more factors.

The approach I settled on that passed the tests relies on building up the steps of every number from the ground up. This type of solution I'll be calling 'build up' and somewhat of a 'reverse transverse' because we start with 1 and move our way up the to the limit number, and build up the steps for each number along the way. In this way, we've created the answer for every number, and then are simply accessing the array for any given 'n'. This time complexity doesn't exactly scale as 'n' grows, but the initial array takes the limit*sqrt(limit) to create. The solution in HackerRank only works if you have the ability to create the array outside the for loop.

I haven't thought of a solution in which you can solve the problem on every 'n' individually without changing the for loop.

