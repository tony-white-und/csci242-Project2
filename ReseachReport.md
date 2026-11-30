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

Heaps can be used for a variety of purposes. For instance, Priority Queues commonly use Heaps as their underlying data structure due to the $O(logn)$ time complexity for both insertion/pop opertations and a $O(1)$ time complexity for min/max lookup (dependent on Min-heap or Max-heap property).   Additionally, the HeapSort algorithm uses a Binary Heap data structure which allows it to accomplish the **in-place** sorting of an array.
## Many Types of Heaps
While this report focuses on the Binary Heap data structure in detail, it's worth mentioning that there many other types of Heaps which are commonly used for various applications.

| Name            | Description                                                                                                                                                     |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $n$-ary Heap    | Similar to a Binary Heap, except it increases the number of children of each parent to $n$ intead of just 2.  A Binary Heap can be described as a $2$-ary Heap. |
| Fibbonacci Heap | Maintains a circular linked list of Heap trees and delays restructing those Heap Trees until min/max extraction.                                                |
| Pairing Heap    | Similar to Fibbonacci Heap, except the Heap trees are stored as subtrees under one single Binary Tree.                                                          |
## Real World Examples

An intresting case study into the use of Heap data structures in industry practice is looking at the various implementations of the OSPF (Open Shortest Path First) routing protocol.  While a Heap data structure is not a requirement of the protocol's algorithm (Dijkstra's algorithm), there is a requirement for a **Priority Queue** Abstract Data Type (ADT), which makes using a Heap one of the preferred choices to use for this ADT.  Interestingly, due to the nature of OSPF's frequent cost updates and infrequent node departures, there is a wide variety of data structures employed across the various vendor implementations of the protocol in terms of which is used for the Priority Queue.  For example:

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
The Binary Heap can be converted to an Array 

| 0   | 1   | 2   | 3   | 4   | 5   |
| --- | --- | --- | --- | --- | --- |
| 2   | 5   | 6   | 10  | 8   | 14  |

### Maintaining the Heap Properties
The key to maintaining a Binary Heap data structure is the $\text{heapify}$ algorithm. This algorithm can be implemented either iteratively or recursivey, However, the HeapSort algorithim traditionally uses recursion. 

The purpose of the $\text{heapify}$ algorithm is to restore the Binary Heap properties to the Array after any modification of the data (e..g. an add or delete operation).

Iterative version:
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
Recursive version:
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
    \STATE $\text{top} = A$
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
### Binary Heap Peek Operation
Requesting the top-level element from a Binary Heap will always be worst case time-complecity of $O(1)$.  Of course, this depends on if using a Min-heap or a Max-heap property.  For instance, in teh case of a Min-heap Binary Heap, returning the value of the first element of the array, is all that's is required to return the minimum value in the heap.  This property of a Binary Heap makes it a great choice when choosing a data type for a Prioirity Queue Abstract Data Type.




## Conclusion

