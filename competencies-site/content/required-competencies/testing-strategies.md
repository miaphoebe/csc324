+++
title = "Testing strategies"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 3
+++

*Required · Verification*

Identify a component of your project that you were responsible for testing.

1. According to code coverage tools, what aspects of this component are covered with tests? 
3. What kinds of tests are they?
4. For code that is not covered by tests, why did you not cover them?

I used Flutter's built-in code coverage tools (`flutter test --coverage`) to check coverage. I was responsible for testing the front-end for the home screen. In particular, unit and widget testing. Each widget has tests to check functionality, although some edge cases may still be missed. I did not fully cover code that only runs when the screen is closed (e.g. dispose() methods) because most tends would end without removing the widget from the screen, so dispose() never needs to run. 

For example, for homepage_screen.dart and homepage_rating_setup.dart, which are the files used for the main home screen page seen upon startup of the app, 96% of homepage_screen.dart (317 of 330 lines) and 96% of homepage_rating_setup.dart (261 of 271 lines) are covered by my test suite (unit and widget tests). 

What is not covered:
```
Text(
  key: AppKeys.stationAverage(stationName),
  'Station average: ${summary.label}',
)
```
is not covered by the unit and widget tests because it can only be really tested by the E2E tests (homepage_screen.dart).
```
Icon(
  summary?.average == null ? Icons.star_border : Icons.star,
  color: Colors.orange.shade300,
  size: 18,
),
const SizedBox(width: 4),
Flexible(
  child: Text(
  summary?.label ?? 'No ratings yet',
  overflow: TextOverflow.ellipsis,
)
```
is also not fully tested because the star icon and average label only run when there is no data for ratings (homepage_screen.dart). 

The heading colors for dark mode don't have widget tests because I was not responsible for that feature and did not add the tests. Similarly, using the add sheet is not fully covered, which I was also not responsible for and don't know why there is not a test.

There are a few other small things that are better tested through end to end testing, like when there are no averages left, a future day being greyed out, and what happens when a rating is saved for one day while later changes to it are still pending. 

Additionally, there are a few lines that only print a debug message when something fails. This is used instead of complete failure for things like failed cache writes and Realtime being unaccessible at startup. 

