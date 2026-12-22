+++
title = "Testing infrastructure"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 4
+++

*Required · Verification*

Identify relevant components from your development infrastructure (IDE, build, etc.) that you use to test your project.

1. How have you automated your tests so that they both take “1-click” to run and run automatically as part of build validation?

For the unit and widget tests and build validation, we set up the CI in GitHub Actions so it runs `flutter analyze` and `flutter test` for every push and pull request. This allows us to see if it passes all tests before merging. For full E2E testing, I decided not to add it to the CI because it requires starting Supabase and takes up to 10 minutes to run. Instead, I have a single script, test_all.sh, that runs all tests in a single command (analysis, unit and widget tests with coverage, and E2E tests). For E2E, it uses Docker to start a local Supabase back end and run the desktop integration suite. If there is an Android emulator connected on the local device, it also runs the Patrol suite. There are also options to only run certain tests (e.g. --fast runs only checks that don't need a back end).


2. Describe a specific occurrence in which your testing infrastructure saved you and/or your team work.

The testing infrastructure saved me work when doing code reviews because the tests ran automatically, so I could see if anything failed without even looking at the code yet. When I was doing a code review for Sal last-minute, this allowed me to quickly check that everything passed before merging so that I didn't accidentally merge code that doesn't compile or has a major error. The only thing left to check then was that there were no merge conflicts with main. 
