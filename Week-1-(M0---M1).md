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

### Evening 1: 
The empty folder, the first session. Make the project directory and make it dedicated
(the spec’s transcript-submission rules assume this, and so does your sanity). In VS Code: open
the folder, git init, add a .gitignore with build/ in it, drop in the frozen header and the
starter Makefile from the appendices, commit. That is commit #1 and you have written no code.
Good.

<rb>Now install Claude Code per the spec’s setup section, open the VS Code integrated terminal,
and run claude. This is your first session, so let it be a gentle one: type /init to have it generate
a starter CLAUDE.md, then edit that file yourself until it contains your project law, using the sample
in the spec’s appendix and the contracts column from your reading notes. Commit it. Then spend
the rest of the evening on the spec’s Step 2: exploration, zero edits. Ask the questions from your
confusions list. Take notes on the answers. Argue with anything that smells off. End the session with /clear.
You have now used plan-free exploration, CLAUDE.md, and context hygiene, on day one, at nearly
zero cost.

### Evening 2: 
Insert and find, tests leading. Reread Part-1 of the spec first (thirty seconds of your
notes, then the real thing). New session. Shift+Tab into plan mode and plan only the first slice:
the node struct, rb_create, rb_insert without fixup, rb_find, rb_validate’s ordering
check, and the comfortable recursive rb_destroy the spec permits this time. 

<rb>The parent-pointer question gets settled here, out loud, with the reason written into your devlog, because the spec calls
it your first real design decision and “why did you choose this” is a walkthrough question. Argue
with the plan until you could defend it. Approve. Then out of plan mode: tests first, smallest slice,
run make test and make asan, show output, commit at green. 2–3 commits tonight, each one
boring. Boring is the goal.

### Evening 3: 
The rotations, the fixup, and the finish line for M1. Run the predict-then-scroll drill
from Section 5 on both insertion sequences before you prompt anything. Then plan mode, then
slices: rotations first, with the t->root update living inside them, then the fixup loop with its
mirrors. Write the stale-root regression test the same evening you write the rotations; it is a few
lines, and it springs the exact trap the spec spends a full panel warning you about. Finish with
rb_foreach, an early fuzzer running inserts and finds against your reference model, and the full
battery: make test, make asan, make memcheck. When all three pass, commit “M1: insertion
complete, battery green.” And before you close the laptop, make Claude do the thing you will later
do live:

<rb>`State the invariant the insert fixup loop maintains at the top of each iteration, and show why
the climb toward the root must terminate. If you can’t, the code is wrong; say so.`
If the answer does not convince you, the walkthrough version of you, weeks from now, will not
convince anyone either. 

<rb>Last chore: copy this week’s .jsonl transcripts out of ~/.claude/
projects/ into a safe place. The 30-day purge is real (the spec warned you) and “the tool ate my
homework” has never once worked on a grader.