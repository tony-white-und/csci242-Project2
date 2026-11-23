# Heap Data Structure
CSCI242 Fall 2026
author: Tony White
date: 2026-12-11
## Introduction
The Heap data structure is a specific type of Binary Tree that conforms to one basic property: all children node values must be either less than (or greater than) their parent node value.   When all children values are less that their parent values, the structure is known as a **Max-heap**.  When the inverse is true, it is known as a **Min-heap**.

A Binary Heap data structure is a specific type of Heap which must conform to two additional constraints:
1. *Fixed Child Count* - each parent node will have exactly two children.
2. *Completeness* 
    1. All levels of the tree must be filled (except potentially the final level).
    2. Nodes on the final level will be filled from left-to-right with no gaps.
These constraints allow the Binary Heap to be represented/stored as an Array.

Heaps are used for a a wide variety of purposes.  Priority Queues commonly use Heaps as their underlying data structure due to the $O(logn)$ time complexity for both insertion/deletion and a $O(1)$ time complexity for min/max lookup (depending on Min-heap or Max-heap property).   Additionally, the HeapSort algorithm uses a Binary Heap data structure which allows it to accomplish in-place sorting of an array.

## Many Other Types of Heaps
While this report focuses on Binary Heap data structure in detail, it's worth mentioning that there many other types of Heaps which are commonly used.

| Name            | Description                                                                                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $n$-ary Heap    | Similar to a Binary Heap, except it increases the number of children of each parent to $n$ instead of just 2.  A Binary Heap can be described as a $2$-ary Heap. |
| Fibbonacci Heap | Maintains a circular linked list of Heap trees and delays restructing those Heaps until min/max extraction.                                                      |
| Pairing Heap    | Similar to Fibbonacci Heap, except the Heap trees are stored as subtrees under one single Binary Tree.                                                           |
## Real World Examples

A good case study for the use of Heap data structures in practice is looking at the various implementations of the OSPF (Open Shortest Path First) routing protocol.  While a Heap data structure is not a requirement of the protocol's algorithm (Dijkstra's algorithm), there is a requirement for a Priority Queue which makes using a Heap one of the preferred choices.  Interestingly, due to the nature of OSPF's frequent cost updates and infrequent node departures, there is a wide variety of data structures employed across the various vendor implementations of the protocol in terms of which is used for the Priority Queue.  For example:

| Vendor/Project | Data Structure |
| -------------- | -------------- |
| Cisco          | $4$-ary Heap   |
| HPE            | Binary Heap    |
| BIRD           | Fibonacci Heap |
| FRRouting      | Binary Heap    |

## Binary Heap in Detail
As mentioned earlier, the constraints placed on a Binary Heap make the data stored within the data structure easily represented by an array.  Considering the following Binary Heap,
```mermaid
flowchart TD
1(2) --> 2 & 3
2(5)
3(6)
2 --> 4 & 5
3 --> 6 & 7
4(10)
5(8)
6(14)
7(NULL)
```
The Binary Heap can be converted to an Array 

| 0   | 1   | 2   | 3   | 4   | 5   | 6    |
| --- | --- | --- | --- | --- | --- | ---- |
| 2   | 5   | 6   | 10  | 8   | 14  | NULL |



## Conclusion

