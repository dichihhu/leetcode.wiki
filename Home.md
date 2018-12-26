Welcome to the leetcode wiki!

## 56 Merge Intervals
* std::sort is fast
* vector insert/erase operations are slow
* logic: 
  1. find the interval with the smallest start point in the input intervals, push it into result queue.
  2. if the next interval is not overlapped with the previous one, push it into result queue.    
  3. if the next interval is overlapped with the previous one:
     * if the end point is smaller or equal to the previous end point, ignore this interval
     * if the end point is larger than the previous end point, replace the end point

## 686 Repeated String Match
* std::find is faster than hand-made character comparison
* Code snippets in comments might be toxic, pay attention
* The reason why STL did not use KMP algorithm is because that it though improves worst-case scenario but needs extra memory. It might not worth the effort in normal scenarios.

## 55 Jump Game
* For using recursion, remember to firstly define end conditions.
* Test cases help in finding solutions.
* Dynamic programming: top-down methods can be improved by memoization. Bottom-up methods remove recursion and use less memory.
* what if the question asks for all possible paths?

## 962 Maximum Width Ramp
* Brute force solution: O(n^2)
* Sort the indices by associated values; there is a ramp if and only if a later element has a larger index than the previous one:  Time O(nlog(n)), Space O(n)
* Find the local minimum indices and push them into a stack; for each local min the ramp only exists if there is a larger value exists with a larger index; Test from the last element of the sequence to check if the pair (stack.front(), last) forms a ramp, if not, pop the stack and test next entry in the stack: Time O(n), Space O(n)
* Making the input sequence "convex" transforms the problem into an easier equivalent.
