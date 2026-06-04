# May 31

## Circular Dependency Resolved

We discovered that layout selection requires
information that exists before layout interpretation.

Solved by making all data files contain a date as part of their filename so we could assign layouts without seeing the data.

## Removal of active for layouts

We realized:
```
effective_start_dt
effective_end_dt
```
already encode validity.

## Lesson

Don't store the same fact twice.  A recurring theme.

# May 1

## Schema on read instead of bank specific ingestion

## Original direction

Something closer to:

```
Wells Fargo parser
Chase parser
Discover parser
```

with bank-specific logic.

What changed
We moved toward:

```
raw_csv
(col01-col10)
```

plus metadata.
## Lesson

Preserve information first. Interpret it later.

__This may be the single most important architectural decision in the project.__


June 3

When a proposed change alters business meaning,
first determine which layer owns that meaning.
Only then modify the code.