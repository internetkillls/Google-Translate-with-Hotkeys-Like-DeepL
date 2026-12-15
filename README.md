# GTranslate Desktop

GTranslate opens Google Translate in a desktop window with Google and Google Scholar search buttons. On Windows, a keyboard shortcut translates text selected in another app.

![GTranslate on Windows with Google and Google Scholar search buttons](./resources/images/gtranslate-search.png)

## Install from source

Install Git and Node.js with npm. You need internet access to download the build dependencies and use Google Translate.

Open a terminal in the folder where you want to keep the project. Clone the repository and enter its folder.

```sh
git clone https://github.com/internetkillls/Google-Translate-with-Hotkeys-Like-DeepL.git
cd Google-Translate-with-Hotkeys-Like-DeepL
```

If you already have a checkout, open the terminal in the folder containing `package.json`.

### Windows

Run setup from the checkout in PowerShell on Windows x64. The build uses the Windows .NET Framework compiler for the hotkey companion.

```powershell
.\build.ps1 -Setup -InstallHotkey
```

`-Setup` installs the npm dependencies, builds the Windows executables, and opens GTranslate. `-InstallHotkey` starts the companion and adds it to Windows Startup. To set up the desktop app by itself, run `.\build.ps1 -Setup`.

To reopen the app later, double-click `Google Translate.exe` in `Google Translate-win32-x64`. If PowerShell reports that `build.ps1` or `package.json` is missing, enter the checkout folder before running setup.

### macOS

Use a native x64 Node.js installation on Intel Macs or an arm64 installation on Apple silicon.

```sh
bash build.sh
open "build/desktop/Google Translate-darwin-$(node -p 'process.arch')/Google Translate.app"
```

### Linux

Use an x64 or arm64 Node.js installation and run these commands from a graphical desktop session.

```sh
bash build.sh
"./build/desktop/GoogleTranslate-linux-$(node -p 'process.arch')/GoogleTranslate"
```

On macOS and Linux, `bash build.sh build/desktop-next` builds into a new directory. Use that directory in the launch command to run the new copy.

## Translate selected text on Windows

Select text in another app. Hold `Ctrl+Shift`, tap `C` twice within 650 ms, then release the keys. GTranslate opens and translates up to 5,000 characters using the languages selected in Google Translate. The companion copies the selection to the clipboard, and Google Translate processes it online.

Use the **GTranslate Hotkey** tray menu to pause the shortcut or switch to `Ctrl+Shift+F9` twice. Windows reserves the selected combination while the companion is active. To turn off automatic launch, exit the companion and remove the **GTranslate Hotkey** shortcut from your Windows Startup folder.

## Search from GTranslate

The **Google** and **Google Scholar** buttons search the selected text or, when nothing is selected, the text in the source field. Results open in your default browser. The search buttons are available on Windows, macOS, and Linux.

![Windows demo showing selected text translated with the hotkey, then searched in Google and Google Scholar](./resources/images/gtranslate-windows-demo.gif)

## Development

Run `npm test` from the checkout to check search URL routing. On Windows, run `.\build.ps1` with the npm dependencies installed to build the executables.

See the [changelog](./CHANGELOG.md) and [MIT license](./LICENSE).
