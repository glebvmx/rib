# First RIB task

Start with a deterministic fixture for the [initial boundary](DESIGN.md). No network access or privileged host operation is required for the fixture.

Offer 192.0.2.0/24 twice with different producers and preferences 100 and 200. Reverse insertion order. Withdraw the preferred candidate twice. The remaining candidate must survive. A covering /16 is a distinct entry.

Write down the expected result and the first invalid input before implementing the operation. For each case record the input, expected and actual output or rejection, source revision and test command. Report [proof obligations](PROOFS.md) separately. Documentation CI does not run protocol tests.
