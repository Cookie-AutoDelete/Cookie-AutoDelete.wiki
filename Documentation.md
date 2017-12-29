## Settings
### Enable Automatic Cleaning
- Disabled: Extension can be used manually with the popup buttons.
- Enabled: Automatic Cleaning happens on tab close and well as browser restart.

### Delay
- Delay before the automatic clean after tab close
- Useful for those accidental tab closes

### Log Total Number Of Cookies Deleted
- Keeps track of how many cookies are deleted
- This is shown only in the Welcome Screen of the settings

### Show Number of Cookies for that Domain
- Detects how many cookies does that domain store in the browser icon

### Show Notification After Cookie CleanUp
- Show a notification about how many cookies were deleted and for which domains

### Clean Cookies from Open Tabs on StartUp
- Delete cookies from long lasting tabs on startup
- Useful for pinned tabs. Ex. Google Calendar is pinned and open but other `google.com` cookies will not be deleted since the Google Calendar tab is open unless this option is enabled.

### Enable Support for Firefox's Container Tabs (Firefox Only)
- Enables whitelist and cleaning support for Firefox's Container Tabs
- Due to a bug in FF 55, 2.X.X+ will work with this setting ON in FF 56+
- Use 1.X.X for Firefox versions less than 56.

### Enable Localstorage Support
- Currently supported in Firefox 58+


## List of Expressions
### Enter Expression
- Enter expressions in this format:
  - `google.com` -> keep cookies only from google.com
  - `*.google.com` -> keep cookies from google.com and subdomains (Ex. `calendar.google.com`, `a.b.c.d.google.com`)