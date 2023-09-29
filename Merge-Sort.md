**Merge sort** is a popular and efficient sorting algorithm that uses a _divide-and-conquer_ approach to sort an array or list of elements. It works by dividing the input array into smaller subarrays, sorting those subarrays, and then merging them back together in a sorted order. Merge sort is known for its stable and consistent performance, making it a good choice for sorting large data sets.

<img src="https://github.com/SerhiyGuivan/study/assets/15158417/ccd6e71a-79b8-433a-bfa1-5e5bd5e54dcd)" width="600px" />

Here's a TypeScript implementation of Merge Sort:

```ts
function mergeSort(arr: number[]): number[] {
  if (arr.length <= 1) {
    return arr; // Base case: an array with 0 or 1 element is already sorted
  }

  // Split the array into two halves
  const middle = Math.floor(arr.length / 2);
  const leftHalf = arr.slice(0, middle);
  const rightHalf = arr.slice(middle);

  // Recursively sort each half
  const leftSorted = mergeSort(leftHalf);
  const rightSorted = mergeSort(rightHalf);

  // Merge the sorted halves
  return merge(leftSorted, rightSorted);
}

function merge(left: number[], right: number[]): number[] {
  let result: number[] = [];
  let leftIndex: number = 0;
  let rightIndex: number = 0;

  // Compare elements from both arrays and add the smaller element to the result
  while (leftIndex < left.length && rightIndex < right.length) {
    if (left[leftIndex] < right[rightIndex]) {
      result.push(left[leftIndex]);
      leftIndex++;
    } else {
      result.push(right[rightIndex]);
      rightIndex++;
    }
  }

  // Add any remaining elements from both left and right arrays (if any)
  return result.concat(left.slice(leftIndex), right.slice(rightIndex));
}

// Example usage:
const unsortedArray: number[] = [64, 34, 25, 12, 22, 11, 90];
const sortedArray: number[] = mergeSort(unsortedArray);
console.log(sortedArray); // Output: [11, 12, 22, 25, 34, 64, 90]
```

**Step 1: Divide**

1.1. Given an unsorted array, the first step is to divide it into two halves. We find the middle point of the array.

1.2. Divide the array into two subarrays: the left subarray and the right subarray. The left subarray contains the elements from the beginning of the array to the middle, and the right subarray contains the elements from the middle to the end.

**Step 2: Recursively Sort**

2.1. Recursively apply the merge sort algorithm to each of the two subarrays. This means that we'll perform steps 1 and 2 on both the left and right subarrays until we reach subarrays of size 0 or 1. At that point, they are considered sorted because a single element is always sorted.

**Step 3: Merge**

3.1. After the recursive sorting, we have two sorted subarrays: the leftSorted and rightSorted subarrays.

3.2. We now need to merge these two sorted subarrays into a single sorted array. To do this, we use a separate merge function.

**Step 4: Merge Function**

4.1. The merge function takes two sorted arrays, leftSorted and rightSorted, as input.

4.2. Initialize three variables: result (an empty array to store the merged result), leftIndex (an index to track the current element being considered in the leftSorted array), and rightIndex (an index for the rightSorted array).

4.3. Compare the elements at leftSorted[leftIndex] and rightSorted[rightIndex].

4.4. Append the smaller of the two elements to the result array and increment the corresponding index (either leftIndex or rightIndex) to move to the next element in that subarray.

4.5. Repeat step 4.3 and 4.4 until you've gone through all the elements in both subarrays.

4.6. After exiting the loop, if there are any remaining elements in either the leftSorted or rightSorted subarrays, append them to the result array.

4.7. Return the result array, which is now a merged and sorted array containing all elements from both input arrays.

**Step 5: Return the Sorted Array**

5.1. The mergeSort function eventually returns the merged and sorted array obtained in step 3.2.

**Step 6: Complete**

6.1. The entire process is repeated recursively until we reach the base case of subarrays with one or zero elements, which are already considered sorted.

### Performance summary

| Title                         | Value        |
|-------------------------------|--------------|
| **Time complexity (best)**    | O(nlog(n))   |
| **Time complexity (average)** | O(nlog(n))   | 
| **Time complexity (worst)**   | O(nlog(n))   | 
| **Space complexity (worst)**  | O(n)         |
| **In-place/out-of-place?**    | Out-of-place |   
| **Stability?**                | Stable       | 
| **Comparison Sort?**          | Comparison   |

In summary, Merge sort's O(n log n) time complexity, stability, and consistent performance make it a strong choice for many sorting tasks, especially when dealing with large datasets or when maintaining the original order of equivalent elements is crucial. However, it does require additional memory for temporary storage, which may be a consideration in memory-constrained environments.
