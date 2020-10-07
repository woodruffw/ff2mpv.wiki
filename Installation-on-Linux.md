Welcome to the ff2mpv installation instructions for Linux distributions.

This page assumes that you've already installed the addon from [AMO](https://addons.mozilla.org/en-US/firefox/addon/ff2mpv/). If you haven't yet, do it before continuing.

**STOP**: Before following the steps below, consider using the `linux_install.sh` script provided in the repository. Installing with the script should be as simple as:

```bash
$ ./linux_install.sh
```

Only follow the steps below if you have **not** used the install script.

1. Save **either** `ff2mpv` (the Ruby script) **or** `ff2mpv.py` (the Python script) to somewhere on your machine, and **make sure that it's executable.** Both scripts work the same.

2. Copy `ff2mpv.json` into `~/.mozilla/native-messaging-hosts/`.

3. Open `~/.mozilla/native-messaging-hosts/ff2mpv.json` in your preferred editor, and change the `path` field to the path where you saved **either** `ff2mpv` **or** `ff2mpv.py`

4. After that, everything should work.