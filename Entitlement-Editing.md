This tutorial is only for the TrollStore IPA releases of CyberKit, so it only works on iOS 14 and above.

You only want to do this if you're trying to fix an entitlement-related issue with CyberKit.

1. Install TrollSign from https://github.com/AppInstalleriOSGH/TrollStoreIPAs/blob/main/TrollSign.ipa
2. Get the IPA file from the releases. You may need to change the extension to .zip on another device to get it in Files.
3. If the extension is .zip, open in Filza to fix the extension, and save it to Files.
4. Select the IPA file in TrollSign and wait for it to extract.
5. You will see an editable text field. Perform the appropriate modifications.
6. Click set entitlements and wait for it to save.
7. The modified IPA file will be available in /var/mobile. Install it with TrollStore.