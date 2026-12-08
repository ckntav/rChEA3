## Submission

This is a patch release (1.0.1 -> 1.0.2) addressing the CRAN team's request
to comply with the policy that packages using Internet resources must fail
gracefully.

The vignette failed to rebuild on r-devel-linux-x86_64-debian-gcc because the
ChEA3 API returned HTTP 504 and `queryChEA3()` raised an error. In this version:

* `queryChEA3()` returns `NULL` with an informative message (no error or
  warning) when the API is unreachable, returns a non-200 status, or sends an
  unexpected response.
* The vignette and all examples check for a `NULL` result and skip the
  dependent steps, so they build and run without error when the API is down.
* Offline tests verify this behavior.

## R CMD check results

0 errors | 0 warnings | 0 notes
