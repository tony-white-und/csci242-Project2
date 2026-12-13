# Heap Data Structure
course: CSCI242 Fall 2026
author: Tony White
date: 2026-12-11
## Introduction
The Heap data structure is a specific type of Tree data structure (or collection of Trees) that conforms to one basic property: all children node values in the Tree must be either less than (or greater than) their parent node value.   When all children values are less that their parent values, the structure is known as a **Max-heap**.  When the inverse is true, it is known as a **Min-heap**.

A Binary Heap data structure is a specific type of Heap which must conform to two additional constraints:
1. *Fixed Child Count* - each parent node will have **at most two children**.
2. *Completeness* 
    1. All levels of the tree must be filled (except potentially the final level).
    2. Nodes on the final level will be filled from left-to-right, with no gaps.
    
These constraints allow the Binary Heap to be easily represented/stored as an Array.

Heaps can be used for a variety of purposes. For example, the Abstract Data Type (ADT) know as a **Priority Queue** commonly use a Binary Heap as their underlying data structure.  The reason a Binary Heap is a great choice for this ADT is  due to the $O(logn)$ time complexity for push/pop opertations and a $O(1)$ time complexity for the top-level lookup operation.   Additionally, the HeapSort sorting algorithm uses a Binary Heap data structure to accomplish the **in-place** sorting of an exiting array with $O(nlogn)$ time complexity.
## The Many Types of Heaps
While this report focuses primarily on the Binary Heap data structure, it's worth mentioning that there many other types of Heaps which are commonly used for various applications.   The following table lists a few examples of other Heap types, but is not an exhaustive list:

| Name            | Description                                                                                                                                                                       |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $d$-ary Heap    | Similar to a Binary Heap, except it increases the number of children of each parent to $d$ intead of only 2.  A Binary Heap can accurately be described as a $2\text{-ary Heap}$. |
| Fibbonacci Heap | Maintains a collection of Heap Trees (e.g. a circular linked list of Heap Trees) and delays consolidiation of those Heap Trees until the event of a min (or max) extraction.      |
| Pairing Heap    | Similar to Fibbonacci Heap, except the Heap trees are stored as subtrees under one single Tree.                                                                                   |

## Real World Examples

An interesting case study in the use of Heap data structures in industry practice involves examining various implementations of the OSPF (Open Shortest Path First) network routing protocol. While a Heap is not strictly required by the protocol's Shortest Path First (SPF) algorithm (Dijkstra's algorithm[^6]), the algorithm does require a **Priority Queue** Abstract Data Type (ADT). Because the properties of Heaps make them ideal candidates for this ADT, they are a common choice for the underlying data structure.

Interestingly, different developers have chosen a variety of data structures to solve the exact same problem for the SPF algorithm:

| OSPF Project    | OSPF Priority Queue Data Structure |
| --------------- | ---------------------------------- |
| **OpenOSPFd**   | Red-Black Tree[^1]                 |
| **BIRD**        | **Fibonacci Heap**[^2]             |
| **FRRouting**   | **Binary Heap (Min-heap)**[^3]     |
| **Moy's ospfd** | Sorted Doubly Linked List[^4]      |
| **XORP**        | Red-Black Tree[^5]                 |

While leading networking vendors such as Cisco, HPE, Nokia, and Arista keep their proprietary Priority Queue implementations confidential, it is likely that many rely on a variation of a \(d\)-ary Heap. Dedicated networking hardware typically operates under tight memory and CPU constraints while managing large network topologies. Because \(d\)-ary Heaps are array-based—avoiding pointer overhead and improving CPU cache locality—they offer significant performance and memory advantages over pointer-heavy alternatives like Fibonacci Heaps or Red-Black Trees.

## Binary Heap in Detail
As mentioned earlier, the constraints placed on a Binary Heap make the data stored within the data structure ideal for storing in an array.  Considering the following Binary Heap (Min-heap),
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

