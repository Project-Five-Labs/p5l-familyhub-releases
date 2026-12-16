# p5l-familyhub-releases

Official over-the-air update releases for the Project Five Labs FamilyHub Android app.

- `manifests/familyhub/stable.json`: the current release (package, versionName, versionCode, minimumVersionCode, APK URL, size and SHA-256, source commit).
- `manifests/familyhub/stable.sig`: base64 ECDSA P-256 (SHA256withECDSA) signature over the exact bytes of `stable.json`, key id `p5l-familyhub-001`.
- APKs are attached to GitHub Releases tagged `familyhub/vX.Y.Z`.

FamilyHub checks this manifest, verifies the signature, the APK's size and SHA-256, its package and version, and that it is signed with the same certificate as the installed app before Android asks to install it. Paired phones get the verified update from the household tablet over the encrypted local link.

Releases are published with `tools/Publish-FamilyHub.ps1` in the FamilyHub repository. Do not edit the manifest by hand: any change breaks its signature and the app will refuse it.