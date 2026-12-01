# Heap Data Structure
CSCI242 Fall 2026
author: Tony White
date: 2026-12-11
## Introduction
The Heap data structure is a specific type of Binary Tree that conforms to one basic property: all children node values must be either less than (or greater than) their parent node value.   When all children values are less that their parent values, the structure is known as a **Max-heap**.  When the inverse is true, it is known as a **Min-heap**.

A Binary Heap data structure is a specific type of Heap which must conform to two additional constraints:
1. *Fixed Child Count* - each parent node will have **exactly two children**.
2. *Completeness* 
    1. All levels of the tree must be filled (except potentially the final level).
    2. Nodes on the final level will be filled from left-to-right, with no gaps.
    
These constraints allow the Binary Heap to be represented/stored as an Array.

Heaps can be used for a variety of purposes. Priority Queues for instance, commonly use Heaps as their underlying data structure due to the $O(logn)$ time complexity for both insertion/pop opertations and a $O(1)$ time complexity for the top-level lookup operation.   Additionally, the HeapSort sorting algorithm uses a Binary Heap data structure to accomplish the **in-place** sorting of an exiting array.
## Many Types of Heaps
While this report focuses primarily on the Binary Heap data structure, it's worth mentioning that there many other types of Heaps which are commonly used for various applications.   The following table lists a few examples, but is not a complete list of all Heap types.

| Name            | Description                                                                                                                                                            |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $n$-ary Heap    | Similar to a Binary Heap, except it increases the number of children of each parent to $n$ intead of just 2.  A Binary Heap can be described as a $2\text{-ary Heap}$. |
| Fibbonacci Heap | Maintains a circular linked list of Heap trees and delays restructing those Heap Trees until min/max extraction.                                                       |
| Pairing Heap    | Similar to Fibbonacci Heap, except the Heap trees are stored as subtrees under one single Binary Tree.                                                                 |
## Real World Examples

An intresting case study into the use of Heap data structures in industry practice is looking at the various implementations of the OSPF (Open Shortest Path First) routing protocol.  While a Heap data structure is not a requirement of the protocol's algorithm (Dijkstra's algorithm), there is a requirement for a **Priority Queue** Abstract Data Type (ADT), which makes using a Heap one of the preferred choices to use for this ADT.  

Interestingly, different developers have chosen a variety of Heap data structures to solve the same problem for the same algorithm:

| Vendor/Project | Default OSPF Prioirty Queue Data Structure |
| -------------- | ------------------------------------------ |
| Cisco          | $4$-ary Heap                               |
| HPE/Juniper    | Binary Heap                                |
| BIRD           | Fibonacci Heap                             |
| FRRouting      | Binary Heap                                |

## Binary Heap in Detail
As mentioned earlier, the constraints placed on a Binary Heap make the data stored within the data structure easily represented by an array.  Considering the following Binary Heap (Min-heap),
```mermaid
flowchart TD
1(2) --> 2 & 3
2(5)
3(6)
2 --> 4 & 5
3 --> 6
4(10)
5(8)
6(14)
```
The Binary Heap can easily be converted to an Array as follows:

| 0   | 1   | 2   | 3   | 4   | 5   |
| --- | --- | --- | --- | --- | --- |
| 2   | 5   | 6   | 10  | 8   | 14  |

### Maintaining the Heap Properties
The key to maintaining a Binary Heap data structure is the $\text{heapify}$ algorithm. This algorithm can be implemented either iteratively or recursivey, However, the HeapSort algorithim traditionally uses recursion. 

The purpose of the $\text{heapify}$ algorithm is to restore the Binary Heap properties to the Array after any modification of the data (e..g. an add or delete operation).  

The $\text{heapify}$ algorithm is also used by the HeapSort algorithm to rearrange the elements of an exiting unsorted array into a Binary Heap which I'll cover later.
##### Iterative heapify
<u>heapifiy Algorithm (iterative Min-heap)</u>
1. **Sift up while smaller than the parent** Repeat while i > 0 and A[i] is smaller than its parent index $((i - 1) // 2)$:
    1. Swap A[i] with its A[parent].
    2. Update i to the parent index.
2. **Sift down while larger than a child** Repeat while node i has at least a left child (2i + 1 < n):
    1. Set smallest = i, left = 2i + 1, and right = 2i + 2.
    2. If A[left] < A[smallest], update smallest = left.
    3. If right < n and A[right] < A[smallest], update smallest = right.
    4. If smallest ≠ i then swap A[i] with A[smallest]) and update i = smallest.
    5. Otherwise, stop the loop because the Binary Heap property is restored.

