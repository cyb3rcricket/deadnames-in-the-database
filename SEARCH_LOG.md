# Search Log

This file is the human-readable audit trail for literature and website searches.
Record searches when they are actually run. Do not reconstruct exact queries,
dates, filters, or counts from memory, and do not replace earlier entries when a
strategy changes.

The structured companion file is `data/search-results-register.csv`.

## Instructions

For every search:

1. Assign a unique sequential ID such as `S001`.
2. Name the database, website, platform, or search tool precisely.
3. Use the calendar date on which the search was run.
4. Copy the exact query, including punctuation, field tags, and operators.
5. Record every filter or limit separately.
6. Record the result order or sort used.
7. Record the number of results displayed at that time.
8. State the export format and filename, or explain why there was no export.
9. Note errors, unusual platform behavior, deduplication implications, and
   potentially useful terminology.
10. List follow-up searches without presenting them as completed.
11. Explain changes from the previous strategy and why they were made.

If a search is rerun, create a new entry and link it to the earlier search ID.
Website searches that do not expose a stable result count should say
`not_reported_by_platform`, not estimate a number.

## Reusable search entry

Copy this section for each completed search. Delete the instructional text in
angle brackets only after replacing it with observed information.

### Search `<ID>`

- **Database or website:** `<name and platform>`
- **Search date:** `<YYYY-MM-DD>`
- **Exact search terms:**

  ```text
  <paste the complete query exactly>
  ```

- **Filters or limits:** `<all filters, or "none">`
- **Result order or sort:** `<platform label, or not_reported_by_platform>`
- **Number of results:** `<observed count>`
- **Export format and filename:** `<format and local filename, or reason none>`
- **Notes:** `<coverage, errors, terminology, or other observations>`
- **Follow-up searches:** `<planned searches; clearly mark as not yet run>`
- **Strategy changes:** `<what changed, compared with which search, and why>`

## Completed searches

No searches have been completed or recorded yet.
