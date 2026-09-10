# Week 2 (M2 + M3)
As stated per the assignment, week two... 



- rb_delete (with the full deletion-fixup cases; including the possible edge case), table-driven tests must be written as well under test_rbtree.c to cover:
       1. A red leaf
       2. A black leaf with a red sibling
       3. A node with two children
       4. And a deletion of the root

Testing bar (included in design): The fuzzer (tests/fuzz.c) performs >= 10^5 random insert/find/delete operations against a reference model (a sorted array or a simple linked list is fine), calling rb_validate at least every 100 operations, under both 'asan' and 'memcheck' checks. 

### Evening 4:
Deletion, tests leading, and first real argument. Reread deletion walkthrough in the spec twice. Deletion is where both students and agents go subtly wrong; the spec says so, more than once with pictures. Steal the spec step 4 prompt for planning. In plan mode, argue with the plan and ask:

* What happens when the node has two children and its successor is its own right child.
* Ask exactly where the key copy and the value get freed on every path, overwrite included.
* Ask about slices (below)

Implement in slices; the two-children reduction, then the one-child splice, committing at each green rung