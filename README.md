INCIDENT REPORT EXAMPLE
=======================

Title:        Typo in Login Button Label
Date:         2026-02-28
Time:         09:15 AEDT - 10:40 AEDT
Duration:     1 hour 25 minutes
Severity:     Low
Status:       Resolved
Reported by:  John Doe (john@company.com)


SUMMARY
-------
A typo was introduced in the login button label on the homepage during a
routine UI update. The button displayed "Logn In" instead of "Log In" for
approximately 85 minutes before being caught and corrected. No functionality
was affected, but it impacted the visual quality and professionalism of the
product.


TIMELINE
--------
09:00 AEDT  - UI update v1.3.2 deployed to production.
09:15 AEDT  - Typo goes live on the homepage login button.
09:50 AEDT  - Issue reported by a user via support chat.
10:00 AEDT  - Developer notified and begins investigating.
10:20 AEDT  - Typo identified in the source code.
10:35 AEDT  - Fix committed, reviewed, and deployed.
10:40 AEDT  - Correct label confirmed live on production.


ROOT CAUSE
----------
During the UI update, a developer manually edited the button label string and
accidentally typed "Logn In" instead of "Log In". The typo was not caught
during code review and no automated UI text validation was in place to flag it
before deployment.


IMPACT
------
- The homepage login button displayed incorrect text for ~85 minutes.
- Estimated 300+ users saw the typo during that window.
- No functionality, authentication, or data was affected.
- One user reported the issue via support chat.


RESOLUTION
----------
The typo was corrected in the source code, the change was reviewed and merged,
and a new build was deployed to production. The correct label was verified live
before the incident was closed.


ACTION ITEMS
------------
1. Add a spell-check or UI text linting step to the CI/CD pipeline. [Owner: Frontend Team | Due: 2026-03-07]
2. Include UI text review as part of the code review checklist.     [Owner: Tech Lead     | Due: 2026-03-05]
3. Set up automated screenshots on deploy to catch visual regressions.[Owner: QA Team      | Due: 2026-03-14]


LESSONS LEARNED
---------------
- Small text changes still carry risk and should go through the same
  review process as code changes.
- Automated checks for UI content can catch simple mistakes before
  they reach production.
- Users are often the first to notice visual issues, so a clear
  reporting channel is valuable.
