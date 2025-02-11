# Dorm entry: guided enrolment

## The problem

Opens a residence hall door for enrolled students and logs who came in. Late at night the lobby is dark. Check the minimum light your tablet needs and add a lamp rather than lowering the threshold.

## What this does

A guided capture screen that coaches the resident into a good enrolment photo before saving them.

`EnrolActivity` extends the SDK's `FaceCaptureActivity`, which shows an oval overlay, coaches the person and auto-captures when the face is acceptable. The result panel asks for a name and a room no., then `FaceGallery.enroll` applies the quality and duplicate checks.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

## Try it

`app/libs/` needs the FaceOnLive aar (plus the capture module for the guided screen); it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Use a physical device; liveness needs a real camera. Tap *Start enrolment*, follow the oval, then fill in the name and the room no. on the review panel.

## FAQ

**What about visitors?**
Enrol them with a short-lived note field and delete them at the end of the visit. There is no built-in expiry, so schedule it.

**Can I theme the capture screen?**
The overlay and coach text are the SDK's, but the review panel is your own layout, so most of the look is yours.

## More from FaceOnLive

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent. More on-device and server SDKs are at https://solutions.faceonlive.si.
