+++
title = "User interface design"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 4
+++

*Advanced · Design*

Identify a portion of the user interface that you designed.

**1. How does your design adhere to UI guidelines specific to your domain (e.g., Android design guidelines)?**

We used Google's Material Design 3 guidelines (useMaterial3 for the theme and ColorScheme.fromSeed() for colors). Material 3 works by picking one color and getting a full palette from it that is contrast-checked for foreground and background. I used a dark green shade as the seed color. I also used M3 components like the NavigationBar (top and bottom of screen), SnackBar for short informational messages like "couldn't be saved," and DropdownMenu for picking a meal. I also have tooltips for buttons that don't have text (e.g. arrows) and get touch targets from the IconButton and NavigationBar, which align with Android design guidelines.


**3. How does your design adhere to one or more of the principles of interaction design discussed in class?**

**Norman's principles:**
- Discoverability: The features are designed so it is clear from the home screen which day, meal, and stations are in the current view. The pop-ups grey out the background when clicked on as well to show what part of the screen can be interacted with. Helpful error messages like "Couldn't load today's menu" also show up when needed with any associated buttons (e.g. Retry button for loading the menu).
- Conceptual model: The app is similar to other rating apps like RateMyProfessor or Letterboxd, which most users are familiar with. 
- Affordances: Tapping or clicking into a food iteam opens its pop-up. Stars are set by clicking or swiping. Clicking the arrows or swiping horizontally allows users to see other food items and dates. Users can also type in a review, click a date on the calendar view, and scroll down to see more stations.
- Signifiers: The menu items are on rectangular cards that pop out from the background, signifying that the user can click on them. The arrows on screen indicate how users can scroll/navigate different parts of the screen. I used standard icons for add, home, and profile that users expect to be those buttons (same for logging out). The outlined stars for rating are empty in the center to begin, which suggests that the user should do something to fill it in and leave a rating. The buttons at the bottom of the rating pop-up use text to show which actions can be done (e.g. save, remove, edit).
- Mappings: The star slider works by sliding to the right for more stars with half-stars showing up as you swipe. The arrows and swiping on the date bar work as expected because moving left shows earlier dates and moving right show later dates.
- Constraints: When an option is unavailable, it is a lighter grey. For example, if a user has scrolled to the end of a station or to the current date, the right arrow will be a lighter grey to indicate no further scrolling can happen. The same happens if a user goes too far to the left on a station. On the rating pop-up, the Save option is not available until a user has made a rating.

**Gestalt principles:**
- Proximity: The information for a single food item is stored on one box. All boxes that match a single station are grouped under that station name. The calendar option is just above the date bar, which is just above the dropdown for meal selection.
- Similarity: All stations, food tiles, and pop-ups have the same layout as each other.
- Common fate: The food items and days in a single scrollable bar scroll together as one group.
- Figure/ground: Pop-ups appear over a darkened background, making the pop-up stand out. Menu items are in rectangular boxes that stand out from the app's background through color and shape.
- Symmetry: The three screen design (add, home, and profile) add symmetry and make it clear that the home page is the starting page. The left and right arrows also use symmetry. 


**4. What alternative designs did you consider (describe at least one), and why did the current design prevail, appealing to the principles of interaction design?**

I considered a design where the only way to move through dates was the date bar and that meals would be picked within that bar, but I decided that the signifiers and mappings would not be intuitive enough and that users would have to do too much work to get their desired outcome. Also, scrolling through dates on a horizontal bar is not typically how people interact with dates and takes up too much time, so the calendar option is a better design feature to have. I also thought about how GrinEats was designed to get the idea for the meal selector as a dropdown box. 
