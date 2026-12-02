+++
title = "Medium-scale abstraction"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 1
+++

*Required · Development*

Choose a part of the project that you (co-)wrote that employs medium-scale abstraction.

1. What functionality does your code sample abstract away?

The rating pop-up abstracts away everything involved in ratings and reviewing a single dish. The homepage makes a call to showRatingPopup and only receives back the end state from the user. The pop-up manages the layout, star slider, review box, and list of public written reviews for that item. 

2. How does it mechanically achieve abstraction?

The caller of showRatingPopup only gets back the state. showRatingPopup wraps the functions that show the pop-up box and allow users to interact with all of the features and information contained in it. The pop-up takes onSave and onRemove:
final SaveRatingAndReview onSave;
final void Function(DateTime day, String meal) onRemove;
When a user saves, it reports the key information, which only happens if the user is done. If a rating is saved, it is stored using this struct: 
typedef SaveRatingAndReview = void Function(
  DateTime day,
  String meal,
  double stars,
  ReviewDraft? review,
);
The pop-up's job is then done because actually saving that information is the responsibility of the caller. The popup never communicates with anything else (no DB calls).

The rating dialog state is kept private and hidden from the caller, which includes the rating being picked (_stars), what is being edited (_editing), whether the review has changed (_original and _touched), and the literal text in the review box (_reviewText). 

The data passed in by the caller for reviews, myReviews, myOtherRatings and loadMoreReviews are just handed in, so the popup doesn't have access to where the data came from. These are passed as Futures, which are values that aren't ready yet but will be in the future, so the caller doesn't have to await a value. If this were not the case, a user couldn't tap on a dish until every download finishes. Instead, the home screen starts the requests and passes them in with no waiting. 

The structure of the pop-up also involves abstraction in that it is built from smaller-scale widgets that are reused, like StarSlider and ReviewList. This means the pop-up doesn't have to create the stars and reviews itself. 

4. What purpose does this abstraction serve in your larger program?

It separates the screen (what the user sees and picks) from the data layer (saving, caching, live updates). This is good for efficiency, security, and testing. It is efficient and secure because it doesn't access more data than it needs and has no DB interaction. It is easy to test because it only requires widget tests, which can be used with fake data. Unit and widget testable features are much simpler than any aspects that require integration or full end-to-end testing. 
