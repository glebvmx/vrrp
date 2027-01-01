# First VRRPv3 task

Start with a deterministic fixture for the [initial boundary](DESIGN.md). No network access or privileged host operation is required for the fixture.

Send a valid advertisement to two distinct interface contexts with the same VRID. Lower the Hop Limit to 254 for the second copy. Expect no event for that copy. Include a zero-priority advertisement as a separate withdrawal case.

Write down the expected result and the first invalid input before implementing the operation. For each case record the input, expected and actual output or rejection, source revision and test command. Report [proof obligations](PROOFS.md) separately. Documentation CI does not run protocol tests.
