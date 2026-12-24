# Mask Checker

A browser-based image-classification demonstration built with TensorFlow.js and a Teachable Machine image model. It requests webcam access and displays the model's class predictions in the page.

## Run locally

1. Serve the repository over HTTPS or from `localhost`.
2. Open `index.html` in a modern browser.
3. Select **Start** and grant camera permission if you want to use the demo.

The page downloads TensorFlow.js, the Teachable Machine image library and the model hosted at the URL configured in `index.html`. An internet connection is required.

## How it works

1. The browser loads the hosted model and its metadata.
2. The page requests access to the webcam.
3. Frames from the webcam are passed to the model in the browser.
4. The page displays the predicted class labels and confidence values.

## Privacy, safety and limitations

Predictions are generated in the browser after the model is loaded. The app depends on external CDN and model hosting, so review those providers' terms and the model's provenance before use.

This is an educational demonstration, not a medical, safety or compliance tool. Predictions may be wrong and must not be used for consequential decisions.

The current implementation has no explicit camera stop control, limited handling for camera/model loading failures, and no automated tests. The webcam loop continues after **Start**; close or reload the page to end the session. These areas should be addressed before a broader deployment.

## Project files

- `index.html` — page markup, model loading, webcam loop and prediction display.
- `style.css` — basic page styling.
