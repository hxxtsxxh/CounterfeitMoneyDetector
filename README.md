<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="Counterfeit Detector Android app: a prototype that captures a bill, estimates measurements and bundles a TFLite model. Fork of zanebraunstein/CounterfeitMoneyDetectorV2.0" src=".github/readme/hero-light.svg" width="100%">
</picture>

> [!NOTE]
> **This is a fork.** The original is **[zanebraunstein/CounterfeitMoneyDetectorV2.0](https://github.com/zanebraunstein/CounterfeitMoneyDetectorV2.0)**, and every commit here comes from upstream. I keep it alongside my [model notebook](https://github.com/hxxtsxxh/Counterfeit-Money-Detector-Model) because the two were built as one Sonoma Hacks project in February 2023 ([demo video](https://youtu.be/xMRHTlZvz2o)).

## What it is

An Android app (Java) meant to take a photo of a banknote, turn it into the six measurements the classifier expects (length, left and right edge widths, top and bottom margins, diagonal) and run a TensorFlow Lite model on the device.

## Status: hackathon prototype

- **Capture works:** the home screen opens the camera or the gallery ([`CameraActivity`](app/src/main/java/com/example/counterfeitmoneydetector/CameraActivity.java), [`GalleryActivity`](app/src/main/java/com/example/counterfeitmoneydetector/GalleryActivity.java)) and shows estimated measurements.
- **Measurements are placeholders:** `calculateDimensions()` derives them from the image size with a fixed scale factor rather than detecting the bill's edges.
- **Inference is not wired up:** a model ships in [`app/src/main/assets/model.tflite`](app/src/main/assets/model.tflite) and `TestActivity` runs it with a 1×6 input through the TFLite `Interpreter`, but the result screen's prediction code is commented out.

## Build

Open the project in Android Studio and run the `app` module (compile/target SDK 33, min SDK 24).

## Stack

Java · Android SDK · TensorFlow Lite (`tensorflow-lite` 2.11) · Gradle
