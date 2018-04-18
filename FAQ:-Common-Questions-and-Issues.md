## FAQ
### Why is Active Mode off by default?
- The extension can be used in manual mode by using cleanup buttons manually.
- People get annoyed when something gets done without their permission. Example a Self-Destructing Cookies review:
  - >BE CAREFUL
On first run, the Program destroyed all my cookies WITHOUT WARNING and tells me how I can recover it afterwards.
Really? Ridiculous!
- It gives people the chance to choose which domains to keep cookies in the whitelist.
- There's no way to get deleted cookies back at this time; so if the cookies are deleted, they are gone forever.

### Why does the "delay before cleaning" default to 1 minute?
- Consistency. Chrome's Alarm API fires off only after a minute.
- Also, don't want to provide different defaults for different browsers since it is impossible since I have to test for each browser to see if the defaults stick (browser detection is not foolproof).

### Is there a way to turn off notifications?
- Yeah, it's on the settings page. Click the gearbox in the top right of the popup.

### Is there a way to control how long the notifications last?
- Not at this time since Firefox lacks some of the Notification APIs that exists in Chrome.
- While I could do it for Chrome, it would most likely break for Firefox

### Why is there no import from SDC?/Why Cookie AutoDelete doesn't use the native cookie whitelist in Firefox or Chrome?
- The main issue is that there's no API to access those.

### How do I set all cookies to be deleted on browser restart rather than on tab close?
- Add a wildcard * to the greylist.
- Whitelisting still works because the whitelist takes precedence over the greylist so you will see 2 entries for a whitelisted site.

### What do all the cleanup options mean?
| |Cookies that don't correspond to an open tab|Cookies that correspond to an open tab|GreyList|WhiteList|
|---|:---:|:---:|:---:|:---:|
|Normal Cleanup|X|   |   |   |
|Cleanup, include open tabs|X|X|   |   |
|Startup cleanup|X|   |X|   |
|Startup cleanup with "Clean Cookies from Open Tabs on Startup"|X|X|X|   |

### What is the state of the WebExtension API to clean X data?

- [X] Standard HTTP Cookies [(Cookie API)](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/cookies)
- [ ] HTTP Strict Transport Security (HSTS) Pinning (No API, but can set `SiteSecurityServiceState.txt` to read-only in Firefox)
- [ ] Local Shared Objects (Flash Cookies) [(API available, but none to clean by host)](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/browsingData/removePluginData)
- [X] HTML5 Local Storage [(browsingData API, with support for cleaning by host)](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/browsingData/removeLocalStorage)
- [ ] HTML5 IndexedDB [(API available, but none to clean by host)](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/browsingData/DataTypeSet)
- [ ] ServiceWorkers [(API available, but none to clean by host)](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/browsingData/DataTypeSet)

## Issues
### I get a whitelist undefined error in Firefox
- Turn on e10s.
- Turn off contextual identities support in the extension.




