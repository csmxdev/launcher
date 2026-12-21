# CSM Launcher Pro (CI repo)

- `code.zip`  : source code (no images). Replace this file when code changes.
- `img/`      : scene images (sky.jpg, mount/cliff/lake/fg/sun/moon .png). Copied to `app/src/main/assets/scene/` at build time.
- `.github/workflows/build.yml` : unzips code.zip, adds img/, builds APK -> Actions artifact `debug-apk`.

Release signing (optional) secrets: KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD.
Keep this repo private.
