# iOS

Dependency to XCFramework, created through `updateIosFramework` npm script.
Note that this requires the `kryptom` submodule to be initialised.

# Android

For development we can use builds of kryptom published to maven local. For some reason we have to add maven local in
the `example/android/build.gradle` file... It seems like it is not necessary to add it to the `android/build.gradle` 
file for development, however, if in future we use a non-maven-central repository for the publishing of our artifacts
we may need to add the repository configuration also there.