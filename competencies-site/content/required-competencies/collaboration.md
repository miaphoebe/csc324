+++
title = "Collaboration"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 12
+++

*Required · Engineering*

Identify four different instances where you participated in collaborative work with your team, as identified by specific commits, pull requests, and/or issue numbers on GitHub. These instances should not simply be “committing code” but situations that required back and forth with your peers, e.g., a substantial bug or a code review. You should have one instance each of (1) filing and/or resolving a bug, (2) filing a pull request, and (3) performing a code review of a pull request.

**1. Identify the work you did in each of these instances.**

**(1) filing and/or resolving a bug:** I updated the backlog with each major task and set of bug fixes I needed to do. The naming of these items was not very clear, so I could have done better with that. I marked the severity and priority of each and tasked it to the appropriate person. For example, the ratings on the home screen had several bugs at the same time. Adding a rating would work, but it would only be changeable on the current day. Past then, the user who made the rating could not edit or remove the rating. The rating would be stored in the database, but would no longer be associated with the individual user. This was a high priority and high severity bug because it impacted one of the main features of the app. I updated the status of the bug to "in progress" and to "done" as I worked on it and tasked it to myself. 

**(2) filing a pull request:** After each set of major changes, I filed a pull request. For example, I filed PR #51, "homepage with reviews and improved ui," which added reviews and fixed the layout of the menu and pop-ups. It also added the calendar view. 

**(3) performing a code review:**
- Example 1: I did the code review for #50, "Seprate login+create screens," which was authored by Luis. The PR had several conflicts with main, so I manually fixed those and reviewed his commit history, as well as documentation for all added code. Everything looked fine, so there was not much I needed to do. The major conflicts came from differences in code organization and differences in imports that came from discrepancies in versions of Flutter and dependencies between each group member. The major changes I made are summarized in my comment on GitHub: "I moved homepage_rating_setup.dart and rating_popup.dart from lib to lib/ratings/ and homepage_screen.dart from lib to and lib/screens/. I fixed incorrect/outdated imports as well and put in new imports to match your changes. All imports should have no conflicts now. In the pubspec.yaml file, I kept all added dependencies that were new in main and new from this branch. None of them cause issues for each other. I also changed it so that, from the home screen (homepage_screen.dart), clicking the Add tab should now open AddItemSheet instead of displaying the "coming soon" message."
- Example 2: I did the code review for #52, "Add profile screen with top four, rating histogram and history," which was authored by Sal. This is where he added the profile screen, but there were conflicts with main. The imported package "material" is depreciated, so I updated it to use "material_ui," which is the new version of the package. I also fixed some analyzer warnings that came up. The fixes were all pretty simple. I did not extensively look through his code due to time constraints, but I checked the functionality by running the code and testings the UI. Everything worked as expected, except for the favorites option and the missing social features we had talked about.


**2. Describe the difficulties that necessitated communication with your peers in each instance.**

**(1) filing and/or resolving a bug:** The issues with the ratings caused problems for Sal as well when he was making the profile section. I had to tell him what the bug was, how I was fixing it, and how it would impact his development. I also gave a timeline for when the bug would be fixed and updated him when I pushed the fixed code.

**(2) filing a pull request:** I did not assign #51 to anyone in GitHub, but I informally made an agreement with my group about who would do each code review. I told Luis to look over this PR of mine. He said my commit messages were pretty clear, but we had issues with the CI at this point. He had to review my code more manually and we worked as a group to figure out how to fix the CI failing issue. He had some concerns with the length of my code, but that is also an issue with Flutter that we all dealt with.

**(3) performing a code review:**
- Example 1: I had to ask some questions about how the code was expected to work, but otherwise we did not have many difficulties with this PR.
- Example 2: I talked to Sal and Luis about the missing features and concerns I had with this PR. We decided it was fine for this version of the app and that this is a future fix we would like to do if we continue the project outside of this course.


**3. Did you encounter any difficulties in collaboration with your team during these instances? If so, how did you resolve those difficulties?**

For #51 (my PR example) #52 (example 2 code review), I had a few issues with collaboration. We had confusion about who was supposed to do each code review. Luis and I ended up doing each other's because we both followed the timeline our group had agreed on. Sal was supposed to do one of ours, but there was some confusion from poor communication, so I ended up doing Luis' instead of Sal. Sal did not make his PR until just before the presentations, so we needed it to be merged ASAP. I ended up doing the code review for him as well, but it was rushed because we needed the profile screen for our demo. Unfortunately, it worked out so Sal did not do the code review he was assigned to for that cycle of changes. It was also difficult because we each had different availability that didn't work well together. However, we all still managed to get our PRs up and had someone else review it before merging, so it worked out okay. Our final product was not affected by these difficulties. 
