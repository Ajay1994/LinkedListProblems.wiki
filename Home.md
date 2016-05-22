Linked List Important points

1. Reverse by k patches - reverse one portion and call the procedure on remaining and set the head.next to the newly called recursion procedure returned head.
2. Create a copy of arbitrary pointer list copy - insert a node in middle of each node of each node and copy arbitrary links to each node. Then restore the list by removing the middle inserted nodes.
3. Pointer to the next increasing node - Call the merge sort on the arbitrary pointers.
4. Flatten Multi level list - traverse list by using next and if the down pointer is not null append it in the last by keeping track of tail of the list
5. If some re arrangement is needed with O(n) - think of splitting the list in parts and do arrangement. Try reversing other half (Palindrome).
6. Merge Sort good for linked list becoz no extra space need while array need o(n) space.But Quick Sort need pivot relocation and lot of direct memory access - selecting pivot and using linked list, it is quite difficult.
7. Reservoir Sampling - for k patch of random numbers, traverse from k+1 and generate random no between 0-i and if j is generated and j lies in range 0-k, then swap arr[j] = arr[i].
8. Question No - 67,62,69 (GeekForGeek)
9. Deletion at a given location(node to be deleted pointer) - copy next data in ds node and delete next node.
10. Detect start of loop point in list - find any loop node and check from start of the list if the head node lies in the loop by comparing the each element of loop with the current head.
Or,  count the number of nodes in loop and keep one pointer to head and one at k distance 
And move both them together till the point they intersect.



