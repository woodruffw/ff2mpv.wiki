**IMPORTANT**: Windows support is **second-class**. Feel free to open issues, but be advised that they won't be worked on unless someone else on Windows decides to fix them.

**IMPORTANT**: The Ruby native client does **not** work on Windows. You'll need to use the Python native client, which is included in the steps below and all helper scripts.

**IMPORTANT**: Installation on Chrome is not currently documented. Please contribute documentation if you've done it!

## Prerequisites

You must have Python3, mpv, and git installed on your system. You can check by entering `python --version`, `mpv --version`, `git --version` into a Powershell / Command prompt window.

You can install Python from the [Microsoft store](https://www.microsoft.com/en-us/p/python-38/9mssztt1n39l), or through the [download page](https://www.python.org/downloads/). For mpv, you can install it from the [official releases](https://mpv.io/installation/), Chocolatey, or Scoop. For git, you can install [Git for Windows](https://git-scm.com/download/win). Your author uses Python 3.8 from the store, mpv from scoop and Git Bash for Windows. (Tested on Python 3.6 and 3.7, and it will raise unknown error on Windows, so minimum version SHOULD BE Python 3.8)

After installing Python, install youtube-dl via Python's pip package manager: `python -m pip install youtube-dl` or you can use [yt-dlp](https://github.com/yt-dlp/yt-dlp), and put it in same folder where mpv.exe reside. It will also work.  

## Installing this add-on

1. First, install the add on from AMO (see README)
1. Clone this repository via git: `git clone <repo_url>`. The folder I cloned it into is `C:\Users\thomastay\ff2mpv`
1. Open the Registry Editor through the start menu. Go to `HKEY_CURRENT_USER\SOFTWARE\Mozilla\NativeMessagingHosts` and add a registry key for ff2mpv. The value should be the location of the ff2mpv-windows.json file, for me that is `C:\Users\thomastay\ff2mpv\ff2mpv-windows.json`
1. Check that the registry key is properly installed by running `python check-config-win.py`.

## How it works
When the "Play in MPV" is clicked on the browser, Firefox looks in the registry to find the json file you linked. It then launches ff2mpv.bat, which is a shim file that runs `python ff2mpv.py`. 

## Troubleshooting
- The file launched by Firefox must be a batch file (.bat). A Powershell script (.ps1) will not work.
- If any of the intermediate folders in the registry `HKEY_CURRENT_USER\SOFTWARE\Mozilla\NativeMessagingHosts` does not exist, just create a new registry key, that makes a folder.