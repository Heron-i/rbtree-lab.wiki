# Week 2 (M2 + M3)
As stated per the assignment, week two... 



- rb_delete (with the full deletion-fixup cases; including the possible edge case), table-driven tests must be written as well under test_rbtree.c to cover:
       1. A red leaf
       2. A black leaf with a red sibling
       3. A node with two children
       4. And a deletion of the root

Testing bar (included in design): The fuzzer (tests/fuzz.c) performs >= 10^5 random insert/find/delete operations against a reference model (a sorted array or a simple linked list is fine), calling rb_validate at least every 100 operations, under both 'asan' and 'memcheck' checks. 