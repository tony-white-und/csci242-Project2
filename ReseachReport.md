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

Heaps are used for a variety of purposes.  Priority Queues commonly use Heaps as their underlying data structure due to the $O(logn)$ time complexity for both insertion, and deletion and $O(1)$ time complexity for min/max lookup (depending on Min-heap or Max-heap property).   Additionally, the HeapSort algorithm uses a Binary Heap data structure to accomplish in-place sorting of an array.


## Conclusion

