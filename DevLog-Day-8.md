* Got Cursor.so set up on my newly cloned Windows environment (with minor Git bugs to work through as well)
  * Used Cursor to suggest some ideas for local storage, and I think I will give AsyncStorage a try
    * I like it because it is easiest to implement out of the box, and seems pretty streamlined for spiking in a simple solution
    * It is also robust for scaling (not going to be large at all size-wise) and  is obviously free
* Decided the general storage will look like this:

`{
  "deviceId1": {
    "course1": [
      {"score": 5, "timestamp": "2023-04-01T12:00:00Z"},
    ]
  }
}`

* Ran `npm install @react-native-async-storage/async-storage` to get started
* Also ran `npm install react-native-device-info`
* Tried to test the AsyncStorage locally but was forced to fully deploy and build
* Followed the instructions [here](https://learn.microsoft.com/en-us/xamarin/ios/get-started/installation/device-provisioning/free-provisioning?tabs=macos) and here were the results:
  * Setting up Xcode user settings wasn't too much of an issue
  * Tried to `npx expo-cli prebuild` following a different guide but I don't think this helped much
  * Any time I ran into an issue with errors in the console I would delete package.json and package-lock.json and `sudo npm install`
  * Had to update my package.json scripts from `expo` to `npx expo-cli` and this likely helped
    * Being able to run `npx expo-cli run:ios` via `sudo npm run ios -c` (with the cache clear option) was essential for getting the ios folder generated
  * Once I got the ios folder built I was able to plug in my phone directly to my Macintosh laptop, use Xcode to open the LightDisc ios folder, and build the project (after a decent bit of troubleshooting) successfully 
  * I also realized I needed to add/update Info.plist and include NSLocation keys to ensure it complied with Apple's standards
* Once the build was successful I was able to create an Archive using Xcode
* **First successful build of the app on my phone without staying connected to the laptop!**
* Definitely need to do some debugging to figure out why portions of the app aren't working aka AsyncStorage updating correctly 
* Most likely will be using **Development** as Archiving method
  * Can't actually "Distribute App" because of lack of Apple Developer License
  * Will likely need to directly run build using Xcode directly onto devices in future