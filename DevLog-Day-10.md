* It's been a minute! Over the past weeks I have been learning more about React, trying to debug my app, and attempting to decide what I want the MVP to look like
* React learning:
  * Async was not asyncing as I expected it to, learning I need to chain things better
  * useState will cause a rerender of the component whenever the state changes
  * useRef is an alternative if I don't want to trigger this rerender
  * Decided to move DummyData initialization to HomeComponent so I didn't have race condition/async issues
* Solved another bug issue where CourseData key needs to be explicitly a string, and trying to use a variable in place just serializes the variable name as a string instead?
* Cleaned up and tested to make sure recentCourseId was properly getting initialized on component rerender
* Pushed updated clean(?) working(?) version to git