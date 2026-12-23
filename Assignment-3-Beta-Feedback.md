# Beta Testing Feedback and Product Improvement

## Overview

During Android beta testing, users reported four
issues affecting duty registration, attendance
verification, activity history and shift authorization.

These findings were investigated and converted into
actionable development tasks.

## Findings

| ID | User-reported problem | Root cause | Priority | Status |
|---|---|---|---|---|
| BUG-01 | Shift registration fails with HTTP 404 | Missing API routes and migration initialization | Critical | Open |
| BUG-02 | Unknown student IDs lack warning indicators | Missing verification status and ambiguous lookup failures | High | Open |
| BUG-03 | Check-in disappears after checkout | Activity screen renders only the final record state | High | Open |
| BUG-04 | Shift can start without registration | Missing backend registration validation | Critical | Open |

## Improvement strategy

The next beta release focuses on:

1. Restoring the complete shift registration workflow.
2. Improving attendance verification transparency.
3. Presenting complete attendance event history.
4. Enforcing valid shift registration and authorization.

## Traceability

- [Beta feedback issues](https://github.com/Big-Data-Club/BDCHub---DutyLog/issues?q=label%3Abeta-feedback)
- [Project Board](https://github.com/orgs/Big-Data-Club/projects/3)
- [Release history](https://github.com/Big-Data-Club/BDCHub---DutyLog/releases)

## Before-and-after evaluation

| Issue | Before | Expected after improvement | Retest result |
|---|---|---|---|
| BUG-01 | HTTP 404 | Complete registration workflow | Pending |
| BUG-02 | No warning | Explicit review status and reason | Pending |
| BUG-03 | Checkout only | Both attendance events visible | Pending |
| BUG-04 | Registration bypass | Server-enforced registration | Pending |

## Target release

v1.0.2-beta

Implementation and verification results will be
updated after the corrected backend and APK are tested.
