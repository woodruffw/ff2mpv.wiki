**IMPORTANT**: Windows support is **second-class**. Feel free to open issues, but be advised that they won't be worked on unless someone else on Windows decides to fix them.

**IMPORTANT**: The Ruby native client does **not** work on Windows. You'll need to use the Python native client, which is included in the steps below and all helper scripts.


## Prerequisites

You must have Python3, mpv, and git installed on your system. You can check by entering `python --version`, `mpv --version`, `git --version` into a Powershell / Command prompt window.

You can install Python from the [Microsoft store](https://www.microsoft.com/en-us/p/python-38/9mssztt1n39l), or through the [download page](https://www.python.org/downloads/). For mpv, you can install it from the [official releases](https://mpv.io/installation/), Chocolatey, or Scoop. For git, you can install [Git for Windows](https://git-scm.com/download/win). Your author uses Python 3.8 from the store, mpv from scoop and Git Bash for Windows. (Tested on Python 3.6 and 3.7, and it will raise unknown error on Windows, so minimum version SHOULD BE Python 3.8)

After installing Python, install youtube-dl via Python's pip package manager: `python -m pip install youtube-dl` or you can use [yt-dlp](https://github.com/yt-dlp/yt-dlp), and put it in same folder where mpv.exe reside. It will also work.  

## Installing this add-on


### Firefox
1. First, install the add on from AMO (see README)
1. Clone this repository via git: `git clone <repo_url>`. The folder I cloned it into is `C:\Users\thomastay\ff2mpv`
1. Open the Registry Editor through the start menu. Go to `HKEY_CURRENT_USER\SOFTWARE\Mozilla\NativeMessagingHosts` and add a registry key for ff2mpv. The value should be the location of the ff2mpv-windows.json file, for me that is `C:\Users\thomastay\ff2mpv\ff2mpv-windows.json`
1. Check that the registry key is properly installed by running `python check-config-win.py`.

### Chrome
1. Install the extension from the Chrome store
1. Clone this repository via git: `git clone https://github.com/woodruffw/ff2mpv`. Recommended to clone in your home folder `C:\Users\[YOUR USER NAME]`. An easy way to do this from powershell is by using the `$HOME` variable. You can use this command in your powershell `cd $HOME && git clone https://github.com/woodruffw/ff2mpv`
1. Open the Registry editor (win + r and type regedit in the popup window). Go to `Computer\HKEY_CURRENT_USER\SOFTWARE\Google\Chrome\NativeMessagingHosts`
1. Create a new key and call it `ff2mpv`. The value for the for the key should be the full path for the `ff2mpv-windows.json` file. If you cloned it in your home folder, it should be something like `C:\Users\[YOUR USER NAME]\ff2mpv\ff2mpv-windows.json`
1. Modify your `ff2mpv-windows.json`. Open the file and replace the `allowed_extensions` with `allowed_origins` like in the example below

```
{
    "name": "ff2mpv",
    "description": "ff2mpv's native manifest",
    "path": "ff2mpv.bat",
    "type": "stdio",
    "allowed_origins": [
       "chrome-extension://ephjcajbkgplkjmelpglennepbpmdpjg/"
    ]
}
```

**IMPORTANT**: Due to incompatibility issues with `allowed_origins` in Firefox, it is not possible to use the same `ff2mpv-windows.json` file for both browsers. However, you can enable the extension to work with both browsers by copying `ff2mpv-windows.json` and modifying the copy as described in the Chrome instructions. You can have something like `ff2mpv-windows.json` for Firefox and `ff2mpv-windows-chrome.json` for Chrome. Just make sure to use the correct name in the registry keys.

## How it works
When the "Play in MPV" is clicked on the browser, Firefox looks in the registry to find the json file you linked. It then launches ff2mpv.bat, which is a shim file that runs `python ff2mpv.py`. 

## Troubleshooting
- The file launched by Firefox must be a batch file (.bat). A Powershell script (.ps1) will not work.
- If any of the intermediate folders in the registry `HKEY_CURRENT_USER\SOFTWARE\Mozilla\NativeMessagingHosts` does not exist, just create a new registry key, that makes a folder.