### Maintaining the Properties of a Binary Heap
The key to maintaining a Binary Heap data structure properties is the $\text{heapify}$ algorithm. This algorithm can be implemented either iteratively or recursively, However, the HeapSort algorithim traditionally uses recursion. 

The purpose of the $\text{heapify}$ algorithm is to restore the Binary Heap properties to the Array after any modification of the data (e..g. an add or delete operation).  Additionally, it can also be used as part of the procedure of building a new Binary Heap out of an unsorted Array.

The $\text{heapify}$ algorithm is used by the HeapSort algorithm to not only rearrange the elements of an exiting unsorted Array into a Binary Heap data structure (initially), it is then used over and over again for the actual sorting operation.
### Binary Heap `heapify` Algorithm
<u>heapifiy Algorithm (iterative Min-heap)</u>
1. **Move up while smaller than the parent** Repeat while i > 0 and A[i] is smaller than its parent index $((i - 1) // 2)$:
    1. Swap A[i] with its A[parent].
    2. Update i to the parent index.
2. **Move down while larger than a child** Repeat while node i has at least a left child (2i + 1 < n):
    1. Set smallest = i, left = 2i + 1, and right = 2i + 2.
    2. If A[left] < A[smallest], update smallest = left.
    3. If right < n and A[right] < A[smallest], update smallest = right.
    4. If smallest ≠ i then swap A[i] with A[smallest]) and update i = smallest.
    5. Otherwise, stop the loop because the Binary Heap property has been restored.

```pseudo
\begin{algorithm}
\caption{heapify (iterative Min-heap)}
\begin{algorithmic}
\PROCEDURE{heapify}{$A, i, n$}
    \WHILE{$i > 0$ \AND $A[i] < A[(i - 1) // 2]$}
        \STATE $\text{parent} \leftarrow (i - 1) // 2$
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

### Binary Heap `push` Algorithm
When adding a new item to the Binary Heap, a new element is added to the end of the heap Array and the new value is stored there.  Next, the $\text{heapify}$ algorithm is called to restore the Binary Heap properties to the Array.

```pseudo
\begin{algorithm}
\caption{Binary Heap push}
\begin{algorithmic}
\PROCEDURE{push}{$A, x$}
    \STATE append $x$ to the end of $A$
    \STATE \CALL{heapify}{$A, \text{length}(A) - 1, \text{length}(A)$}
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}
```

Using this algorithm to continue our above example, we will add a new last element to the Binary Heap, then store the new value to that last element.  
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
7(4 new)
```
Next we call $\text{heapify}$ to restore the Binary Heap property:

