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

I used Flutter's built-in code coverage tools (`flutter test --coverage`) to check coverage. Testing and code I was not responsible for are mostly not covered at the moment. I was responsible for testing the front-end for the home screen. In particular, unit and widget testing. Each widget has tests to check functionality, although some edge cases may still be missed. I did not fully cover code that only runs when the screen is closed (e.g. dispose() methods) because most tends would end without removing the widget from the screen, so dispose() never needs to run. 
