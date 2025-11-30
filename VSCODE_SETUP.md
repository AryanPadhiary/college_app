# Running Flutter App in VS Code
## College Management App

This guide will help you set up and run the Flutter app in Visual Studio Code instead of Android Studio.

---

## Prerequisites

1. **Flutter SDK** installed
2. **VS Code** installed
3. **Android SDK** (for Android development)
4. **Xcode** (for iOS development on macOS)

---

## Step 1: Install Flutter Extension in VS Code

1. **Open VS Code**
2. **Go to Extensions** (Ctrl+Shift+X or Cmd+Shift+X on Mac)
3. **Search for "Flutter"**
4. **Install the Flutter extension** by Dart Code
   - This will also install the Dart extension automatically
5. **Reload VS Code** when prompted

---

## Step 2: Configure Flutter SDK Path

1. **Open VS Code Settings**
   - Press `Ctrl+,` (or `Cmd+,` on Mac)
   - Or go to File → Preferences → Settings

2. **Search for "flutter"**
3. **Set Flutter SDK Path** (if not auto-detected):
   - `flutter.flutterSdkPath`: Path to your Flutter installation
   - Example: `D:\flutter` or `C:\flutter`

4. **Verify Flutter Installation**:
   - Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac)
   - Type "Flutter: Run Flutter Doctor"
   - Check for any issues

---

## Step 3: Configure Android SDK (for Android Development)

1. **Install Android Studio** (if not already installed)
   - Download from: https://developer.android.com/studio
   - Install Android SDK through Android Studio

2. **Set Android SDK Path in VS Code**:
   - Open Settings (`Ctrl+,`)
   - Search for "android"
   - Set `dart.androidSdkPath`:
     - Windows: `C:\Users\YourName\AppData\Local\Android\Sdk`
     - macOS/Linux: `~/Library/Android/sdk` or `/home/username/Android/Sdk`

3. **Accept Android Licenses**:
   ```bash
   flutter doctor --android-licenses
   ```

---

## Step 4: Open Project in VS Code

1. **Open VS Code**
2. **File → Open Folder**
3. **Select the project folder**: `D:\college_nit`
4. **Wait for VS Code to index the project**

---

## Step 5: Run the App

### Method 1: Using Command Palette

1. **Press `Ctrl+Shift+P`** (or `Cmd+Shift+P` on Mac)
2. **Type "Flutter: Select Device"**
3. **Choose your device** (emulator, physical device, or Chrome for web)
4. **Press `Ctrl+Shift+P`** again
5. **Type "Flutter: Run Flutter"** or **"Flutter: Launch Emulator"**

### Method 2: Using Debug Panel

1. **Click on the Debug icon** in the left sidebar (or press `Ctrl+Shift+D`)
2. **Select "Flutter" from the dropdown** at the top
3. **Click the green play button** or press `F5`
4. **Select a device** if prompted

### Method 3: Using Terminal

1. **Open integrated terminal** in VS Code (`Ctrl+`` or `Cmd+``)
2. **Run commands**:
   ```bash
   # Check available devices
   flutter devices
   
   # Run on specific device
   flutter run
   
   # Run on specific device by ID
   flutter run -d <device-id>
   ```

---

## Step 6: Debugging in VS Code

1. **Set Breakpoints**:
   - Click in the gutter (left of line numbers) to set breakpoints
   - Red dots indicate breakpoints

2. **Start Debugging**:
   - Press `F5` or click the green play button
   - App will pause at breakpoints

3. **Debug Controls**:
   - **Continue** (`F5`): Resume execution
   - **Step Over** (`F10`): Execute current line
   - **Step Into** (`F11`): Step into function
   - **Step Out** (`Shift+F11`): Step out of function
   - **Restart** (`Ctrl+Shift+F5`): Restart debugging
   - **Stop** (`Shift+F5`): Stop debugging

4. **Debug Console**:
   - View variables in the Debug panel
   - Use the Debug Console to evaluate expressions

---

## Step 7: Hot Reload and Hot Restart