```mermaid
flowchart TD
1(2) --> 2 & 3
2(5)
3(4 new)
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
| *step0* | 2   | 5   | 6     | 10  | 8   | 14  | NULL  | add an empty element to the array            |
| *step1* | 2   | 5   | 6     | 10  | 8   | 14  | **4** | store new value to the last element of array |
| *step2* | 2   | 5   | **4** | 10  | 8   | 14  | **6** | heapify                                      |

### Binary Heap `pop` Algorithm
Popping the top-level element from the Binary Heap uses the following Algorithm:
<u>Binary Heap pop</u>:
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
7(removed)
top(top=2)
```
heapify() is called which swaps values 4 and 6 and 2 (top) is returned
```mermaid
flowchart TD
1(4) --> 2 & 3
2(5)
3(6)
2 --> 4 & 5
3 --> 6
4(10)
5(8)
6(14)
top(return 2)
```
### Binary Heap `peek` Algorithm
Requesting the top-level element from a Binary Heap will always have a worst case time-complecity of $O(1)$.  Of course, this depends on if using a Min-heap or a Max-heap property.  For instance, in the case of a Min-heap Binary Heap, returning the value of the first element of the array, is all that's is required to return the minimum value in the heap.  This property of a Binary Heap makes it an excellent choice when picking a data type for a Priority Queue since the peek operation is often used much more often that add/delete operations. 
```pseudo
\begin{algorithm}
\caption{Binary Heap peek}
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
## HeapSort

Building off the Binary Heap Algorithms discussed above, HeapSort uses the same $\text{heapify}$ algorithm to sort an Array in-place.  Given an an unsorted array, we can simply call $\text{heapify}$ on each node that has children to convert the unsorted array into a Binary Heap.
### HeapSort `buildHeap` Algorithm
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

Once the Binary Heap properties have been built with with $\text{buildHeap}$, we can now use $\text{heapify}$ to sort the array by looping through the elements from the last to the first and repeatedly swapping that item with the top-level item and calling $\text{heapify}$ from first to that item.   At each iteration we are essentially reducing the heap size by 1 as we store the lowsest value just past the boundary of the "new" heap.
### HeapSort `heapSort` Algorithm
<u>HeapSort</u>
1. **Call buildHeap on A**
2. **Loop `end` backward from `n - 1` down to `1`**
    1. **Swap the top-level item with end** Swap `A[0]` with `A[end]`
    2. **Restore the heap properties on the remaining elements** Call `heapify(A, 0, end)`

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

Again continuing the above example which already has the Binary Heap Min-heap poperty:
```mermaid
flowchart TD
1(4) --> 2 & 3
2(5)
3(6)
2 --> 4 & 5
3 --> 6
4(10)
5(8)
6(14)
```

Represented as and Array:

| Operation                     |   0    |   1    |   2    |   3   |   4    |   5   |
| :---------------------------- | :----: | :----: | :----: | :---: | :----: | :---: |
| initial state                 |   4    |   5    |   6    |  10   |   8    |  14   |
| 1st swap                      | **14** |   5    |   6    |  10   |   8    | **4** |
| `heapify(A, 0, 5)` *(loop 1)* | **5**  | **14** |   6    |  10   |   8    | ==4== |
| `heapify(A, 0, 5)` *(loop 2)* |   5    | **8**  |   6    |  10   | **14** | ==4== |
| 2nd swap                      | **14** |   8    |   6    |  10   | **5**  | ==4== |
| `heapify(A, 0, 4)`            | **6**  |   8    | **14** |  10   | ==5==  | ==4== |
| 3rd swap                      | **10** |   8    |   14   | **6** | ==5==  | ==4== |
| `heapify(A, 0, 3)`            | **8**  | **10** |   14   | ==6== | ==5==  | ==4== |
| 4th swap                      | **14** |   10   | **8**  | ==6== | ==5==  | ==4== |
| `heapify(A, 0, 2)`            | **10** | **14** | ==8==  | ==6== | ==5==  | ==4== |
| 5th swap                      | **14** | **10** | ==8==  | ==6== | ==5==  | ==4== |
| `heapify(A, 0, 1)`            |   14   | ==10== | ==8==  | ==6== | ==5==  | ==4== |
| final state                   | ==14== | ==10== | ==8==  | ==6== | ==5==  | ==4== |

It may be a bit counter-intuitive that a Min-heap sorts in descending order, but because a min-heap keeps the lowest value at the root (`A[0]`) and we shrink the heap from the back on every iteration, the smallest values end up at the end of the array. If we used a Max-heap instead, we would end up with an ascending-order sorted array.

## Time Complexity

### Binary Heap `heapify` Time Complexity
Since the $\text{heapify}$ algorithm is used by all of the above algorithms (except peek), solving the time-complexity of this algorithm is the key to understanding each of the others.

Understanding the concept of the tree height $h$ of a Binary Heap makes solving time complexity easier to understand.  
Because each level of the Binary Heap is complete and we know each parent node has a max of 2 children, we can express the height with this inequality:
$2^h \le n \le 2^{h + 1}$
This can be rewritten as:
$h \le logn \le h + 1$
Therefore, height can be defined in terms of n with the following formula:
$h = floor(logn)$

Also, when looking at the heapify algorithm, it's important to note that while it does have two loops, they are mutually exclusive.  This is because the element can only be either moved up (first loop) or moved down (second loop), not both.

```c
void heapify(int A[], int i, int n) {          // T(n)
    // moving up
    while (i > 0 && A[i] < A[(i - 1) / 2]) {   // h + 1 (or 1)
        int parent = (i - 1) / 2;              // h
        int temp = A[i];                       // h
        A[i] = A[parent];                      // h
        A[parent] = temp;                      // h
        i = parent;                            // h
    }

    // moving down
    while (2 * i + 1 < n) {                    // h + 1 (or 1)
        int left = 2 * i + 1;                  // h
        int right = 2 * i + 2;                 // h
        int smallest = i;                      // h

        if (A[left] < A[smallest]) {           // h
            smallest = left;                   // h
        }
        if (right < n && A[right] < A[smallest]) { // h
            smallest = right;                  // h
        }

        if (smallest != i) {                   // h
            int temp = A[i];                   // h
            A[i] = A[smallest];                // h
            A[smallest] = temp;                // h
            i = smallest;                      // h
        } else {
            break;                             // 1
        }
    }
}
```

Time function for moving up:
$T(n) = (h + 1) + h + h + h + h + h$
$T(n) = 6h + 1$
Rule 1:
$T(n) = 6h$
Rule 2:
$T(n) = h$
Substitute h:
$T(n) = floor(logn)$

Time function for moving down:
$T(n) = 1 + (h + 1) + h + h + h + h + h + h + h + h + h + h + h + h + h + 1$
$T(n) = 13h + 3$
Rule 1:
$T(n) = 13h$
Rule 2:
$T(n) = h$
Substitute h:
$T(n) = floor(logn)$

This shows heapify has $O(logn)$ time complexity which makes finding the time function for the other algorithms simple.

### Binary Heap `push` Time Complexity

```c
bool push(int A[], int *n, int capacity, int x) {  // T(n)
    if (*n >= capacity) {         // 1
        return false;             // 0
    }

    A[*n] = x;                    // 1
    (*n)++;                       // 1
    heapify(A, *n - 1, *n);       // floor(logn)
    return true;                  // 1
}
```
$T(n) = 1 + 1 + 1 + 0 + floor(logn) + 1$
$T(n)  = floor(logn) + 4$
Rule 1:
$T(n) = floor(logn)$

This shows `push` has $O(logn)$ time complexity 
### Binary Heap `pop` Time Complexity
```c
int pop(int A[], int *n) {        // T(n)
    if (*n <= 0) {                // 1
        return false;             // 1
    }
    int out = A[0];               // 1
    A[0] = A[*n - 1];             // 1
    (*n)--;                       // 1
    if (*n > 0) {                 // 1
        heapify(A, 0, *n);        // floor(logn)
    }
    return out;                   // 1
}
```
$T(n) = 1 + 1 + 1 + 1 + 1 + 1 + floor(logn) + 1$
$T(n) = floor(logn)$
This shows `pop` has $O(logn)$ time complexity.

### Binary Heap `peek` Time Complexity
```c
int peek(int A[], int n) {        // T(n)
    if (n <= 0) {                 // 1
        return false;             // 1
    }
    return A[0];                  // 1
}
```
$T(n) = 3$
Rule 2:
$T(n) = 1$
This shows that `peek` has $O(1)$ time complexity.
### HeapSort `buildHeap` Time Complexity
```c
void buildHeap(int A[], int n) {             // T(n)
    for (int i = n / 2 - 1; i >= 0; i--) {   // (n / 2) + 1
        heapify(A, i, n);                    // (n / 2) * floor(logn)
    }
}
```
$T(n) = (n/2) + 1 + (n/2) * floor(logn)$
$T(n) = nlogn/2 + n/2 + 1$
Rule1:
$T(n) = nlogn/2$
Rule2:
$T(n) = nlogn$
This shows that buildHeap has $O(nlogn)$ time complexity.

### HeapSort `heapSort` Time Complexity

```c
void heapSort(int A[], int n) {              // T(n)
	buildHeap(A)                             // nlogn

    for (int end = n - 1; end > 0; end--) {  // n
        int temp = A[0];                     // n - 1
        A[0] = A[end];                       // n - 1
        A[end] = temp;                       // n - 1
        heapify(A, 0, end);                  // (n - 1) * floor(logn)
    }
}
```
$T(n) = nlogn + n + (n - 1) + (n - 1) + (n  - 1) + (n - 1) * floor(logn)$
$T(n) = nlogn + 4n - 3 + nlogn - logn$
$T(n) = 2nlogn - logn + 4n - 3$
Rule 1:
$T(n) = 2nlogn$
Rule 2:
$T(n) = nlogn$
This shows that heapSort has a $O(nlogn)$ time complexity.
## Conclusion

The Heap data structure and specifically the Binary Heap is a foundational tool in computer science.  This is due to both its structural simplicity and predictable performance. By enforcing the heap property alongside completeness and a maximum of two children per node, a Binary Heap eliminates the memory overhead of explicit node pointers and maps directly into a simpler Array data structure.

Through the heapify operation, which runs in \(O(\log n)\) time proportional to the height of the tree, Binary Heaps have efficient \(O(\log n)\) insertions and extractions alongside O(1) top-level lookups. These guarantees make them an excellent choice when implementing Priority Queues, as seen in real-world network routing protocols like OSPF, as well as the foundation for the in-place \(O(n \log n)\) HeapSort algorithm. While specialized variants such as Fibonacci, Pairing, and d-ary Heaps offer advantageous trade-offs for pointer-heavy or hardware-constrained workloads, the Binary Heap remains one of the most versatile and cache-friendly data structures in software engineering.


[^1]: OpenBSD Project. *OpenOSPFd (`usr.sbin/ospfd/spf.c` and `usr.sbin/ospfd/ospfe.h`)*. Defines `RB_HEAD(cand_tree, vertex)` and `cand_cmp()` using BSD `<sys/tree.h>` macros (available at https://github.com/openbsd/src).

[^2]: BIRD Project. *BIRD Internet Routing Daemon (`lib/fibo.h`, `lib/fibo.c`, and `proto/ospf/rt.c`)*. Implements a Fibonacci heap (`fib_init()`, `fib_insert()`, `fib_delete()`, `fib_get_min()`) for Dijkstra's SPF calculation (available at https://gitlab.nic.cz/labs/bird).

[^3]: FRRouting Project. *FRRouting (`lib/pqueue.h`, `lib/pqueue.c`, and `ospfd/ospf_spf.c`)*. Implements an array-backed binary min-heap (`pqueue_enqueue()`, `pqueue_dequeue()`, `pqueue_update()`) for SPF candidate sorting (available at https://github.com/frrouting/frr). 


[^4]: Moy, J. T. (2000). *OSPF Complete Implementation* (Ch. 3, "Data Structures: Priority Queues"). Addison-Wesley. Companion source code in `src/priq.h`, `src/priq.C`, and `src/spf.C` (archived at https://github.com/ghostonthewire/ospfci).

[^5]: XORP Routing Protocol Suite, `xorp/libproto/spt.hh` (`PriorityQueue` class using `std::set` which is typically a Red Black Tree), [GitHub Repository](https://github.com/greearb/xorp.ct/blob/master/xorp/libproto/spt.hh).

[^6]: Defined for OSPFv2 in J. Moy, *OSPF Version 2*, [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328.html) (1998), based on E. W. Dijkstra, "A note on two problems in connexion with graphs," *Numerische Mathematik*, vol. 1, pp. 269–271 (1959).