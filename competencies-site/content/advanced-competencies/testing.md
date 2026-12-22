+++
title = "Testing technologies"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 3
+++

*Advanced · Verification*

Identify a portion of your test suite that utilizes advanced testing tools or techniques.

**1. What advanced testing tool or technology did you employ in your code?**

I used Flutter's integration tests and the third-party Patrol package to make an end-to-end test suite for the app. I also used Claude Code and downloaded skills for Claude to help implement this. These tests are advanced because they test the real app through real taps, talks to a real backend, and have a second seeded user rate from the backend so live updates can be tested. 


**2. What did this tool/technology validate in your program?**

The test suite provides further code coverage that the unit and widget tests couldn't. It also runs the program on an emulator to see if there are issues that would come from interactions with the DB, user interactions that I may have not predicted, or an error that would be difficult/impossible to find through the rest of the tests I had. It uses a local Supabase connection, Docker, MacOS, and Android Emulator to run and test full functionality.


**3. How effective was it in this task?**

Using E2E testing catches bugs that would not otherwise be caught. For example, the integration test suite caught a race condition in the ratings through test H-74. The function apply_ratings_change() was stamping the raitng totals with now(). If two people rated the same dish at the same time, the newer totals could get the older timestamp. Since the app keeps whichverv totals have the newest time, a stale average would show. This was fixed by switching to a clock_timestamp() call. The widget and unit test could not have found it. There was also a migration error where the rating_stats migration failed against a real database because it used LOCK TABLE outside of a transaction. 
It effectively covers the main homepage flows, including launch, dates, menu layout, navigation, ratings, reviews, live updates, refreshes, and errors. I did not make sure that it covers the rest of the frontend, although I did add tests that cover the profile, add screen, and accessibility features as well. 


**4. In what contexts do you envision yourself utilizing this tool/technology in the future?**

These tests were very useful and relatively easy to set up and run compared to some other end-to-end tools I looked into before finding Flutter's built-in ones. It increased the amount of behavior covered by tests and made me more confident about my implementation. At this point, all 71 tests in the E2E integration test suite pass on MacOS, but the Patrol tests won't run on my device so I can't test those. In the future, I would use these testing methods for future Flutter/mobile app development, especially for catching concurrency and database issues. 
