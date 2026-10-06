As stated per assignment-2, week three focuses on finishing milestones 4 and 5. Milestone 4 sets up new frozen header, CLAUDE.md additions, and ensures all of this still returns a full green battery from assignment-1's current codebase. Milestone 5 focuses on the first mutation, fault-injection sweeping, more specifically Milestone 5:

- Ensures all allocation routing in src/rbtree.c through rb_mallc/rb_free wrappers (declared in tests/fault_alloc.h, trivially forwarding to malloc/free in production). 
- The test build interposes a fault-injecting version with this contract:
```c
#include <stddef.h>

/* Allocation wrappers. In production these forward to malloc/free;
* the test build swaps in the fault injector below. ALL allocation
* in src/rbtree.c (and src/pool.c) must go through these. */
void *rb_malloc(size_t n);
void rb_free(void *p);

/* the n-th allocation from now returns NULL */
void fault_alloc_arm(long n);
void fault_alloc_disarm(void);
/* allocations observed so far */
long fault_alloc_total(void);
```

Harness must run the fault sweep: for n = 1,2,3,... re-run a fixed scenario (e.g, insert 200 keys, delete 100, overwrite 50) with the nth allocation failing until a run completes without hitting the fault. Additionally, after every run ensure:

- `rb_validate` must still pass: a failed insert must leave the tree exactly as it was
- `rb_destroy` must free everything; ASan/valgrind must report zero leaks across the entire sweep
- Every API call that hit the failure must have returned its documented error code 

### Evening 1: 
The new header, the seam, and a gentle session. Open the Assignment 1 repository and drop in the new frozen header from Appendix A and diff it against the old copy to see exactly what grew. Amend CLAUDE.md with the seam rule, "any allocation may fail" rule, and the code map. Build and ensure Assignment 1 suite still all green, then commit. Spend rest of the evening starting exploration, working out confusions, and planning.

### Evening 2: 
The sweep harness and the first argument with CLAUDE for Assignment 2. Reread Mutation 1, including the magenta termination guarantee. Fresh session. Plan mode and ensure: every allocation site in `rb_insert`, what unwinds on each failure, the go-to cleanup structure, and the harness design. Argue with this plan and add to PROMPTLOG.md. Then complete:
- Harness first and failing (Step 4 instructs)
- The injector, loop over n, and 'unchanged' helper
- Counting destructor and the insert path

Commit at each interval only when sweep + test suite is green.

### Evening 3: 
The rest of the sweep is done here. Delete and overwrite paths. The overwrite path is sneakier than it looks; the header comments say exactly who owns what, and your Assignment 1 exploration notes already summarize. This is also where you may discover that the honest fix is to delete an allocation rather than to handle its failure, which is a very satisfying diff to write. Full sweep green under all checks, commit.


