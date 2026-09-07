Welcome to the rbtree-lab wiki! Here is my personal organization strategy collaborating with the suggested day-to-day journal (DEVLOG.md), this Wiki will summarize weekly goals and additionally provide one space to reference the planning phase of each new component.  

## The Goal (MVP)
Something I learned from CS-214 was to identify the minimum viable product, which is to say, identifying the core focus of the project. For this project, I will split the primary goal into sub-goals for each week.

### Overall Goal (MVP-Hw1)
Working red-black tree with full functionality on insertion, deletion, tree/node creation and deletion, and lastly verifiable tests on use-cases and randomized operations (fuzzer).

### Week 2 (M2 + M3)
As stated per the assignment, week two 



- rb_delete (with the full deletion-fixup cases; including the possible edge case), table-driven tests must be written as well under test_rbtree.c to cover:
       1. A red leaf
       2. A black leaf with a red sibling
       3. A node with two children
       4. And a deletion of the root

Testing bar (included in design): The fuzzer (tests/fuzz.c) performs >= 10^5 random insert/find/delete operations against a reference model (a sorted array or a simple linked list is fine), calling rb_validate at least every 100 operations, under both 'asan' and 'memcheck' checks. 