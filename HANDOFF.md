# First VRRPv3 task

Start with a deterministic fixture for the [initial boundary](DESIGN.md). No network access or privileged host operation is required for the fixture.

Admit a valid IPv6 advertisement on each of two interfaces with the same VRID. Verify that updating one leaves the other unchanged. Replay the second advertisement with Hop Limit 254. Expect no event for that replay. Include a zero-priority advertisement as a separate withdrawal case.

Write down the expected result and the first invalid input before implementing the operation. For each case record the input, expected and actual output or rejection, source revision and test command. Report [proof obligations](PROOFS.md) separately. Documentation CI does not run protocol tests.
