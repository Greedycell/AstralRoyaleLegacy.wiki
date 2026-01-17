# Why do I need to patch the client for battles? (Don't use this wiki page if you're using the official AstralRoyale IPA/APK.)

The client checks the checksum when setting troops, but since we can't recalculate this we have to disable this function.

You need to download [HXD](https://mh-nexus.de/en/downloads.php?product=HxD20) to patch battles inside the libg.so file.

---

# What do I need to patch?

# iOS
# 1.9.1 (iOS)
    Method not known.

# 1.9.2 (iOS)
    Method not known.

# Android
## 1.9.0
    For the following steps you need the apk with version 1.9.0.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset "001C2770" we patch "D0" -> "D1"
        at 001C2AC0: "90" -> "92"
    After that, delete the "x86" folder and keep the "armeabi-v7a" folder.
    You are done! Good luck in the battles!

## 1.9.1
    For the following steps you need the apk with version 1.9.1.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset "001C2770" we patch "D0" -> "D1"
        at 001C2AC0: "90" -> "92"
    After that, delete the "x86" folder and keep the "armeabi-v7a" folder.
    You are done! Good luck in the battles!

## 1.9.2
    For the following steps you need the apk with version 1.9.2.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset "001C27F0" we patch "D0" -> "D1"
        at 001C2B40: "90" -> "92"
    Open the "libg.so" file from "x86" in the "lib" folder in any hex editor. (I used HxD)
        At 0027C140: "74" -> "EB"
        at 0027C660: "14" -> "C0"
        at 002908C0: "75" -> "EB"

## 1.9.3
    For the following steps you need the apk with version 1.9.3.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset "001D0DC0" we patch "D0" -> "D1"
        at 001D1110: "90" -> "92"
    After that, delete the "x86" folder and keep the "armeabi-v7a" folder.
    You are done! Good luck in the battles!