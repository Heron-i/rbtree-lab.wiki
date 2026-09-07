Welcome to the rbtree-lab wiki! Here is my personal organization strategy collaborating with the suggested day-to-day journal (DEVLOG.md), this Wiki will summarize weekly goals and additionally provide one space to reference the planning phase of each new component.  

## The Goal (MVP)
Something I learned from CS-214 was to identify the minimum viable product, which is to say, identifying the core focus of the project. For this project, I will split the primary goal into sub-goals for each week.

### Overall Goal (MVP-Hw1)
Working red-black tree with full functionality on insertion, deletion, tree/node creation and deletion, and lastly verifiable tests on use-cases and randomized operations (fuzzer).


### Week 1 (M0 + M1)
As stated per the assignment, week one focuses on finishing milestones 0 and 1. Milestone 0 sets up the repository, file structure, and Claude. Milestone 1 focuses on the implementation of a classic red-black tree behind the fixed API (rbtree.h), more specifically it requires the completion of the following operations: 
- rb_create

- rb_insert (with rebalancing)

- rb_find

- rb_size 


- rb_foreach (in-order)

- rb_validate, must check and any subsequent tests must exercise, all invariants:
       1. The root is black
       2. No red node has a red child
       3. Every root-to-NIL path contains the same number 'b' of black nodes (the tree's black-height); so the tree height is O(log n)
       4. In-order traversal yields strictly increasing keys: k1 < k2 < .... < kn under strcmp
       5. rb_size matches the actual node count 'n'

- rb_destroy, must free every node together with its key copy and, when a destructor was supplied, every value as well; both verification builds must come back with zero findings across the entire suite, empty tree included, because you tested the empty tree

- rb_malloc + rb_free, recommended addition!

Testing bar (included in design): test_rbtree.c must have all appropriate table-driven tests. Each test asserts rb_validate and rb_size afterward. 


### Week 2 (M2 + M3)
As stated per the assignment, week two 



- rb_delete (with the full deletion-fixup cases; including the possible edge case), table-driven tests must be written as well under test_rbtree.c to cover:
       1. A red leaf
       2. A black leaf with a red sibling
       3. A node with two children
       4. And a deletion of the root

Testing bar (included in design): The fuzzer (tests/fuzz.c) performs >= 10^5 random insert/find/delete operations against a reference model (a sorted array or a simple linked list is fine), calling rb_validate at least every 100 operations, under both 'asan' and 'memcheck' checks. 