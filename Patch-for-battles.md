# Why do I need to patch the client for battles? (Don't use this wiki page if you're using the official AstralRoyale IPA/APK.)

The client checks the checksum when setting troops, but since we can't recalculate this we have to disable this function.

You need to download [HXD](https://mh-nexus.de/en/downloads.php?product=HxD20) to patch battles inside the libg.so file.

---

# What do I need to patch?

# 1.9.0 (Android)
    For the following steps you need the apk with version 1.9.0.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset (base 6) "001C2770" we patch "D0" -> "D1"
        at 001C2AC0: "90" -> "92"
    After that, delete the "x86" folder and keep the "armeabi-v7a" folder.
    You are done! Good luck in the battles!

# 1.9.0 (iOS)
    For the following steps you need the apk with version 1.9.0.

    Open the "Clash Royale" file from "Clash Royale.app" in the "Payload" folder in any hex editor. (I used HxD)
        At the offset (base 6) "1000215D4" we patch "80" -> "81"
        at 001C2AC0: "90" -> "92"
    You are done! Good luck in the battles!

# 1.9.1
    For the following steps you need the apk with version 1.9.1.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset (base 6) "001C2770" we patch "D0" -> "D1"
        at 001C2AC0: "90" -> "92"
    After that, delete the "x86" folder and keep the "armeabi-v7a" folder.
    You are done! Good luck in the battles!

# 1.9.2
    For the following steps you need the apk with version 1.9.2.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset (base 16) "001C27F0" we patch "D0" -> "D1"
        at 001C2B40: "90" -> "92"
    After that, delete the "x86" folder and keep the "armeabi-v7a" folder.
    You are done! Good luck in the battles!

# 1.9.3
    Method not known.

# 2.0.0
    Method not known.