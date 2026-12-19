<img src="images/icon.png" width="96" alt="Toasty Home Inventory icon: a toasty chip in a house, holding a clipboard">

# Toasty Home Inventory

An iPhone app that builds a home inventory for insurance from photos of your
rooms. Finding the items and reading their labels both happen on the phone:
no account, no server, no ads, no tracking.

**Status: in TestFlight testing, not on the App Store yet.** It will be free, by
[Toasty GPU Labs](https://toastygpu.com). This page describes the app and how
it's built; the source code is private.

| Scan a room | Read a label | See the total |
|---|---|---|
| <img src="images/scan.png" width="260" alt="Scan screen: a kitchen photo with boxes around the refrigerator and other items, 8 of 14 selected"> | <img src="images/label.png" width="260" alt="New item form: brand, model and serial number filled in from a photo of a label"> | <img src="images/home.png" width="260" alt="Home screen: total value, items that need info, and a list of rooms"> |

<sub>Taken in the iPhone simulator, with sample data, a public-domain photo and a
made-up label.</sub>

## What it does

1. **Scan a room.** Take one photo and the app draws boxes around the furniture,
   electronics and appliances it finds. Tick what to keep, or draw a box it missed.
2. **Fill in the details.** Each item starts as a draft with its own cropped photo,
   name and category. Photograph a product label and the app suggests the brand,
   model and serial number for you to confirm.
3. **Export.** Share a zip with a PDF report, a CSV and the photos. Nothing leaves
   the phone until you pick where to send it.

There's also an optional Face ID lock and a one-step "delete all data".

## How it's built

| Part | Choice |
|---|---|
| App | Expo (React Native) and TypeScript |
| Finding items | D-FINE-M, a 44 MB object-detection model, on ONNX Runtime |
| Reading labels | Apple's Vision framework, plus a parser for brand, model and serial |
| Storage | SQLite and photo files in the app's own folder |
| Tests | 500+ unit tests, and Maestro flows on Android devices and the iOS simulator |

### Choosing the detector

I compared about ten open-source models on frames from a home walkthrough video, then
most of them on 16 photos of deliberately messy rooms holding 111 large items.
The answer key was the median count from several AI models, with my corrections.

| Model | Large items found (score ≥ 0.3) |
|---|---|
| **D-FINE-M, trained on Objects365** | **80 %** |
| D-FINE-S, trained on Objects365 | 74 % |
| Small phone models (EfficientDet-Lite, SSD-MobileNet) | 15–26 % |

Showing everything at that score means about 38 boxes a photo, which is too many
to review. So the app pre-ticks confident finds (0.5 and up), shows 0.4–0.5
unticked and drops the rest. That finds 72 % of the large items, with about 22
boxes a photo. It misses things, which is why you can draw your own box.

A scan takes about 1.2 seconds on an iPhone 14 Pro.

### Keeping the privacy promise

A promise is easier to keep when a build fails without it:

- Every pull request is checked for analytics, ads, crash-reporting and
  remote-update packages, and for network calls in the app's code.
- Google's ML Kit was ruled out for label reading because its terms say it sends
  usage metrics.
- On an Android test tablet, the system's traffic counter showed 0 bytes after a
  full test run. The same check on the iPhone release build is still to do.

### Working with AI

Most of the code was written with AI coding agents. I set the spec, make the
product decisions and test on real devices. Each change goes through a pull
request with automated checks, and code changes are also reviewed by a second AI
model.

## Links

- [Privacy policy](https://toastygpu.com/privacy/)
- [Support](https://toastygpu.com/support/)

## Credits

- [D-FINE](https://github.com/Peterande/D-FINE) is by its authors, under the
  Apache License 2.0.
- The kitchen photo in the screenshots is
  [from Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kitchen_renovation_project_floors_finished_microwave_in_walls_painted_blinds_in.JPG),
  by Tomwsulcer (CC0).

© 2026 Toasty GPU Labs. All rights reserved.
