+++
title = "Infrastructure"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 9
+++

*Required · Engineering*

1. What development tools did you use throughout the process to help write code and automate the build/deployment process?

I used Visual Studio Code with extensions as the IDE for my project. The extensions I have are Dart, Flutter, Claude Code, Android Studio (for Android SDK), and Xcode (for MacOS and iOS build tools). I used git and GitHub for source control (repo: grinnell-csc324-fall-2026/fakeletterboxd). We used GitHub Actions for CI with every push and pull request running `flutter analyze` and `flutter test`. We used Supabase for the backend, which I made migration files for when adding more features that interact with the backend. I did not set up the DB initially though. We used flutter_test, integration_test, and Patrol 4.12 for testing. I used Claude Code to help with development and testing. I also have agent skills installed for testing under .claude/skills. 


2. What is one specific problem (e.g., debugging an issue) that you encountered while writing code, and how did your tools help or hinder your ability to address that problem?

When I was trying to figure out why some of of the tests in the end-to-end testing suite were failing, I used Flutter and Dart tools, logs, and Claude Code to determine what was failing, why, and how to fix it. Because running the end-to-end tests was much more time-consuming than the rest of the tests and because the errors were difficult to understand/debug, Claude Code was especially helpful. It analyzed why the tests were failing, fixed the error, and gave me a summary so I knew what to check on and how to deal with similar errors. It also ran the test suite for me in the background multiple times to accomplish this. In general, Claude Code was most helpful in parsing through the lcov.info file to help me understand test coverage. 


