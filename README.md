# Last Command: updates

The game reads `version.json` here to tell players about a new version, and "Update Now"
downloads the Windows exe from `files/` (split into parts under GitHub's 100 MB file limit),
joins them and checks the SHA-256 before installing. No source code lives here.

## Download by hand

Download every file in `files/` and join them in order. In PowerShell, in that folder:

    cmd /c copy /b LastCommand.exe.000+LastCommand.exe.001 LastCommand.exe

Check the result with `Get-FileHash LastCommand.exe` against `sha256` in version.json.
The exe is built from the official Godot 4.8 export template and is not code-signed, so
Windows SmartScreen asks you to confirm ("More info", then "Run anyway").
