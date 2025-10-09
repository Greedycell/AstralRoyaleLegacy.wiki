# (NOTE: THE IPA & APKS ARE IN THIS REPOSITORY'S RELEASES TAB)

If you're hosting locally, use No-IP to make your own dns to connect for this CR private server.
If you're hosting through a VPS, get a domain and importantly use Cloudflare for DDOS protection against hackers and use the domain for this CR private server.
DO NOT USE FREE HOSTING PROVIDERS BECAUSE THEY WILL NOT WORK FOR THIS PLUS THEY DON'T ALLOW PORT FORWARDING.

Android:
-
Client: https://github.com/astralsc/AstralRoyale/releases/download/Clients/astralroyale_1.9.2.apk
You need to download [APK Easy Tool](https://github.com/mkcs121/APK-Easy-Tool/releases/download/v1.60/APK.Easy.Tool.v1.60.Portable.zip) to decompile & recompile the APK.
You need Notepad or any other editing software to change the IP from libgg.config.so.
You need to download the patched [client_globals.csv](https://github.com/fdz6/AstralRoyale/releases/download/client_globals.csv/client_globals.csv) file to patch the client (Skip this if you use the official AstralRoyale APK).

Download the APK Easy Tool to decompile the APK.
Once you install HXD, open that app, import your libg.so/libgg.config.so from your APK's arm folder, click CTRL + F then type "game.clashroyaleapp.com".
Once you search it then you need to change it to your IP but it needs to be the same characters or less. If it is less then clear it with null bytes.
Replace the old client_global.csv file with the new one that is linked here and replace the old one that is in apk/assets/csv_client.
Finally, save the file and delete the file that has a .bak, then delete the x86 folder.
Recompile back to an APK.
Now, you can finally install the APK to your Android device.
---

iOS:
-
Client: https://github.com/astralsc/AstralRoyale/releases/download/Clients/astralroyale_1.9.0.ipa
You need to download [HXD](https://mh-nexus.de/en/downloads.php?product=HxD20) to change the IP.
You need to download the patched [client_globals.csv](https://github.com/fdz6/AstralRoyale/releases/download/client_globals.csv/client_globals.csv) file to patch the client.

Extract it by naming the IPA file's extension to a .zip to be extracted.
Once you do that open the Payload and then open the ClashRoyale.app folder.
Find the file that is exactly named: ClashRoyale.
Open that file into HXD.
Click CTRL + F and search for "game.clashroyaleapp.com"
Once you search it then you need to change it to your IP but it needs to be the same characters or less. If it is less then clear it with null bytes.
Now, save the file and then delete the file named "ClashRoyale.bak".
Replace the old client_global.csv file with the new one that is linked here and replace the old one that is in ipa/res/csv_client (Skip this if you are using the official AstralRoyale IPA).
Finally, compress the Payload file and name it to anything you want but the extension needs to have the .zip renamed to .ipa. (for e.g. examplecr.ipa)
Now, you can sideload it to your iOS device with [Sideloadly](https://sideloadly.io/) or even better if you have a jailbroken device then you probably already know what you're doing to sideload.
---