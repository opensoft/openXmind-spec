# Extract review planning and intent decisions

## Why

[The component decision](https://github.com/opensoft/openXfactory/pull/1395)
assigns review coordination and intent handling to xMind. An integrator
currently needs the factory checkout to reproduce the reasoning behind
a review roster and the next step for a tracked intent.

## What Changes

- Make the public council path predicates and ordered roster logic
  available as an offline advisory planner.
- Package the public tracking interpreter and its examples. Explain
  decisions without invoking a service or making changes.
- Qualify the selected wheel independently and compare it with the
  unchanged public references before consumption.

## Capabilities

### New Capabilities

- `review-planning` — derive reviewer needs and explain the next tracking action.

## Impact

The spec and code legs feed the openXmind assembly. Existing policy,
admission, approval, records and provider operations stay with their
owners. No protocol activation or shared contract revision is proposed.
