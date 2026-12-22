+++
title = "Medium-scale architecture"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 2
+++

*Required · Development*

Choose one of the components of your project that you (co-)designed according to its architecture, e.g., front-end versus back-end.

**1. What architectural pattern does your program employ?**

The overall app is a client-server, event-driven model with a reactive UI. For the home screen and the rating pop-ups, I used primarily event-driven and reactive architectural models. The home screen state works under the pop-ups and handles their saves.


**2. What components result from this pattern in your program?**

The resulting components I worked on are the home screen (HomePage and HomePageRatings), the rating pop-up (RatingDialog), the live ratings (RatingsFeed), and data (the menu & rating repos, cache, and Supabase communication). The interaction between the home page and the rating pop-up box is event-driven. Clicking into a food tile opens the rating pop-up. The pop-up never saves anything in itself. The home screen's rateFood method is called after Save is pressed and the pop-up closes (and the same idea for removing a rating). 

Updating the home screen is reactive. The state of the home screen can't be set until the ratings are updated and the client-server interaction occurs that allows new data to be pulled and calculated. This happens if the current user or another user changes or adds a rating. The menu and ratings also follow reactive architecture because they build the menu/review box only after their futures finish. 

Updating the home screen is reactive. The screen is rebuilt from a new state whenever the state changes. When the user saves, the new rating shows up right away as a pending change. Then, the screen grabs on the totals from the server. When another user rates something, the server pushes the new totals and the screen is redrawn with them. The menu and the pop-up's review box are built from futures, so they show a loading state and then fill in once they have the data.


**3. What technologies and/or libraries make-up each of the components?**

I used several features from Flutter and Dart to do this. 
- Redrawing: StatefulWidget and setState() 
- Menu: FutureBuilder
- Loading the menu: AppLifecycleListener
- Layout: material_ui library
- Rating pop-up: showDialog, Navigator, TextEditingController (for reviews), and the mofilo_content_filter (for reviews)
- Live ratings: Supabase Realtime, which comes from the supabase_flutter package 