### Hot Reload (Quick Updates)
- **Press `Ctrl+F5`** or click the hot reload button
- Updates code changes without losing app state

### Hot Restart (Full Restart)
- **Press `Ctrl+Shift+F5`** or click the hot restart button
- Restarts the app with new changes

---

## Step 8: Running Tests in VS Code

1. **Open test file** (e.g., `test/services/auth_service_test.dart`)
2. **Click "Run Test"** above test functions
3. **Or use Command Palette**:
   - `Ctrl+Shift+P` → "Flutter: Run Tests"
4. **Or use terminal**:
   ```bash
   flutter test
   ```

---

## Common VS Code Commands for Flutter

| Action | Windows/Linux | macOS |
|--------|---------------|-------|
| Command Palette | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| Run Flutter | `F5` | `F5` |
| Hot Reload | `Ctrl+F5` | `Cmd+F5` |
| Hot Restart | `Ctrl+Shift+F5` | `Cmd+Shift+F5` |
| Stop | `Shift+F5` | `Shift+F5` |
| Select Device | `Ctrl+Shift+P` → "Flutter: Select Device" | `Cmd+Shift+P` → "Flutter: Select Device" |
| Open Terminal | `Ctrl+`` | `Cmd+`` |

---

## Troubleshooting

### Issue: Flutter SDK not found
**Solution**:
1. Check Flutter installation: `flutter doctor`
2. Set Flutter SDK path in VS Code settings
3. Restart VS Code

### Issue: No devices found
**Solution**:
1. Start an emulator:
   ```bash
   flutter emulators --launch <emulator-name>
   ```
2. Or connect a physical device via USB
3. Enable USB debugging on Android device

### Issue: Android SDK not found
**Solution**:
1. Install Android Studio
2. Install Android SDK through Android Studio
3. Set `dart.androidSdkPath` in VS Code settings

### Issue: Build errors
**Solution**:
```bash
# Clean build
flutter clean

# Get dependencies
flutter pub get

# Try building again
flutter run
```

---

## VS Code Settings (settings.json)

Add these to your VS Code settings for better Flutter development:

```json
{
  "dart.flutterSdkPath": "D:\\flutter",
  "dart.androidSdkPath": "C:\\Users\\YourName\\AppData\\Local\\Android\\Sdk",
  "dart.enableSdkFormatter": true,
  "dart.lineLength": 80,
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll": true
  },
  "[dart]": {
    "editor.defaultFormatter": "Dart-Code.dart-code",
    "editor.formatOnSave": true,
    "editor.selectionHighlight": false,
    "editor.suggest.snippetsPreventQuickSuggestions": false,
    "editor.suggestSelection": "first",
    "editor.tabCompletion": "onlySnippets",
    "editor.wordBasedSuggestions": "off"
  }
}
```

---

## Recommended VS Code Extensions

1. **Flutter** (by Dart Code) - Essential
2. **Dart** (by Dart Code) - Auto-installed with Flutter
3. **Error Lens** - Shows errors inline
4. **Bracket Pair Colorizer** - Better code readability
5. **GitLens** - Enhanced Git capabilities
6. **Pubspec Assist** - Helps with pubspec.yaml

---

## Quick Start Checklist

- [ ] Install Flutter extension in VS Code
- [ ] Configure Flutter SDK path
- [ ] Configure Android SDK path (for Android)
- [ ] Open project folder in VS Code
- [ ] Run `flutter doctor` to verify setup
- [ ] Start an emulator or connect device
- [ ] Press `F5` to run the app

---

## Running the College Management App

Once everything is set up:

1. **Open the project**: `D:\college_nit`
2. **Select device**: `Ctrl+Shift+P` → "Flutter: Select Device"
3. **Run**: Press `F5` or click the play button
4. **Login with demo credentials**:
   - User ID: `2024CS001`
   - Password: `password123`

---

## Additional Resources

- [Flutter VS Code Documentation](https://docs.flutter.dev/development/tools/vs-code)
- [Dart VS Code Extension](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code)
- [Flutter Documentation](https://docs.flutter.dev/)

---

**Happy Coding! 🚀**

