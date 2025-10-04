# Why do I need to patch the client for battles?

The client checks the checksum when setting troops, but since we can't recalculate this we have to disable this function.

You need to download [HXD](https://mh-nexus.de/en/downloads.php?product=HxD20) to patch battles.

---

# What do I need to patch?

    For the following steps you need the apk with version 1.9.2.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset (base 16) "001C27F0" we patch "D0" -> "D1"
        at 001C2B40: "90" -> "92"
    After that, delete the "x86" folder and keep the "armeabi-v7a" folder.
    You are done! Good luck in the battles!