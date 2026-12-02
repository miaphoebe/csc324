+++
title = "Domain-specific architecture"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 1
+++

*Advanced · Development*

Identify a portion of your codebase that you worked on that exemplifies domain-specific architecture.

1. What aspects of your software architecture arise because of the domain your program operates in or the technology it employs?
2. What domain-specific/technology-specific problem do your architectural choices solve?
3. How does your solution solve these issues?

Cache!!
TieredCache<T> is a generic class that looks for data in memory, then in the LocalStore (local copy on phone), and then downloads from Supabase if all else fails (aka if the other copies are all stale). Menus are stale after 12 hours (curr day) and 7 days (past days). Rating totals are stale after 5 minutes and live updates are also written from Supabase as they arrive. The usernameCache is stale after 24 hours. 

Out-of-date data is shown immediately and refreshed in the background. The saved copy is used when offline. 
