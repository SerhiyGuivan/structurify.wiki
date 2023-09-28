**Selection Sort** is a simple sorting algorithm that works by repeatedly selecting the minimum element from an unsorted part of the array and putting it at the beginning. 

![selection-step-by-step](https://github.com/SerhiyGuivan/study/assets/15158417/985905af-b293-4ff4-8c10-95910a4bdc81)

Here's how you can implement Selection Sort in TypeScript:

```ts
function selectionSort(arr: number[]): number[] {
  const n: number = arr.length;

  for (let i = 0; i < n - 1; i++) {
    // Find the minimum element in the unsorted part of the array
    let minIndex: number = i;

    for (let j = i + 1; j < n; j++) {
      if (arr[j] < arr[minIndex]) {
        minIndex = j;
      }
    }

    // Swap the found minimum element with the first element
    const temp: number = arr[i];
    arr[i] = arr[minIndex];
    arr[minIndex] = temp;
  }

  return arr;
}

// Example usage:
const unsortedArray: number[] = [64, 25, 12, 22, 11];
const sortedArray: number[] = selectionSort(unsortedArray);
console.log(sortedArray); // Output: [11, 12, 22, 25, 64]
```

In this TypeScript implementation of Selection Sort:

1. We define a function selectionSort that takes an array of numbers as its parameter.
1. We iterate through the array using two nested loops. The outer loop (i) iterates through the array from the first element to the second-to-last element, and the inner loop (j) iterates from the element after i to the last element.
1. In the inner loop, we find the index of the minimum element in the unsorted part of the array.
1. We swap the minimum element with the element at the current i index in the outer loop, effectively moving the smallest element to its correct position in the sorted part of the array.
1. We repeat this process until the entire array is sorted.
1. Finally, we return the sorted array.

### Performance summary

| Title                         | Value      |
|-------------------------------|------------|
| **Time complexity (best)**    | O(n^2)     |
| **Time complexity (average)** | O(n^2)     | 
| **Time complexity (worst)**   | O(n^2)     | 
| **Space complexity (worst)**  | O(1)       |
| **In-place/out-of-place?**    | In-place   |   
| **Stability?**                | Unstable   | 
| **Comparison Sort?**          | Comparison |

Selection Sort has a time complexity of O(n^2) in the worst-case scenario, which makes it inefficient for large arrays. There are more efficient sorting algorithms like Merge Sort and Quick Sort for larger datasets.