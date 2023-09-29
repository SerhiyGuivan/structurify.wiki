**Linear Search** is defined as a sequential *search algorithm* that starts at one end and goes through each element of a list until the desired element is found, otherwise the search continues till the end of the data set.

It is implemented under the hood in the JavaScript built-in methods ```indexOf()```, ```includes()```, ```find()```, and ```findIndex()```.

![linear-step-by-step](https://github.com/SerhiyGuivan/study/assets/15158417/6f8ead42-7bd1-419f-8d41-ca760d01f269)

Here's an example of how to perform a linear search in TypeScript:

```ts
function linearSearch<T>(arr: T[], target: T): number {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i; // Return the index of the target element if found
    }
  }
  return -1; // Return -1 if the target element is not found in the array
}

// Example usage:
const myArray: number[] = [10, 20, 30, 40, 50];
const targetValue: number = 30;

const result = linearSearch(myArray, targetValue);

if (result !== -1) {
  console.log(`Element ${targetValue} found at index ${result}`);
} else {
  console.log(`Element ${targetValue} not found in the array`);
}
```
In this example:

1. We define a generic **linearSearch** function that takes an array **arr** and a **target** element to search for.

1. We iterate through the array using a **for** loop and compare each element with the target element.

1. If we find the target element, we return the index at which it was found. If the target element is not found in the array, we return -1 to indicate that.

1. Finally, we demonstrate how to use the **linearSearch** function with an example array and target element, and we print the result.

### Performance summary

| Title                         | Value  |
|-------------------------------|--------|
| **Time complexity (best)**    | O(1)   |
| **Time complexity (average)** | O(n)   | 
| **Time complexity (worst)**   | O(n)   | 
| **Space complexity (worst)**  | O(1)   |

**Linear search** is the best we can do when searching in unsorted arrays, such as ```[2, 3, 1]```.

Whilst there are searching algorithms that can perform faster, such as *Binary Search*, they can only search through sorted arrays.