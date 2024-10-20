Beginning in CyberKit 0.0.9 nightly, CyberKit is a drop-in replacement for WebKit (as described in [#30](https://github.com/UInt2048/CyberKit/issues/30)), so special builds of browsers are not necessary to use it.

This tutorial exists for portability to transform a browser built for WebKit (such as all browsers on the App Store before iOS 17.4) and injects CyberKit into it, and for informational purposes about how this works.

If you're on macOS, you can go look at `Tools/MobileMiniBrowser/script_fakesigner.sh` which will automate this process. This code is self-documenting.

To use this tutorial, you will need the built-in macOS commands `ar`, `otool`, and `install_name_tool`, as well as the Homebrew package `ldid`. I believe the Arch Linux packages `ar`, `llvm-otool`, `llvm-install-name-tool`, and `ldid` will also work.

For optimal behavior, you also want the macOS command `codesign` to get the entitlements of the original app (not portable), but this can probably be worked around using eSign on iOS itself. (Currently, the fakesigner script uses *only* a static `script_fakesigner.entitlements` in the script directory.)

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
4. In Terminal, run `otool -l ./Client | grep /System/Library`. This will output all the paths of all system framework dependencies of this app.
5. In my case, we have one dependency (WebKit.framework) from the list in [#30](https://github.com/UInt2048/CyberKit/issues/30) that must be corrected. Run `install_name_tool -change /System/Library/Frameworks/WebKit.framework/WebKit @rpath/WebKit.framework/WebKit ./Client`.
6. This command will emit a warning that the code signature has been invalidated. After correcting necessary dependencies, run `EXEC=./Client; codesign -d --entitlements - --xml $EXEC > bin.entitlements; ldid -S"bin.entitlements" $EXEC; rm bin.entitlements` to get the existing entitlements of the executable and then fakesign with them.
    * Note: This step needs to be corrected to properly merge the existing entitlements with the mandatory CyberKit entitlements.
7. In the Frameworks directory, repeat steps 3-5 for each framework, except the .framework directory is the equivalent of the .app directory. It may be the case that there are many frameworks without any dependencies to change. For Firefox 131.4, only Shared.framework needed to be changed.
8. Finally, while in the Frameworks directory, paste all the copied frameworks here.
9. Now, simply re-compress the .app directory into a DEB or TrollStore IPA file.
    * For a TrollStore IPA, go out to the directory containing the Payload directory of the browser (this must be called Payload) and run `zip -r -y "IPA.tipa" Payload` (you can replace IPA with the desired name of your IPA file)

Note: This tutorial does not change the bundle identifier of the app. Bundle identifiers must be unique, so you will need to uninstall the original app if you do not change it.