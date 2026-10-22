# Troubleshooting

This page covers known installation, update, engine, plugin, and recovery issues with confirmed remedies.

## Windows asks about SmartScreen

The Windows NSIS installer is not Authenticode-signed. SmartScreen can therefore display a warning for a manually downloaded release. Confirm that the download came from the official [release page](https://github.com/jgassens/ChemDraft/releases), then use Windows’ offered continuation path only if you trust it. This is distinct from the updater: installed releases use a signed update feed and interactive installation.

## The Windows app does not open a web interface

ChemDraft’s Windows desktop shell needs WebView2. It is commonly included with Windows 11. If the application cannot show its interface, install or repair Microsoft Edge WebView2 Runtime, then restart ChemDraft.

## An update download fails or reports a certificate problem

Do not bypass a certificate warning. Check that your system date/time and network interception settings are correct, then retry from **File → Check for Updates…**. If it persists, use **Help → Report a Bug…** and include the exact message. Update mechanisms differ by platform: Sparkle on macOS and the Tauri updater on Windows.

## A local naming or recognition engine is unavailable

Optional engines install only after explicit user action. If you cancel installation, the calling workflow reports that the engine is not installed; it does not substitute a remote service. Retry the operation and accept the host’s installation offer. On Intel Macs, the optional structure-to-name engine is reported as unsupported.

## A plugin package will not install or load

Plugin installation is intentionally fail-closed. Packages are checked for checksum/CRC integrity, manifest validity, compatible API version, worker handshake, and unsafe paths. Re-download a release package from its official source and confirm it targets the installed API; do not unpack or modify the package to bypass a failure. See [Installing and Updating Plugins](Installing-and-Updating-Plugins).

## A headless NMR command cannot find a plugin

The CLI does not trust an external plugin merely because an environment variable points to it. Add the plugin directory to the user trust file, then retry. The trust file is `~/.config/chemdraft/trusted-plugins.json`; use the platform’s normal home-directory path expansion rather than copying that literal path into a Windows command shell. See [NMR Prediction](NMR-Prediction) and [Agent Setup Recipes](Agent-Setup-Recipes).

## Another copy appears to be running

Stable and development builds have separate identifiers and locks. Close the existing instance from the same build before restarting it. A branch build is **ChemDraft (dev)** and should not replace the stable app. See [Installation](Installation).

## Recovering work after a close or crash

Session state is flushed during normal quit and is used for restoration. If you enabled **Ask to save unsaved changes before quitting**, ChemDraft offers Save, Don’t Save, or Cancel for dirty tabs. Saving uses the normal file workflow; Cancel leaves the application open. See [Saving Sessions and Recovery](Saving-Sessions-and-Recovery).

## Next

- [FAQ](FAQ)
- [Report a bug from the Help menu](Home)
- [macOS and Windows differences](macOS-and-Windows-Differences)
