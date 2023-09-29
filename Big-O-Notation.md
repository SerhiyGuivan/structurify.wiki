Big O notation, often denoted as O(), is a mathematical notation used to analyse the performance of an algorithm. It specifically looks at the worst-case scenario of an algorithm.

It tells us how long a function will take to execute or how much space in memory will be taken up as the input to that function approaches infinity (becomes very large).

The Graph of Big O Notation is a useful way of comparing Big Os:

![big-o](https://github.com/SerhiyGuivan/study/assets/15158417/26b333a8-e675-4515-9b13-e729508e8dfc)

In Big O notation:

* **Constant Time**: O(1) represents algorithms with constant time complexity. The runtime does not depend on the input size.

* **Logarithmic Time**: O(log n) represents algorithms with logarithmic time complexity. The runtime grows slowly as the input size increases.

* **Linear Time**: O(n) represents algorithms with linear time complexity. The runtime increases linearly with the input size.

* **Linearithmic Time**: O(n log n) represents algorithms with linearithmic time complexity. Common in efficient sorting and searching algorithms.

* **Quadratic Time**: O(n^2) represents algorithms with quadratic time complexity. The runtime grows quadratically with the input size.

* **Polynomial Time**: O(n^k), where k is a constant greater than 2, represents polynomial time complexity. Higher values of k indicate more severe polynomial growth.

* **Exponential Time**: O(2^n) represents algorithms with exponential time complexity. The runtime grows exponentially with the input size.

* **Factorial Time**: O(n!) represents algorithms with factorial time complexity. The runtime grows factorially with the input size and is extremely inefficient.

Big O notation is a useful tool for comparing and analyzing the efficiency of different algorithms and for understanding how an algorithm's performance scales with input size. It helps developers make informed choices about which algorithm to use for a specific problem and to optimize code for better performance.