```pseudo
\begin{algorithm}
\caption{heapify (iterative Min-heap)}
\begin{algorithmic}
\PROCEDURE{heapify}{$A, i, n$}
    \WHILE{$i > 0$ \AND $A[i] < A[\lfloor (i - 1) / 2 \rfloor]$}
        \STATE $\text{parent} \leftarrow \lfloor (i - 1) / 2 \rfloor$
        \STATE swap $A[i]$ with $A[\text{parent}]$
        \STATE $i \leftarrow \text{parent}$
    \ENDWHILE
    \WHILE{$2i + 1 < n$}
        \STATE $\text{left} \leftarrow 2i + 1$
        \STATE $\text{right} \leftarrow 2i + 2$
        \STATE $\text{smallest} \leftarrow i$
        \IF{$A[\text{left}] < A[\text{smallest}]$}
            \STATE $\text{smallest} \leftarrow \text{left}$
        \ENDIF
        \IF{$\text{right} < n$ \AND $A[\text{right}] < A[\text{smallest}]$}
            \STATE $\text{smallest} \leftarrow \text{right}$
        \ENDIF
        \IF{$\text{smallest} \neq i$}
            \STATE swap $A[i]$ with $A[\text{smallest}]$
            \STATE $i \leftarrow \text{smallest}$
        \ELSE
            \BREAK
        \ENDIF
    \ENDWHILE
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}
```
#### Recursive heapify
<u>heapifiy Algorithm (recursive Min-heap)</u>
1. **Check child against the parent
    1. If child is less than parent, swap value with its parent.
    2. Recursively call heapify on the parent index (and stop here).
2. **Find the smallest among node i and its children** Set smallest = i, and compute the left index (2i + 1) and right index (2i + 2).
3. **Compare with the left child** If the left child exists and left child value is less than A[smallest], update smallest = left index.
4. **Compare with the right child** If the right child exists and right child value < A[smallest], update smallest = right index.
5. **Swap and recurse downward (if needed)** If smallest is not equal to i:
    1. Swap A[i] with A[smallest]\.
    2. Recursively call heapify on the smallest index to continue restoring the Binary Heap property.


```pseudo
\begin{algorithm}
\caption{heapify (recursive Min-heap)}
\begin{algorithmic}
\PROCEDURE{heapify}{$A, i, n$}
    \IF{$i > 0$ \AND $A[i] < A[\lfloor (i - 1) / 2 \rfloor]$}
        \STATE $\text{parent} \leftarrow \lfloor (i - 1) / 2 \rfloor$
        \STATE swap $A[i]$ with $A[\text{parent}]$
        \STATE \CALL{heapify}{$A, \text{parent}, n$}
    \ELSE
        \STATE $\text{left} \leftarrow 2i + 1$
        \STATE $\text{right} \leftarrow 2i + 2$
        \STATE $\text{smallest} \leftarrow i$
        \IF{$\text{left} < n$ \AND $A[\text{left}] < A[\text{smallest}]$}
            \STATE $\text{smallest} \leftarrow \text{left}$
        \ENDIF
        \IF{$\text{right} < n$ \AND $A[\text{right}] < A[\text{smallest}]$}
            \STATE $\text{smallest} \leftarrow \text{right}$
        \ENDIF
        \IF{$\text{smallest} \neq i$}
            \STATE swap $A[i]$ with $A[\text{smallest}]$
            \STATE \CALL{heapify}{$A, \text{smallest}, n$}
        \ENDIF
    \ENDIF
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}

```
### Binary Heap Add Operation
When adding a new item to the Binary Heap, a new element is added to the end of the heap Array and the new value is stored there.  Next, the $\text{heapify}$ algorithm is called to restore the Binary Heap properties to the Array.

```pseudo
\begin{algorithm}
\caption{Binary Heap add}
\begin{algorithmic}
\PROCEDURE{add}{$A, x$}
    \STATE append $x$ to the end of $A$
    \STATE \CALL{heapify}{$A, \text{length}(A) - 1, \text{length}(A)$}
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}
```

Using this algorithm to continue our above example, we will add a new last element to the Binary Heap, then store the new value to that last element.  Next we call $\text{heapifyUp}$ to restore the Binary Heap property:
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
7(4\n<new>)

