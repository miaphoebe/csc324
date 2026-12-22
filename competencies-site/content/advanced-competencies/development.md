+++
title = "Domain-specific architecture"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 1
+++

*Advanced · Development*

Identify a portion of your codebase that you worked on that exemplifies domain-specific architecture.

**1. What aspects of your software architecture arise because of the domain your program operates in or the technology it employs?**

The part of our codebase I worked on that exemplifies domain-specific architecture is our caching system, housed under lib/cache/. Because the app has two main functionalities (providing a menu and allowing user ratings) that require frequently updated data, caching was necessary for efficiency and to follow good engineering practices. Menus for the current day and previous days are typically not modified, so a time-based cache makes the most sense for that. Ratings, however, change frequently and have data changes that are triggered by user interactions. So, I implemented a generic TieredCache<T> class that separates the caching mechanisms from the domain-specific policies that determine when a given data type becomes stale and needs updating. The caching architecture is also influenced by Flutter being a cross-platform application with Supabase as the backend. I have two levels of caching—in-memory and persistent local storage in front of the remote backend. Because the underlying storage mechanisms differ across platforms, I used the LocalStore as an abstraction for persistent storage. I also have background refreshing, request duplication handling, batched writes, and paginated review caching. 


**2. What domain-specific/technology-specific problem do your architectural choices solve?**

Users should be able to access the menu quickly, even with unreliable connection, because they may want to quickly check the menu just before coming to the dining hall. This is made inefficient if data has to be retrieved from Supabase every time a user opens the app or navigates between pages on the app. So, having local stores and a tiered system allows for quick access and fewer DB calls. Also, since different types of data change at different frequencies, a single caching policy would lead to some information being updated too frequently and/or too infrequently. Rating totals, for example, are likely to have large bursts of updates around popular mealtimes, so it would be wasteful to re-encode and save rating totals to local storage on every update. In general, data updates should only happen when a user needs that particular piece of information (e.g. if they open a pop-up for a dish, that is the point when they would need access to the individual review and rating info specific to that dish). Public and personal data is also important to distinguish for this system to prevent users from accessing another user's cached ratings. 


**3. How does your solution solve these issues?**

The TieredCache<T> class looks for data in levels: data in memory, then persistent local storage, and then retrieval of data from Supabase. If it finds data that is not empty in memory, it does not move on to persistent local storage. Access from the DB only happens if the memory and local storage copies are both unusable (stale/nonexistent). The LocalStore interface uses the shared_preferences package to abstract the platform-specific storage mechanisms. Each type of cached data has a CachePolicy that denotes how frequently changes are expected. Today's and future menus become stale after 12 hours, historical menus after seven days, empty menus after 15 minutes, rating totals after five minutes, usernames after 24 hours, and review pages after 10 minutes (via ReviewCache, not TieredCache). When allowed by the caching policy, stale data is displayed immediately and refreshed in the background. If a network request fails, the app can still run by using a local copy. WriteBatcher takes changes over five-second intervals and writes the most recent value associated with each key, reducing encoding operations and persistent storage writes. This accommodates higher volume traffic of rating total updates around mealtimes. The RequestDedup class prevents duplicate network requests that stem from simultaneous requests for one piece of data. To handle personal data correctly, the program clears personal cached data when a user signs out. However, it retains public data like the stored copies of menus. 

Acknowledgments: I used https://www.geeksforgeeks.org/computer-organization-architecture/basic-cache-optimization-techniques/ to generate ideas for how cache architecture can be optimized. I also used Claude Code for a large part of implementation after giving it a detailed plan for how the system should work and when data is stale.
