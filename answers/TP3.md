# TP3 Answers

**Q1.** The installed library versions are:

- `expo-image-picker`: `~58.0.10`
- `expo-location`: `~58.0.24`
- `@react-native-async-storage/async-storage`: `2.2.0`

**Q2.** Without the `loaded` check, the initial empty `items` state could be saved immediately before `AsyncStorage.getItem()` finishes. That could overwrite the previously stored list with `[]`, so the saved data would be lost.

**Q3.** `result.canceled` is `true` if the gallery closes without choosing a photo. If an image is selected, it is `false`.

**Q4.** The gallery is granted by the user when selecting existing photos, while the camera captures new private sensor data. The app requests camera permission explicitly with `requestCameraPermissionsAsync()` so it can access the device camera.

**Q5.** The first number in `latitude, longitude` is the latitude and the second is the longitude. Latitude measures north-south position; longitude measures east-west position.

**Q6.** The share sheet offers apps available on the device that accept text sharing, such as Messages, email, WhatsApp, Bluetooth, or another installed sharing app. An item without a location has no `latitude` and `longitude`, so the app does not render the map link.
