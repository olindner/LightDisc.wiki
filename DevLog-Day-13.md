* Continued refactoring async calls to get expected behavior
* Ensured that Scoresheet would be persisted or initialized properly across Map and Score components
* Made ScoreComponent page show chart of current scores
* Merged back into _main_ branch (finally)
* Tinkered with ScoreComponent display
* Started researching (early) different IOT device solutions for providing GPS accuracy to discs
  * One competitor/solution is [MeepMeep](https://www.meepmeep.co/)
    * Basically a startup, with minimal FAQs, instructional guides, or even a white-paper
    * Only sells MeepMeep tracker as either an individual tracker for $19.99 or five for $89.99
  * Potential solutions for LightDisc:
    * AirTags - $25 for one, or $83 for four
    * Tile (Life360) - $25 for one
* Learned that _AirTag_, _Tile_, and _SmartTag_ do NOT use GPS but rather Bluetooth and the expansive iPhone user base to support the network
* Started detailing plans for **Live Tracking** and **Live Creation** Modules, which are the two "reach" goals for the App
* Found [blog article](https://www.spritle.com/blog/react-native-expo-app-gateway-to-connect-and-communicate-with-ble-devices/) about connecting BLE (Bluetooth Low Energy) device to React Expo app as reference for Version 2