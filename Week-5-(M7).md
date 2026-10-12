This week marks the start of the Mutation 3: tear-down, codebase hardening, and overall Markdown paperwork of the project. The overall goal for this week is wrapping up the project through it's final round of decision making. Here are some general points to emphasize on what a completion of this week should include:

- A specified loop invariant found by walking through a seven-node right spine rotation tear-down in several different trees.
- The const wrinkle in rb_foreach is addressed
- rb_delete has it's nicer recursion technique taken away
- The rb_delete/rb_foreach test is created (>= 10^6 nodes) destroying under a 64 KB stack w/ zero leaks or recursion
- All paperwork, PROMPTLOG + DEVLOG + REFLECTION, completed

### The Right-Spine Rotation
<img width="643" height="235" alt="image" src="https://github.com/user-attachments/assets/e912f0d5-cb2e-4f8b-96d0-b3cd0585b3fc" />

### Evening 7:
The tear-down. Reread Mutation 3 twice. It tells you in so many words, that its loop invariant is a walkthrough question. Run the paper drill from Section 4 before you prompt. Plan mode: choose right-spine rotation or pointer reversal and write down why in one sentence into the DEVLOG. Implement and then test the spec's test case: a million nodes, torn down inside a pthread with a 64KB stack, no crash, zero leaks, and the big case behind a flag so make memcheck still finishes inside a coffee break. Follow spec's guidance especially with this one.

### Evening 8:
The hostile reviewer. The traversal under the same O(1) constraints, plus the restoration test: keys in order before, rb_foreach, keys in order after, assert they agree. Decide and document what your contract says about a callback that reaches back into the tree. Then the spec's Step 7: /clear into a fresh context and run the adversarial review hunting for; use-after-frees, off-by-one in slab carving, alignment bugs with intrusive free list pointers, paths where pool_destroy is called with live objects, etc etc. One real and false positive go into PROMPTLOG with reasoning.

### Evening 9:
Finish annotating PROMPTLOG.md (6-10 episodes; your DEVLOG makes this transcription, not archaeology) and check the required four are present:
- The plan you revised
- The diff you rejected
- The debugging loop with real tool output
- The review finding you triaged

Then write REFLECTION.md by utilizing DEVLOG and what the spec asks for: 
- the slab comparison with kmem_cache
- pool_stats definitions
- slab_header and alignment decisions 
- poisoning rationale
- where the agent was most and least reliable
- 1 bug Claude introduced that you caught 

Lastly, copy out the full .jsonl transcripts as-is, check git log contains well over 10 commits and submit the zip file.



