Before running the app make sure to install the node dependencies under the example app.

```bash
cd example
npm install
```

And that you initialised the git submodule

```bash
git submodule update
```

## Android

Publish to maven local kryptom:

```bash
cd icure-multiplatform-sdk
./gradlew :kryptom:publishToMavenLocal
```

Find the version that you have published

```
ls ~/.m2/repository/com/icure/kryptom
```

And update the version in the `android/build.gradle` file if needed.

Then run the following commands

```bash
npm run build
```
```bash
cd example
npx expo run:android
```

## iOS

Build the kryptom framework

```
npm run updateIosFramework
```

Then run

```bash
npm run build
```
```bash
cd example
npx expo run:ios
```