```
```mermaid
flowchart TD
1(2) --> 2 & 3
2(5)
3(4\n<new>)
2 --> 4 & 5
3 --> 6 & 7
4(10)
5(8)
6(14)
7(6)
```

Steps:

| Step    | 0   | 1   | 2     | 3   | 4   | 5   | 6     | Operation                                    |
| ------- | --- | --- | ----- | --- | --- | --- | ----- | -------------------------------------------- |
| *step0* | 2   | 5   | 6     | 10  | 8   | 14  | NULL  | add element to array                         |
| *step1* | 2   | 5   | 6     | 10  | 8   | 14  | **4** | store new value to the last element of array |
| *step2* | 2   | 5   | **4** | 10  | 8   | 8   | **6** | heapify                                      |

### Binary Heap Pop Operation
Popping the top-level element from the Binary Heap follows the following Algorithm <u>Binary Heap pop</u>:

1. If there are no items in the heap return a sentinel value `null`
2. Save a copy of the current top-level element so that it can be returned later.
3. Move the LAST element in the Binary Heap to the FIRST index.
4. Call  $\text{heapify}$ which will restore the Binary Heap property to the Array. 
5. Return the copy of the top-level element value.

```pseudo
\begin{algorithm}
\caption{Binary Heap pop}
\begin{algorithmic}
\PROCEDURE{pop}{$A$}
    \IF{$\text{length}(A) == 0$}
        \RETURN $\text{null}$
    \ENDIF
    \STATE $\text{top} = A[0]$
    \STATE $A \leftarrow A[\text{length}(A) - 1]$
    \STATE remove the last element from $A$
    \IF{$\text{length}(A) > 0$}
        \STATE \CALL{heapify}{$A, 0, \text{length}(A)$}
    \ENDIF
    \RETURN $\text{top}$
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}
```
Continuing the above example with the Binary Heap staring as:
```mermaid
flowchart TD
1(2) --> 2 & 3
2(5)
3(4)
2 --> 4 & 5
3 --> 6 & 7
4(10)
5(8)
6(14)
7(6)
```
Last element moved to first element:
```mermaid
flowchart TD
1(6) --> 2 & 3
2(5)
3(4)
2 --> 4 & 5
3 --> 6 & 7
4(10)
5(8)
6(14)
7(<removed>)
top(2<top>)
```
heapify() is called which swaps values 4 and 6
```mermaid
flowchart TD
1(4) --> 2 & 3
2(5)
3(6)
2 --> 4 & 5
3 --> 6 & 7
4(10)
5(8)
6(14)
top(2<top>)
```
### Binary Heap Peek Operation
Requesting the top-level element from a Binary Heap will always have a worst case time-complecity of $O(1)$.  Of course, this depends on if using a Min-heap or a Max-heap property.  For instance, in the case of a Min-heap Binary Heap, returning the value of the first element of the array, is all that's is required to return the minimum value in the heap.  This property of a Binary Heap makes it an excellent choice when picking a data type for a Priority Queue since the peek operation is often used much more often that add/delete operations. 
```pseudo
\begin{algorithm}
\caption{peek}
\begin{algorithmic}
\PROCEDURE{peek}{$A$}
    \IF{$\text{length}(A) == 0$}
        \RETURN $\text{null}$
    \ENDIF
    \RETURN $A[0]$
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}
```

## HeapSort Algorithm

Building off of the Binary Heap Algorithms discussed above, HeapSort uses the same $\text{heapify}$ algorithm to sort an Array in-place.  Given an an unsorted array, we can simply call $\text{heapify}$ on each node that has children.

<u>buildHeap</u>
1. Find the index of the last non-leaf node: `start = floor(length(A) / 2) - 1`.
2. Loop `i` backward from `start` down to `0`:
    1. Call `heapify(A, i, length(A))`.
```pseudo
\begin{algorithm}
\caption{buildHeap}
\begin{algorithmic}
\PROCEDURE{buildHeap}{$A$}
    \STATE $n \leftarrow \text{length}(A)$
    \FOR{$i \leftarrow n // 2 - 1$ \DOWNTO $0$}
        \STATE \CALL{heapify}{$A, i, n$}
    \ENDFOR
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}
```

Once the Binary Heap properties have been built with with $\text{buildHeap}$ we can now use $\text{heapify}$ to sort the array by looping through the elements from the last to the first and repeatedly swapping that item with the first and calling $\text{heapify}$ from first to that item.

<u>HeapSort</u>
1. **Call buildHeap on A**
2. **Loop `end` backward from `n - 1` down to `1`**
    1. **Swap the root with the end of the unsorted heap** Swap `A[0]` with `A[end]`
    2. **Restore the heap properties on the remaining elements** Call `heapify(A, 0, end)`
3. **Once `end` reaches `0`, the entire array `A` is sorted in-place**

```pseudo
\begin{algorithm}
\caption{heapSort}
\begin{algorithmic}
\PROCEDURE{heapSort}{$A$}
    \STATE \CALL{buildHeap}{$A$}
    \STATE $n \leftarrow \text{length}(A)$
    \FOR{$\text{end} \leftarrow n - 1$ \DOWNTO $1$}
        \STATE swap $A[0]$ with $A[\text{end}]$
        \STATE \CALL{heapify}{$A, 0, \text{end}$}
    \ENDFOR
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}
```

## Conclusion

