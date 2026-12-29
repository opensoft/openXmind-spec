## ADDED Requirements

### Requirement: Plan from observed facts
The planner SHALL evaluate the supported council predicates on supplied
facts and list standing seats followed by unique held seats in rule order.
The explanation SHALL include the outcome for each condition.

#### Scenario: Multiple matches
- **WHEN** two conditions select the same additional seat
- **THEN** the plan includes it once and explains both outcomes

#### Scenario: Incomplete evidence
- **WHEN** a listing omits a changed entry or a required fact is absent
- **THEN** the planner refuses the request without guessing a roster

### Requirement: Explain intent decisions
The interpreter SHALL bind the public tracking table by edition and
digest and report the visited tests, decision, reason, delay and zero effects.

#### Scenario: Changed intent
- **WHEN** a bound intent changes under the same key
- **THEN** the tracking decision refuses the conflict and explains the path

#### Scenario: Unrecognized input
- **WHEN** the table selection or an input value is invalid
- **THEN** no decision is returned

### Requirement: Preserve authority
The package SHALL produce advice only and perform no approval, dispatch or execution.

#### Scenario: Successful tracking
- **WHEN** a verified result reaches a terminal decision
- **THEN** the result has zero effects and grants no authority
