# building the signed apk

you dont need android studio on your pc to build this app. the repo already includes `.github/workflows/build-apk.yml`.

## required github actions secrets
if you fork this repo and want your own signed release apk, add these 4 secrets under **Settings -> Secrets and variables -> Actions -> Secrets**:
- `GMATE_KEYSTORE_BASE64` (base64 encoded `.jks` keystore file)
- `GMATE_KEYSTORE_PASSWORD`
- `GMATE_KEY_ALIAS`
- `GMATE_KEY_PASSWORD`

once those secrets are added, pushing to `main` or running the workflow manually builds the minified and signed apk and uploads it as an artifact.
