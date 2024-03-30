* Got frustrated by the lack of consistency of display with MapComponent, so attempting to debug that
* Seems like it might be an issue of "embedding" buttons and text within the MapView, so potentially extracting that will reduce stochastic nature of Map display
* Have a hacky solution where the MapView display and then I have a negative margin for the buttons so they "creep" back up on the bottom of the page
* Also added a method to clear AsyncStorage on startup (Utilities) so that it is a clean state on startup
  * Have to debug why it isn't getting initialized to `0` rather than `NaN`
    * Just an initialization/null check fix
* Refactoring when MapComponent uses "local" `scoresheet` variable versus reaching out to AsyncStorage as "source of truth"
* Changed some styling of the buttons (added icon) and coloring
* Decided to remove the save button (as it was an unintuitive, extra step) and just save to A.S. on increment
* Added reset button to reset the state of the current hole/current strokes