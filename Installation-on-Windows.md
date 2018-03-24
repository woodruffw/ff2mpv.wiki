**IMPORTANT**: This addon has not been tested on Windows, and is not guaranteed to work. Issues requesting support for Windows will be closed, but PRs will be accepted.

Some starting steps:

[Native manifest locations on Windows.](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Native_manifests#Manifest_location)

A possible Windows native manifest:

```json
{
    "name": "ff2mpv",
    "description": "ff2mpv's external manifest",
    "path": "C:\\python3.exe ff2mpv.py",
    "type": "stdio",
    "allowed_extensions": ["ff2mpv@yossarian.net"]
}
```