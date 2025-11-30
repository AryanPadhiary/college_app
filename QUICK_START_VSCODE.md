# Quick Start: Run Flutter App in VS Code
## College Management App

## 🚀 Quick Setup (5 Minutes)

### Step 1: Install Flutter Extension
1. Open VS Code
2. Press `Ctrl+Shift+X` to open Extensions
3. Search for **"Flutter"**
4. Click **Install** (this also installs Dart extension)
5. **Reload VS Code**

### Step 2: Open Project
1. In VS Code: **File → Open Folder**
2. Select: `D:\college_nit`
3. Wait for VS Code to load

### Step 3: Run the App

**Option A: Using Debug Panel (Easiest)**
1. Click **Debug icon** in left sidebar (or press `Ctrl+Shift+D`)
2. At the top, select **"Flutter"** from dropdown
3. Click the **green play button** (or press `F5`)
4. Select a device when prompted

**Option B: Using Command Palette**
1. Press `Ctrl+Shift+P`
2. Type: **"Flutter: Select Device"**
3. Choose your device
4. Press `Ctrl+Shift+P` again
5. Type: **"Flutter: Run Flutter"**

**Option C: Using Terminal**
1. Open terminal in VS Code (`Ctrl+``)
2. Run:
   ```bash
   flutter devices
   flutter run
   ```

---

## 📱 Available Devices

You can run on:
- **Chrome** (Web) - Already available ✅
- **Android Emulator** - Need to set up
- **Physical Android Device** - Connect via USB

---

## 🌐 Run on Chrome (Web) - Easiest Option

Since Chrome is already available:

1. **Press `Ctrl+Shift+P`**
2. Type: **"Flutter: Select Device"**
3. Choose **"Chrome (web)"**
4. **Press `F5`** to run

The app will open in Chrome browser!

---

## 📲 Run on Android Device/Emulator

### Option 1: Physical Android Device

1. **Enable USB Debugging** on your Android phone:
   - Settings → About Phone → Tap "Build Number" 7 times
   - Settings → Developer Options → Enable "USB Debugging"

2. **Connect phone via USB**

3. **In VS Code**:
   - `Ctrl+Shift+P` → "Flutter: Select Device"
   - Choose your device
   - Press `F5`

### Option 2: Android Emulator

1. **Install Android Studio** (if not installed):
   - Download: https://developer.android.com/studio

2. **Create Emulator**:
   - Open Android Studio
   - Tools → Device Manager
   - Create Virtual Device
   - Choose a device (e.g., Pixel 5)
   - Download a system image
   - Finish

3. **Start Emulator**:
   ```bash
   flutter emulators --launch <emulator-name>
   ```

4. **In VS Code**: Select the emulator and press `F5`

---

## ⌨️ Essential Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Run/Debug | `F5` |
| Hot Reload | `Ctrl+F5` |
| Hot Restart | `Ctrl+Shift+F5` |
| Stop | `Shift+F5` |
| Command Palette | `Ctrl+Shift+P` |
| Terminal | `Ctrl+`` |

---

## 🔧 Troubleshooting

### "No devices found"
**Solution**: 
- For web: Chrome should be available
- For Android: Install Android Studio and set up emulator

### "Flutter SDK not found"
**Solution**:
1. Press `Ctrl+Shift+P`
2. Type: "Flutter: Change SDK"
3. Enter path: `D:\flutter` (or your Flutter path)

### App won't run
**Solution**:
```bash
flutter clean
flutter pub get
flutter run
```

---

## ✅ Test the App

Once running:
1. **Login Screen** should appear
2. **Use demo credentials**:
   - User ID: `2024CS001`
   - Password: `password123`
3. **Explore the app**:
   - Dashboard
   - Fees
   - Registration
   - Hostel
   - Attendance

---

## 🎯 Recommended: Start with Chrome

Since Chrome is already set up, start there:

1. `Ctrl+Shift+P` → "Flutter: Select Device" → **Chrome**
2. Press `F5`
3. App opens in browser!

Later, you can set up Android emulator for mobile testing.

---

## 📚 More Help

- Full guide: See `VSCODE_SETUP.md`
- Flutter docs: https://docs.flutter.dev/development/tools/vs-code

**Ready to code! 🚀**

