# Week 1 (M0 + M1)

As stated per the assignment, week one focuses on finishing milestones 0 and 1. Milestone 0 sets up the repository, file structure, and Claude. Milestone 1 focuses on the implementation of a classic red-black tree behind the fixed API (rbtree.h), more specifically it requires the completion of the following operations:

    rb_create

    rb_insert (without rebalancing)

    rb_find

    rb_size

    rb_foreach (in-order)

    rb_validate, must check and any subsequent tests must exercise, all invariants: 1. The root is black 2. No red node has a red child 3. Every root-to-NIL path contains the same number 'b' of black nodes (the tree's black-height); so the tree height is O(log n) 4. In-order traversal yields strictly increasing keys: k1 < k2 < .... < kn under strcmp 5. rb_size matches the actual node count 'n'

    rb_destroy, must free every node together with its key copy and, when a destructor was supplied, every value as well; both verification builds must come back with zero findings across the entire suite, empty tree included, because you tested the empty tree

    rb_malloc + rb_free, recommended addition!

Testing bar (included in design): test_rbtree.c must have all appropriate table-driven tests. Each test asserts rb_validate and rb_size afterward.