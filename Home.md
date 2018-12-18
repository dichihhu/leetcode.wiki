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
