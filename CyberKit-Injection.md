Beginning in CyberKit 0.0.9 nightly, CyberKit is a drop-in replacement for WebKit (as described in [#30](https://github.com/UInt2048/CyberKit/issues/30)), so special builds of browsers are not necessary to use it.

Here's a tutorial of how you take a browser built for WebKit (such as all browsers on the App Store before iOS 17.4) and inject CyberKit into it.

This tutorial requires the built-in macOS commands `ar`, `codesign`, `objdump`, and `install_name_tool`, as well as `ldid` from Homebrew. Portability to other operating systems is unknown at this time.

First, we need to get the CyberKit frameworks:
1. You need to find the .app of MobileMiniBrowser for your iOS version.
    * From a rootful .deb file, you can use `ar -x` followed by the path to the DEB to get the archives (warning: extracts to current directory), and then extract the archive called data, usually `data.tar.xz`, and you can find the .app in Applications.
    * From a TrollStore IPA file, you can simply change the extension to zip and unzip it, and you can find the .app in Payload.
2. While this bundle may appear to be a file on macOS, it's really a directory. Right click and select Show Package Contents to open it.
3. Open Frameworks, and copy everything except MobileMiniBrowser.framework.

Next, we need to correct the dependencies of the app's executable and existing frameworks:
1. You'll need an IPA of the browser. See this tutorial if you don't know how to do this: https://www.reddit.com/r/LegacyJailbreak/wiki/guides/crackingapps#wiki_ios_11-15_instructions. In this case, I used Firefox 131.4, decrypted on iOS 16.2.
2. Rename the extension of the IPA to zip, and open the .app directory inside Payload.
3. Find the executable (same name as the .app directory but with no extension). From this point on, I will assume its path is `./Client`.
4. In Terminal, run `objdump -p ./Client | grep /System/Library`. This will output all the paths of all system framework dependencies of this app.
5. In my case, we have one dependency (WebKit.framework) from the list in [#30](https://github.com/UInt2048/CyberKit/issues/30) that must be corrected. Run `install_name_tool -change /System/Library/Frameworks/WebKit.framework/WebKit @rpath/WebKit.framework/WebKit ./Client`.
    * Note: This command will emit a warning that the code signature has been invalidated. Theoretically, you could run something like `codesign -d --entitlements - --xml ./Client > bin.entitlements` to get the entitlements, and then `ldid -S"bin.entitlements" ./Client` to fakesign with them, but since we are jailbroken and fakesigning anyways, this is not important.
6. In the Frameworks directory, repeat steps 3-5 for each framework, except the .framework directory is the equivalent of the .app directory. It may be the case that there are many frameworks without any dependencies to change. For Firefox 131.4, only Shared.framework needed to be changed.

7. Finally, while in the Frameworks directory, paste all the copied frameworks here.
8. Now, simply re-compress the .app directory into a DEB or TrollStore IPA file.
    * For a TrollStore IPA, go out to the directory containing the Payload directory of the browser (this must be called Payload) and run `zip -r -y "IPA.tipa" Payload` (you can replace IPA with the desired name of your IPA file)

Note: This tutorial does not change the bundle identifier of the app. Bundle identifiers must be unique, so you will need to uninstall the original app if you do not change it.