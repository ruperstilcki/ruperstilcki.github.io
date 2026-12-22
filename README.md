# ruperstilcki.github.io

Android App Links for KodoPocket ([kodopocket-android](https://github.com/ruperstilcki/kodopocket-android)).

`.well-known/assetlinks.json` lets Android open the card links of KodoPocket
(`https://ruperstilcki.github.io/kodopocket-android/k/#…`, the share QR of a loyalty card) directly in the
app. Android looks for this file only at the root of the domain, so it lives here and not in the app's
own repository.

Fingerprints: the Play app signing key (Play Console → App signing) and the debug key used to build and
test the app locally. `.nojekyll` keeps GitHub Pages from leaving out the `.well-known` folder.
