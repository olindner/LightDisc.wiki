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