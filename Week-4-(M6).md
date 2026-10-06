This week is where we complete the second mutation; the pool. Mutation 2 is where we change the allocator's granularity, instead of obtaining one node from the system for every node the tree needs, you obtain a large block to support dozens of future `pool_alloc()` calls. Three decisions are left for us here:

- Alignment: A slot must be aligned strictly enough for the object you are going to put in it, and also for the free-list pointer you are going to put in it when that object dies. Say out loud what alignment you are guaranteeing and how the slot stride enforces it.

- Where the slab header lives. In-band, at the front of the slab, costs you slots and makes "which slab is this object in?" answerable by masking. Out-of-band, in a separate small allocation, keep the arithmetic clean and adds a second allocation that can fail. Either is defensible. Pick one and explain.

- What `pool_stats` counts. Define `free_objs` as the number of objects `pool_alloc` could hand out without calling `rb_malloc` again: slots on the free list, plust any slots in an existing slab you have not carved yet.

### Figure 4: The pool, in one picture.
<img width="668" height="191" alt="image" src="https://github.com/user-attachments/assets/f0f93291-706e-43d4-b2d2-c122b71a825f" />
