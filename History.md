I started to code this app when I was barely able to add two EditText fields, get their values and sum them together: I was completely new to Android and Java development.
My test device was an old and modded Android 4.0.3 phone.
I started making this app for personal use: my parents and my relatives are big burraco's players.
The very first version of the app was a single Activity with some fields and a button to add points.
There wasn't a check on the user's input: crashes of the app were around the corner.

I shared the APK with my family and collected their feedback on how to improve the app.

I published the app in the Google Play Store one year later.

I learned a lot by trial and error: once I published an update that crashed the whole app. It was quite difficult to recover the situation as fast as I can.

Later the app expanded to support more devices, new Android releases and added a lot of new modes and features. There wasn't a plan and the app always lacked of an architectural structure that could help maintain and improve the code.

The core of the app, the calculation of the points, still uses the old code from a 16 years old me without any knowledge about Android. Variable names are really bad, but it still works.

The 3 and 4 players mode are just a "copy" of the code of the 2 players mode with some differences: another bad way of doing things.

I learned a lot from this project and my following code projects are written better, have a full documentation, use versioning, modularized architecture and easy to read code. But I wouldn't code like that if I didn't make mistakes and explore boundaries with Points Buraco.

Probably, from a developer perspective, the app should be rewritten from scratch but from the user perspective it is the best buraco scorekeeper on Android with a lot of features and a captivating UI.

I don't have time and will to rewrite the app from scratch: maybe I still love to find the 16yo myself inside the code.