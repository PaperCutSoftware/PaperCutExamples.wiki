A PaperCut MF integration (e.g. a [custom sync and auth](https://github.com/PaperCutSoftware/CustomSynAndAuthentication) module) often needs installation on the application server and creating an installation script, or standalone installer, can save your support team a lot of time and frustration. This tip will help you write more a more robust installer.

During installation, the location of  PaperCut MF's installation directory is often needed.  The usual default is c:\Program Files\PaperCut MF, but it's not guaranteed. Luckily PaperCut MF writes the final location in the Windows registry, under the key `HKLM:\HKEY_LOCAL_MACHINE\SOFTWARE\PaperCut MF`. Here is an example PowerShell snippet that allows you to recover the InstallPath value.

```pwsh
(Get-ItemProperty -Path "HKLM:\HKEY_LOCAL_MACHINE\SOFTWARE\PaperCut MF").InstallPath

```
So for example you can use this approach:

```pwsh
$ip=(&Get-ItemProperty -Path "HKLM:\HKEY_LOCAL_MACHINE\SOFTWARE\PaperCut MF").InstallPath

copy-item .\my-connector  "$ip\server\custom"

```

This allows you to update the PaperCut MF installation directory, or configure your integration if it needs the value at runtime.

This information also applies to PaperCut NG as well. Just make the obvious changes.

If you have any questions about PaperCut's integration platforms, please contact us at [integration-dev-support@papercut.com](mailto:integration-dev-support@papercut.com). Remember that we also have Google groups where you can ask questions, just email us for more information.