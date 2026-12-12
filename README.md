# KeepOrCut

An iOS prototype for clearing out a camera roll. You label a few photos Keep, Maybe or Delete, and the app predicts a label for the next one from the photos you have already judged. All of it runs on the phone.

## How it works

1. **Pick photos.** `PhotosPicker` loads up to 200 images from the library.
2. **Embed.** Each photo is turned into a feature print with Apple Vision (`VNGenerateImageFeaturePrintRequest`).
3. **Predict.** A k-nearest-neighbors classifier (k = 7) compares the current photo's feature print with every labelled one. Each neighbor votes for its label with a weight of 1 / distance, and the share of the winning label is shown as the confidence.
4. **Label.** Tapping Keep, Maybe or Delete adds the photo to the labelled set, so later predictions improve as you go.

| File | Role |
|---|---|
| `EmbeddingEngine.swift` | Builds a Vision feature print from a `UIImage` and measures the distance between two of them. |
| `TriageClassifier.swift` | The distance-weighted k-NN vote. |
| `ContentView.swift` | The SwiftUI screen: picker, photo, prediction and label buttons. |

## Build and run

Open `KeepOrCut.xcodeproj` in Xcode and run the `KeepOrCut` scheme on an iPhone. Tap **Pick Photos**, choose a batch, and start labelling.

## Status

A one-screen prototype built to try on-device learning from a handful of labels. Labels live in memory for the session, nothing is deleted from the library yet, and there is no evaluation of how accurate the predictions are. Those are the next steps if I pick it back up.
