**Insertion sort** is a simple sorting algorithm that builds the final sorted array one item at a time. It is an in-place sorting algorithm, which means it doesn't require additional memory to sort the elements, and it is particularly useful for small datasets or when you know the data is almost sorted.

![insertion-sort-step-by-step](https://github.com/SerhiyGuivan/study/assets/15158417/073a3b40-2c2b-4ad9-bb58-58dd32946e19)

In TypeScript, you can implement insertion sort like this:

```ts
function insertionSort(arr: number[]): number[] {
  const n: number = arr.length;

  for (let i: number = 1; i < n; i++) {
    // Store the current element to be compared
    const currentElement: number = arr[i];

    // Start comparing with the previous element
    let j: number = i - 1;

    // Move elements of arr[0..i-1] that are greater than currentElement
    // one position ahead of their current position
    while (j >= 0 && arr[j] > currentElement) {
      arr[j + 1] = arr[j];
      j--;
    }

    // Place the current element at its correct position
    arr[j + 1] = currentElement;
  }

  return arr;
}

// Example usage:
const unsortedArray: number[] = [12, 11, 13, 5, 6];
const sortedArray: number[] = insertionSort(unsortedArray);
console.log(sortedArray); // Output: [5, 6, 11, 12, 13]
```
Here's how the algorithm works:

1. Start with the second element (index 1) of the array and store it in the variable **currentElement**.
1. Compare **currentElement **with the elements before it (elements at indices **i-1**, **i-2**, etc.).
1. If an element is greater than **currentElement**, move that element one position to the right to make space for currentElement.
1. Repeat step 3 until you find an element that is smaller than or equal to **currentElement**, or you reach the beginning of the array.
1. Insert **currentElement **into the correct position in the sorted part of the array.
1. Repeat the process for the remaining unsorted elements until the entire array is sorted.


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

Insertion Sort is good for:
* Small arrays
* Any size, almost sorted arrays
* Sorting data in real-time

Insertion Sort is bad for:
* Larger arrays that aren’t *“almost sorted”*
