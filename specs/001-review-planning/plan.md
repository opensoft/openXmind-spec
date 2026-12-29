# Plan

Extract small deterministic functions into a Python 3.12 wheel.
Use local input checks and a pinned tracking table. Fail closed on
missing data. Test the installed CLI and API outside the checkout.
Verify each assembly leg and compare the final selection to reference
behavior and a scoped synthetic worker result in the parent.
