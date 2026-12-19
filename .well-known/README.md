# Android App Links (`assetlinks.json`)

`assetlinks.json` already has the correct package name (`com.musicmemo.music_memo`)
and the `/join` intent filter is in `android/app/src/main/AndroidManifest.xml`
with `android:autoVerify="true"`.

The SHA-256 certificate fingerprint is still a placeholder because no Android
release/Play App Signing certificate exists yet. Replace
`PLACEHOLDER:REPLACE_WITH_YOUR_DEBUG_OR_RELEASE_SHA256_FINGERPRINT` before an
Android release with the fingerprint(s) from the signing certificate:

```bash
# Local upload/release keystore
keytool -list -v -keystore /path/to/upload-keystore.jks -alias <alias> \
  | grep 'SHA256:'

# Or Play Console → App integrity → App signing → SHA-256 certificate fingerprint
```

Add every fingerprint that signs installed builds (play app signing + upload
key if you install upload-signed builds) as separate strings in
`sha256_cert_fingerprints`, commit in the `musicmemo-site` repo and deploy to
`https://musicmemo.app/.well-known/assetlinks.json`.
