# gradebook-api

Gradebook helpers for Bellwood High (letter grades, class averages, curving). Four tests. Teachers report the suite "sometimes fails on the CI badge" and nobody knows which test or how often, so the badge gets ignored.

- `pytest` runs the suite (no dependencies beyond pytest).
- `flaky_report.py` reads the JUnit reports of several runs and scores each test by its failure rate (added in this task).
- `.github/workflows/flaky-watch.yml` runs the suite several times and opens, updates or closes an issue listing the flaky tests (added in this task).

<!-- flaky:start -->
## Flaky tests (updated by CI)

| Test | Failed | Runs | Failure rate |
|---|---|---|---|
| test_class_average_rounds_to_one_decimal | 0 | 8 | 0% |
| test_curve_handles_ties | 0 | 8 | 0% |
| test_curve_orders_by_score | 0 | 8 | 0% |
| test_letter_grade_boundaries | 0 | 8 | 0% |

<!-- flaky:end -->