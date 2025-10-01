# My Phone App

This is a mobile application designed to provide users with a seamless experience for managing their phone settings and accessing various features.

## Features

- Home Screen: Displays the main content and features of the app.
- Settings Screen: Allows users to modify app settings.
- Authentication: Custom hook for managing user authentication.

## Installation

To install the project, clone the repository and run the following commands:

```bash
git clone https://github.com/vincentleong123/lucahbooking
cd my-phone-app
npm install
```

## Usage

Navigate to the project directory and start the application:

```bash
cd my-phone-app
npm start
```

## Running on a Physical Device

### On Android Phone

1. Enable Developer Options and USB Debugging on your Android device.
2. Connect your device to your PC via USB.
3. Run the following command to install and launch the app on your device:

```bash
npm run android
```

### On iOS Device

1. Open the project in Xcode.
2. Connect your iOS device.
3. Select your device as the build target.
4. Build and run the app from Xcode.

### On iOS Simulator (using Launch Buddy)

If you have Launch Buddy installed:

1. Open Launch Buddy.
2. Select the simulator you want to use.
3. Open the project in Xcode.
4. Build the app (Product > Build).
5. In Launch Buddy, select the built app and launch it on the chosen simulator.

### Using CodeSnack IDE on iOS

You can also use CodeSnack IDE on iOS to run and edit the React Native project directly on your iPhone or iPad:

1. Download and install [CodeSnack IDE](https://codesnack.io/) from the App Store.
2. Open CodeSnack IDE and import your project repository via Git.
3. Use the built-in editor to modify code.
4. Run the app directly on your device using the live preview feature.
5. This is a convenient way to develop and test without a PC or Mac.

### Distributing via TestFlight (for Beta Testing)

To distribute the app for beta testing using Apple's TestFlight:

1. Ensure you have an Apple Developer Program account.
2. Open the project in Xcode.
3. Select a Generic iOS Device as the build target.
4. Go to Product > Archive to create an archive.
5. Once archived, click "Distribute App" and select "App Store Connect".
6. Follow the prompts to upload to App Store Connect.
7. In App Store Connect, go to your app, then TestFlight.
8. Create an external testing group and invite testers via email.
9. Testers will receive an invitation to install the app via TestFlight on their iOS devices.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any enhancements or bug fixes.

## License

This project is licensed under the MIT License.