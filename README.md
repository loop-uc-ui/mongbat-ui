# mongbat-ui

A replacement user interface for the Ultima Online Enhanced Client. It redesigns how the game's windows look and work without modifying the game itself, and you can switch back to the default UI at any time.

## Install

Requires the **Ultima Online Enhanced Client**. The Classic Client does not support custom UIs.

1. Open the [releases page](https://github.com/loop-uc-ui/mongbat-ui/releases) and download the `.zip` file from the latest release (for example, `mongbat-ui-v1.0.0-beta.6.zip`).
2. Open your Ultima Online Enhanced Client installation folder (on Windows, usually `C:\Program Files (x86)\Electronic Arts\Ultima Online Enhanced`).
3. Open the `UserInterface` folder inside it (create it if it does not exist).
4. Extract the zip file into `UserInterface` so that you have `UserInterface\mongbat-ui`. If the game is installed in `Program Files`, Windows may prompt for administrator permission.
5. Launch the game and click **Custom UI** on the login screen.
6. Under **Use Custom UI**, select `mongbat-ui` and click **Okay**.

## Update

Delete the existing `UserInterface\mongbat-ui` folder, then follow the install steps above with the latest release zip. Deleting the old folder first ensures obsolete files are removed.

## Remove

On the login screen, click **Custom UI** and select **Default**. Then delete `UserInterface\mongbat-ui`.

## Reporting Bugs

Report bugs on the [issues page](https://github.com/loop-uc-ui/mongbat-ui/issues) and include:

- The release version you have installed.
- Steps to reproduce, what you expected to happen, and what actually happened.
- A screenshot, if the issue is visual.

Attaching a client log is very helpful:

1. In-game, open **User Settings**, go to the **System** tab, and enable **Write a Log for Bug Reports**.
2. Reproduce the problem. The client writes `logs/lua.log` in its installation folder.
3. Copy `logs/lua.log` before restarting the game (the client overwrites it on every launch).
4. Attach `logs/lua.log` directly to your issue rather than pasting its contents, since it is UTF-16 encoded.
5. Turn **Write a Log for Bug Reports** back off afterward so the log file does not grow continuously.

## License

The UI code in each release is licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for assets excluded from the MIT license (icons, the Inter font, and game client material). No game files are included; you need your own installed copy of the client.

Ultima Online is a trademark of Electronic Arts Inc. This project is not affiliated with or endorsed by Electronic Arts Inc. or Broadsword Online Games.
