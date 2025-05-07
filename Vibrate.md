# Vibrate

This Component can be used to trigger default phone vibration, or you can select from a few predefined (“system”) haptics, eg to simulate a button press. 

You also have the ability to script custom haptic effects. You can script freely a haptic effect to suit your gameplay, using either [Apple’s AHAP](https://developer.apple.com/documentation/corehaptics/representing_haptic_patterns_in_ahap_files) JSON file format or, on Android, a custom [csv file](https://en.wikipedia.org/wiki/Comma-separated_values) to describe a custom [VibrationEffect](https://developer.android.com/develop/ui/views/haptics/haptics-apis#vibration_effect_composition).

Since SDK `v1.8.0` the Android platform uses the Android JSON exported from HapticSync instead. This makes it easy to create cross-platform haptic patterns.
https://apps.apple.com/dk/app/hapticsync-vibration-studio/id6743813963