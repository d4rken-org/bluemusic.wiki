# Frequently Asked Questions (FAQ)

## General Questions

### Free vs Pro

The core functionality is free.
A Pro version with additional features is available via in-app purchase on Google Play or sponsorship on GitHub.

| Feature | Free | Pro |
|---------|------|-----|
| Volume Management | ✓ | ✓ |
| Number of Devices | 2 | Unlimited |
| Autoplay | ✗ | ✓ |
| Launch Apps | ✗ | ✓ |
| Volume Lock | ✗ | ✓ |
| Rate Limiting | ✗ | ✓ |
| Show Home Screen | ✗ | ✓ |

### Upgrading to Pro

* Google Play: Buy the in-app purchase or the subscription.
* GitHub (FOSS Version): Click the "Sponsor" button in the app and become a sponsor (you pick how much).

### Restoring Pro

* Google Play: Use the same Google account as you bought the app on.
* GitHub (FOSS Version): Press the "Sponsor" button again and then just return to the app.

## Troubleshooting

### BVM isn't working at all

1. Check that the app is enabled in Settings → Devices
2. Ensure you've granted all required permissions
3. Try disconnecting and reconnecting your Bluetooth device
4. Check if battery optimization is preventing BVM from running

### Volumes aren't being restored

1. Make sure you've configured volumes for the device (tap device → toggle volume types)
2. Check the reaction delay setting (default 4 seconds)
3. Verify the device shows as "managed" in BVM
4. Try enabling "Nudge Volume" for the device

### The app keeps stopping/crashing

1. Make sure you're on the latest version
2. Try clearing app data and reconfiguring
3. Check for conflicts with other Bluetooth apps
4. Record a debug log and report the issue

### Volume changes are too slow

Adjust the timing settings for your device:
- **Reaction Delay**: Time before BVM acts (default 4s)
- **Adjustment Delay**: Time between volume changes (default 250ms)
- Lower these values for faster response

## Known Issues & Limitations

### Android-Specific Limitations

- Some Android versions prevent apps from showing the home screen
- Volume UI might not show on some devices when BVM makes changes
- Notification/ringtone volumes require special permissions on Android 7+

### Device-Specific Issues

- Some car stereos report as multiple devices
- Hearing aids may have limited volume control
- Some devices don't support separate notification volumes

### General Limitations

- Cannot control system-wide Bluetooth volume limit
- Cannot bypass Android's absolute volume feature
- May conflict with other Bluetooth management apps

## Privacy & Security

### Does BVM collect any data?

No. BVM is privacy-focused and doesn't collect, transmit, or sell any user data. It's also open-source so you can verify this yourself.

### Is my device information safe?

Yes. All device configurations are stored locally on your device. Nothing is sent to any servers.