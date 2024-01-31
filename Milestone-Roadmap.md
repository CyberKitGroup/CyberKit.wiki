The goal of this page is to provide a more detailed overview of remaining tasks before a release than milestones.

This page does NOT list duplicates.

There may not always be information here pertaining to the next release, and there may or may not be information about previous releases here.

## v0.0.9 alpha

### Timeline to release

Release timeline is a priority. While #30 would be great, it will NOT be solved by v0.0.9 alpha, and attempts to solve it should be rolled back.

The timeline is simple: make sure #26 is gone before release, determine if #14 is present in the resulting build, and get this release out.

### Full overview

#### Newly completed tasks
* Updated WebKit from 7616.1.12 branch to 7617.1.4 branch
* Updated user agent
* Automatic jetsam configuration and rootless support (you may deconfigure legacy jetsam configuration)
* Fix crash on pressing shift key (#3) and when using a file picker (#19)
* Fix crash preventing use on iOS 14.0 (#22)

#### Likely binding tasks with indeterminate completion
* Some websites get stuck loading (don't load all page data) or load too slow (#26)

#### Likely nonbinding tasks with indeterminate completion
* Crash on login in Fennec (#14)

#### Likely nonbinding tasks that will remain incomplete
* Extremely slow loading on iOS 13 (#12)
* MobileMiniBrowser doesn't work correctly on iOS 12 (#15)
* Some sites that load on scrolling crash on iOS 13 (#16)
* Websites that use WebSocket video streaming (i.e PiKVM) keep refreshing every few seconds (#27)
* CyberKit doesn't open from the Safari Share Sheet Menu if you don't open CyberKit app first (#28)
* Enhancement: Adblock integration (#29)