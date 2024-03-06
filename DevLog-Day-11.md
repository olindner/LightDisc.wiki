* Refactored parts of MapComponent
* Added in bind for when a hole is pressed to update the "currentHole" to be that hole
* Want to add logic for data import such that it can render hole icons and "start" icon (could punt until later)
* Started adding method for tracking strokes specific to that hole
* Needed to update iOS to 17.4 to get simulator working again; also a system update
* Added basic buttons to increment current stroke and saving that value
  * Trying to decide how to store current ("temporary") course score and individual holes: AsyncStorage? Object.entries? **Map?**