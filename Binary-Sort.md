**Binary Search** is defined as a *searching algorithm* used in a sorted array by **repeatedly dividing the search interval in half**. The idea of binary search is to use the information that the array is sorted and reduce the time complexity to O(log N).

![binary-step-by-step](https://github.com/SerhiyGuivan/study/assets/15158417/f0b50ca3-410b-4376-963d-c0eabbc28234)

Here's a TypeScript implementation of the binary search algorithm:

```ts
function binarySearch(arr: number[], target: number): number | null {
  let left = 0;
  let right = arr.length - 1;

  while (left <= right) {
    const mid = Math.floor((left + right) / 2);

    if (arr[mid] === target) {
      return mid; // Element found, return its index
    } else if (arr[mid] < target) {
      left = mid + 1; // Target is in the right half
    } else {
      right = mid - 1; // Target is in the left half
    }
  }

  return null; // Element not found
}

// Example usage:
const sortedArray = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const targetElement = 5;
const result = binarySearch(sortedArray, targetElement);

if (result !== null) {
  console.log(`Element ${targetElement} found at index ${result}`);
} else {
  console.log(`Element ${targetElement} not found in the array`);
}
```
In this TypeScript implementation:

1. We start with defining a function **binarySearch** that takes an array (**arr**) and a target element (**target**) as input.

1. We initialize two pointers, **left** and **right**, which represent the current search space within the array.

1. We enter a **while** loop that continues as long as **left** is less than or equal to **right**, indicating that there is still a search space to explore.

1. In each iteration of the loop, we calculate the middle index **mid** of the current search space.

1. We compare the element at the **mid** index with the target element. If they are equal, we return the index mid as the position of the target element in the array.

1. If the element at **mid** is less than the target, we update left to **mid + 1** to search in the right half of the current search space.

1. If the element at **mid** is greater than the target, we update **right** to **mid - 1** to search in the left half of the current search space.

1. If the loop exits without finding the target element, we return **null** to indicate that the element is not present in the array.


### Conditions

* The data structure must be sorted.

### Performance summary

| Title                         | Value     |
|-------------------------------|-----------|
| **Time complexity (best)**    | O(1)      |
| **Time complexity (average)** | O(log(n)) | 
| **Time complexity (worst)**   | O(log(n)) | 
| **Space complexity (worst)**  | O(1)      |

**Binary Search** has much better time complexity than *Linear Search*, which has a Big O(n) – linear time.
