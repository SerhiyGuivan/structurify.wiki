![image](https://github.com/SerhiyGuivan/study/assets/15158417/e9add296-6f6c-4e5a-961b-9fa715f7a4f5)

Big O Notation is a very important computer science concept that all developers should understand, because If you don’t, you could end up writing some very inefficient functions at the wrong time, resulting in a poor performing program.

Big O Notation is something that is taught to computer science students, so chances are, if you’re a self-taught developer (like myself), it’s something you won’t have come across in web dev courses.

It tells us how long a function will take to execute or how much space in memory will be taken up as the input to that function approaches infinity (becomes very large).

The Graph of Big O Notation is a useful way of comparing Big Os:

![big-o](https://github.com/SerhiyGuivan/study/assets/15158417/26b333a8-e675-4515-9b13-e729508e8dfc)

### Constant Time Complexity (O(1)):

```ts
// Example of O(1) complexity
function printFirstElement(arr: number[]): void {
    console.log(arr[0]);
}
```
The **printFirstElement** function has a constant time complexity of O(1) because it performs a single operation (accessing and printing the first element of the array) regardless of the size of the input array. In other words, the time it takes to execute this function does not depend on the size of the input array; it always takes the same amount of time to access and print the first element.

Constant time complexity (O(1)) means that the algorithm's running time or resource usage remains constant, regardless of the input size. In this case, the input array's size could be 1 element, 10 elements, or 1,000 elements, and the function will still perform a single operation to access and print the first element, taking the same amount of time in each case.

### Logarithmic Time Complexity (O(log n)):

In algorithms with logarithmic time complexity, the time it takes to solve a problem grows slowly as the size of the input (n) increases. Specifically, it grows logarithmically, typically with a base of 2. This means that as you double the size of the input, the number of operations or iterations required doesn't double; it only increases by a constant amount.

```ts
// Example of O(log n) complexity (Binary Search)
function binarySearch(arr: number[], target: number): number | null {
    let low = 0;
    let high = arr.length - 1;
    
    while (low <= high) {
        const mid = Math.floor((low + high) / 2);
        if (arr[mid] === target) {
            return mid;
        } else if (arr[mid] < target) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return null;
}
```

Binary search is a classic example of O(log n) complexity. It efficiently finds the position of a target element in a sorted array by repeatedly dividing the search space in half.

* If arr has 16 elements, binary search may take at most 4 iterations.
* If arr has 32 elements, it may take at most 5 iterations.
* If arr has 64 elements, it may take at most 6 iterations.

As you can see, the number of iterations doesn't grow linearly with the size of the input; it grows logarithmically.

### Linear Time Complexity (O(n)):

In algorithms with linear time complexity, the time it takes to solve a problem grows linearly with the size of the input (n). This means that if you double the size of the input, the number of operations or iterations required will roughly double as well.

```ts
function sumArrayElements(arr: number[]): number {
    let sum = 0;
    for (let i = 0; i < arr.length; i++) {
        sum += arr[i];
    }
    return sum;
}
```

* If arr has 10 elements, the function performs 10 iterations.
* If arr has 20 elements, the function performs 20 iterations.
* If arr has 100 elements, the function performs 100 iterations.

As you can see, the number of operations scales in a linear fashion with the size of the input.

### Linearithmic Time Complexity (O(n log n)):

```ts
// Example of O(n log n) complexity (Merge Sort)
function mergeSort(arr: number[]): number[] {
    if (arr.length <= 1) {
        return arr;
    }
    
    const middle = Math.floor(arr.length / 2);
    const left = arr.slice(0, middle);
    const right = arr.slice(middle);
    
    return merge(mergeSort(left), mergeSort(right));
}

function merge(left: number[], right: number[]): number[] {
    let result: number[] = [];
    let leftIndex = 0;
    let rightIndex = 0;
    
    while (leftIndex < left.length && rightIndex < right.length) {
        if (left[leftIndex] < right[rightIndex]) {
            result.push(left[leftIndex]);
            leftIndex++;
        } else {
            result.push(right[rightIndex]);
            rightIndex++;
        }
    }
    
    return result.concat(left.slice(leftIndex), right.slice(rightIndex));
}
```

Merge sort is an example of O(n log n) complexity. It divides the array into smaller parts, sorts them, and then merges them back together.

### Quadratic Time Complexity (O(n^2)):

```ts
// Example of O(n^2) complexity (Bubble Sort)
function bubbleSort(arr: number[]): number[] {
    const n = arr.length;
    for (let i = 0; i < n - 1; i++) {
        for (let j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                const temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
    return arr;
}
```

Bubble sort is an example of O(n^2) complexity. It repeatedly compares and swaps adjacent elements until the entire array is sorted.

### Summary

Big O notation is a useful tool for comparing and analyzing the efficiency of different algorithms and for understanding how an algorithm's performance scales with input size. It helps developers make informed choices about which algorithm to use for a specific problem and to optimize code for better performance.