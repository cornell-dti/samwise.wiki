We use Firebase functions to perform some non-urgent tasks, such as gathering some analytics stats
when the users do something in our app. We subscribe to those Firestore events emitted inside
Google Cloud.

Note that there may be a few seconds of delay before Firebase functions can handle the request.
However, this is not a problem since no user actions will be blocked by this event handling.
