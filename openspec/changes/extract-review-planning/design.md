# Design

## Context

The public council implementation resolves a roster inside a larger
governed protocol. The tracking example decides a next step for an
existing intent. Both can run without a provider.

## Goals / Non-Goals

Give a host deterministic, inspectable advice using its own verified
facts, chosen rules and current intent state. Keep signing, authority
resolution, commissioning, model calls, messages and effects outside
this package. Existing reference consumers keep their entry points.

## Decisions

1. Extract only the path predicates, ordering and roster checks for
   an already selected council. Use a local path check for these
   in-memory inputs. Reject incomplete evidence, supplied condition
   outcomes and invalid seats. Report each condition in input order.
2. Extract the tracking branch of the decision interpreter. Bind the
   original table by digest and edition. Record visited nodes and test
   results without including raw paths or observed values in the trace.
3. Expose the two computations independently and together. Keep their
   outputs separate. Even a completed intent cannot approve a request.
   Reject a malformed combined request without returning partial advice.
4. Use the Python standard library at runtime. Record public sources,
   original hashes and adaptations. No contract bundle, sibling checkout,
   private policy or live service is required.

## Risks / Trade-offs

A host can supply inaccurate facts. Only the host can authenticate them
and run the full governance checks. The assembly checks the installed
wheel. The consuming factory compares accepted roster projections and
tracking cases against its own reference. Roll back the parent pin and
gitlink together if comparison fails.
