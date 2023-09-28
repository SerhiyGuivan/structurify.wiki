**Bubble Sort** is a straighthood, easy to understand *sorting algorithm*. It works by looping through an array and comparing neighbouring elements, then swapping them if they are in the wrong order. In this fashion, the largest number *“bubbles”* to the top. This is repeated until the array is sorted.

![bubble-step-by-step](https://github.com/SerhiyGuivan/study/assets/15158417/341e7a07-68eb-4cf2-9bc9-e8f2cb29a038)

### Non-Optimized Bubble Sort:

The non-optimized bubble sort algorithm works by repeatedly iterating through the array and comparing adjacent elements. If they are out of order, it swaps them. This process continues until no more swaps are needed.

Here are the steps:

1. Start with an unsorted array.
1. Initialize a variable n with the length of the array.
1. Perform the following steps for n-1 passes:
   1. For each pass, iterate through the array from the beginning to the end.
   1. Compare adjacent elements.
   1. If an element is greater than the element immediately to its right, swap them.
1. After each pass, the largest unsorted element will "bubble up" to the end of the array.
1. Repeat steps 3 and 4 until no more swaps are made during a pass.
1. The array is now sorted.
1. Here is the TypeScript code for the non-optimized version:

```ts
function bubbleSortNonOptimized(arr: number[]): number[] {
  const n = arr.length;

  for (let i = 0; i < n - 1; i++) {
    for (let j = 0; j < n - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        // Swap elements
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }

  return arr;
}
```
### Optimized Bubble Sort:

The optimized bubble sort algorithm is similar to the non-optimized version, but it includes a check after each pass to determine if any swaps were made. If no swaps were made during a pass, it means the array is already sorted, and the algorithm terminates early.

Here are the steps:

1. Start with an unsorted array.
1. Initialize a variable n with the length of the array.
1. Initialize a boolean variable swapped to true.
1. Perform the following steps while swapped is true:
   1. Set swapped to false.
   1. For each pass, iterate through the array from the beginning to the end.
   1. Compare adjacent elements.
   1. If an element is greater than the element immediately to its right, swap them and set swapped to true.
1. After each pass, the largest unsorted element will "bubble up" to the end of the array.
1. Repeat steps 4 and 5 until no more swaps are made during a pass.
1. The array is now sorted.

Here is the TypeScript code for the optimized version:

```ts
function bubbleSortOptimized(arr: number[]): number[] {
  const n = arr.length;
  let swapped: boolean;

  do {
    swapped = false;
    for (let i = 0; i < n - 1; i++) {
      if (arr[i] > arr[i + 1]) {
        // Swap elements
        [arr[i], arr[i + 1]] = [arr[i + 1], arr[i]];
        swapped = true;
      }
    }
  } while (swapped);

  return arr;
}
```

### Performance summary

| Title                         | Value      |
|-------------------------------|------------|
| **Time complexity (best)**    | O(n)       |
| **Time complexity (average)** | O(n^2)     | 
| **Time complexity (worst)**   | O(n^2)     | 
| **Space complexity (worst)**  | O(1)       |
| **In-place/out-of-place?**    | In-place   |   
| **Stability?**                | Stable     | 
| **Comparison Sort?**          | Comparison |

In summary, bubble sort is a straightforward but inefficient sorting algorithm that is useful primarily for educational purposes or for sorting small lists where its simplicity might outweigh its performance drawbacks. For practical applications, it is generally better to use more efficient sorting algorithms.