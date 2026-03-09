# Using the Hive1 First Milestone APK

> [!WARNING]
> This APK is a shared Android development build, not a final store build. Developers can install it once and use it with their own local backend.

## What each developer needs

- An Android phone or tablet
- Permission to install APK files from outside the Play Store
- A local checkout of the repository
- The backend running on their own computer

## One-time installation

1. Download the APK to the Android device. (Installation link: https://github.com/umutsevdi/hive1/releases/tag/customer-milestone-1)
2. Open the APK and allow installation from unknown sources if Android asks.
3. Install the app.

## Developer workflow

1. Start the backend on your own computer. (To build the app: https://github.com/umutsevdi/hive1/wiki#building-from-source)
2. Find your computer's local IP address on the network your phone will use.
3. Set `EXPO_PUBLIC_API_HOST` in `apps/mobile/.env` to that address, for example `http://192.168.1.50:8080`.
4. From the `apps` directory, run `yarn mobile`.
5. Connect the phone to the same Wi-Fi network or hotspot as the computer running the backend.
6. Open the installed development build on the phone.

## Important behavior

- This is a development build, so the installed APK works together with the Expo development server started by `yarn mobile`.
- The backend must be running before testing sign-in or other features.

## Troubleshooting

- If sign-in gets stuck, the phone usually cannot reach the backend URL configured in `apps/mobile/.env`.
- First test the backend URL in the phone browser. If it does not open there, it will not work in the app either.
- If the phone is on a different network than the computer running the backend, the app may not work.
