# mobile

Android and iOS application testing material for the `mobile` image.

Recommended subfolders:

- `frida/`: Frida scripts (SSL pinning bypass, root detection bypass, tracing)
- `android/`: files pushed to a device or emulator (certificates, small binaries)
- `ios/`: the same for iOS

Tools that run inside the container (frida-tools, objection, apktool, jadx) belong in `nihil-images`; this folder holds what is pushed to a device or passed to those tools.
