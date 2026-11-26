# Fun Arithmetics

A finger-counting math game for young children. Prop the phone up, pick a game, and
answer by holding up fingers to the front camera. No touching, no reading.

- 👁 **Show**: a number appears (with dots). Hold up that many fingers.
- ➕ **Add**: e.g. `2 + 3`. Hold up the answer.
- ➖ **Subtract**: e.g. `5 − 1`. Hold up the answer.

Answers are always 1 to 10. Hold the right count steady for about a second: the ring
fills, balloons and hearts fly up, and you earn a star. Numbers grow bigger as stars
are earned (up to 5, then 7, then 10).

Tips: palms facing the camera, good light, and both hands in view for answers above 5.
A 🖐️ hint means no hand is seen; 🙌 means the answer needs two hands.

Single `index.html`, hand tracking by [MediaPipe Hands](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker). Everything runs on the device; no video leaves the phone.
