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
