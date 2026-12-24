# Mask Checker

A browser-based image-classification demo using TensorFlow.js and a Teachable Machine image model. It requests webcam access and displays the model's class predictions.

## Run

Open `index.html` from a secure context (HTTPS or localhost) in a modern browser and select **Start**. Allow camera access only if you intend to use the demo. The model and libraries are downloaded from external hosts, so an internet connection is required.

## Privacy and limitations

The browser code performs predictions locally after loading the hosted model, but the page depends on third-party CDN/model hosting. Review those providers' terms and the model's training data. Predictions are not a reliable measure of health or compliance and must not be used for consequential decisions.

The demo currently lacks robust permission-denial handling, camera shutdown controls, and automated tests. Stop the webcam stream when leaving the page in a production-quality implementation.
