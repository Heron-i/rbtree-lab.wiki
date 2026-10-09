This week is where we complete the second mutation; the pool. Mutation 2 is where we change the allocator's granularity, instead of obtaining one node from the system for every node the tree needs, you obtain a large block to support dozens of future `pool_alloc()` calls. Three decisions are left for us here:

- Alignment: A slot must be aligned strictly enough for the object you are going to put in it, and also for the free-list pointer you are going to put in it when that object dies. Say out loud what alignment you are guaranteeing and how the slot stride enforces it.

- Where the slab header lives. In-band, at the front of the slab, costs you slots and makes "which slab is this object in?" answerable by masking. Out-of-band, in a separate small allocation, keep the arithmetic clean and adds a second allocation that can fail. Either is defensible. Pick one and explain.

- What `pool_stats` counts. Define `free_objs` as the number of objects `pool_alloc` could hand out without calling `rb_malloc` again: slots on the free list, plus any slots in an existing slab you have not carved yet.

### Figure 4: The pool, in one picture.
<img width="668" height="191" alt="image" src="https://github.com/user-attachments/assets/f0f93291-706e-43d4-b2d2-c122b71a825f" />

### Evening 4: 
Geometry before code. Reread Mutation 2. Plan mode, and bring the sharp questions to the planning table yourself rather than waiting for the agent to raise them: 
- where does the intrusive free-list pointer live inside a dead object?
- what guarantees its alignment?
- In-band header or out-of-band?
- What does each cost in failure paths?
- What exactly does free_objs count?
- How does pool_destroy free slabs while objects are live?

Settle all of it, write the three decisions into your devlog with reasons, and then implement only the geometry: one function that computes stride, slots, and offsets, with a unit test that checks the arithmetic directly. Commit.

### Evening 5:
Carving, the free list, and poisoning. pool_create, pool_alloc, pool_free, pool_stats, pool_destroy, in slices, tested through the pool's own API before the tree ever sees it. Add the debug poisoning and decide, in a comment, who owns the first bytes of a dead object. Assert the live + free_objs invariant after every scenario. Commit at each green rung.

### Evening 6:
The moment of truth. rb_create_pooled, and then the thing the spec builds toward: rerun the entire Assignment 1 + Mutation 1 battery on the pooled build, sweep included, because slab allocation can fail too and rb_create_pooled now has its own unwind path. Expect the sweep to find something here; that is what it is for. When it is green, commit, and notice the quiet satisfaction of the thing the spec promised: the tree never noticed. 