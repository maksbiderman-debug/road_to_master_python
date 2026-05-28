# Tool 001 - CSV Cleaner

## Client-Like Brief

Client has a CSV file with messy column names and text values with extra spaces.

Client wants a clean CSV file that can be used in another process.

## Input

```txt
raw.csv
```

## Output

```txt
clean.csv
```

## Rules

- Column names: trim spaces, lowercase, replace spaces with underscores.
- Text values: trim leading and trailing spaces.
- Preserve row count.
- Write UTF-8 output.

## Status

Not implemented yet.

