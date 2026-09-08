Plan the order of completion for the following list of red-black tree operations. Read src/rbtree.c and include/rbtree.h first.Do not write or edit code yet.

I agree with the recomended order you proposed. Next, I would like you to answer what "rbtree_t is opaque" means in this context. Then, answer  whether or not rb_create must only create valid rb-trees, and if so, what are all the invariants that must be true for the created rb-tree to be valid. Again do not write or edit code yet.

The invariants you listed are sufficient. Ensure you remember that NIL color is black always. The spec also lists two other
  variants which you had essentially covered: In-order traversal yields strictly increasing keys: k1 < k2 < ... < kn under strcmp,
  and rb_size matches the actual node count 'n'. Now plan the table-driven test cases for rb_create. I want: (1) all possible
  test cases to be covered (you can reference the invariants mentioned here for test creation), (2) All test responses must state
  where the error occured, the specific value that caused it (if applicable), and the reason for the error associated, (3) one
  test should be verifying that on successfull creation of a rb-tree that the tree takes ownership of its values

The invariants listed above are sufficient for rb_create, two other invariants the spec also notes that you should remember are: in-order traversal yields strictly increasing keys under strcmp, and rb_size matches the actual node count 'n'. Now plan the table-driven test cases for rb_create. The test plan should satisfy the following requirements: 

1. Provide comprehensive coverage of all relevant boundary conditions, invalid-input cases, and success cases defined by the specification. Use the invariants above as tests where applicable. 

2. For every test case, define the expected result. For failure cases, the expected response must also identify; where the error occurred, the specific input value responsible for the failure when applicable, and the reason the input is invalid.

3. Include at least one test that verifies rb_create correctly assumes ownership of the supplied values upon successful rb-tree creation. 

4. Organize the cases as a table with: test name, input/setup, expected result, and invariant or requirement being tested

Do not implement the tests yet. First produce the complete test-case plan for rb_create and identify any assumptions that need to be resolved from the specification.

Write the implementation for rb_destroy based strictly on the existing specification and to achieve the minimum passing test requirements for the rb_destroy test cases within tests/test_rbtree.c. Ensure it correctly handles the documented NULL case specifically, destroys every node in the tree, frees each node's key copy, and invokes the stored value_free callback exactly once for each owned value when a callback is provided. Do not modify unrelated code.


Now 