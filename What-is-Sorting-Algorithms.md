Sorting algorithms are algorithms used to rearrange a collection of items or elements in a specific order. The goal of sorting is to organize the elements in a way that makes it easier to search for specific items or to facilitate other operations that require elements to be in a particular order, such as binary search or displaying data in a human-readable format.

<img src="https://github.com/SerhiyGuivan/study/assets/15158417/7ca89044-98e1-42c4-80a3-344791380bc8" width="600"/>

There are several sorting algorithms that can be implemented in TypeScript, each with its own advantages and disadvantages in terms of time complexity and space complexity. Some of the commonly used sorting algorithms in TypeScript include:

1. **[Bubble Sort](/SerhiyGuivan/study/wiki/Bubble-Sort):** Bubble sort repeatedly steps through the list, compares adjacent elements, and swaps them if they are in the wrong order. This process continues until the list is sorted.

1. **[Selection Sort](/SerhiyGuivan/study/wiki/Selection-Sort):** Selection sort divides the list into two parts: a sorted and an unsorted portion. It repeatedly selects the smallest (or largest) element from the unsorted portion and moves it to the sorted portion.

1. **[Insertion Sort](/SerhiyGuivan/study/wiki/Insertion-Sort):** Insertion sort builds the final sorted array one item at a time. It takes each element from the unsorted portion and inserts it into its correct position within the sorted portion.

1. **[Merge Sort](/SerhiyGuivan/study/wiki/Merge-Sort):** Merge sort is a divide-and-conquer algorithm that divides the list into smaller sublists, sorts those sublists, and then merges them back together to produce a sorted list.

1. **Quick Sort:** Quick sort is also a divide-and-conquer algorithm that selects a "pivot" element from the list and partitions the other elements into two sublists, according to whether they are less than or greater than the pivot. The sublists are then sorted recursively.

1. **Heap Sort:** Heap sort uses a binary heap data structure to arrange the elements. It repeatedly removes the maximum element from the heap and adds it to the sorted list.

1. **Radix Sort:** Radix sort is a non-comparative sorting algorithm that works by processing individual digits of the numbers being sorted. It can be used for sorting integers or strings.

1. **Counting Sort:** Counting sort is a non-comparative integer sorting algorithm that works by determining the number of elements that are less than each element in the input list.

1. **Bucket Sort:** Bucket sort divides the input into a finite number of buckets and then sorts each bucket individually, often using another sorting algorithm or recursion.

Each of these sorting algorithms has its own time and space complexity characteristics, which make them suitable for different scenarios depending on the size and nature of the data to be sorted. The choice of which sorting algorithm to use in TypeScript depends on the specific requirements of your application.