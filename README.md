# Velo — Generate Documents

**Turn one Excel sheet and one template into hundreds of ready documents in seconds. 100% offline and private.**

Velo is a desktop app for macOS and Windows. You give it an Excel sheet (or a JSON file) and a template with placeholders such as `<<Name>>`, and it creates one document for every row: certificates, contracts, offer letters, invoices, badges, notices, client letters, and so on.

Everything happens on your computer. Your files are never uploaded anywhere, so it works for personal data that GDPR or company policy keeps off online tools.

> **Download:** go to [**Releases**](../../releases/latest) and pick the file for your computer (see [Which file do I need?](#which-file-do-i-need)).

---

## What it can make

| Transformation | You give it | You get |
|---|---|---|
| **Word documents from Excel** | Excel sheet + Word template (`.docx` or `.doc`) | One Word document per row |
| **PDF documents from Excel** | Excel sheet + Word template | One PDF per row |
| **PowerPoint from Excel** | Excel sheet + PowerPoint template | One presentation per row |
| **Email drafts from Excel** | Excel sheet + email template (`.eml` or `.docx`) | One email draft (`.eml`) per row, to check and send from your own mail app |
| **Word documents from JSON** | JSON file + Word template | One Word document per record |
| **JSON from Excel** | Excel sheet | One `.json` file with all rows, column headers as keys |

Velo never sends email itself: it only writes drafts that you open in your mail app.

## Features

- **Four simple steps** for every transformation: Data → Template → Output → Generate.
- **Placeholders** written as `<<Column name>>`, matching the header row of your sheet. Formatting is kept: the value takes the font and style of the placeholder.
- **Match report** before you start: shows which placeholders found a column, and suggests fixes for near misses ("Did you mean `<<Name>>`?").
- **Sheet picker and row range**, so you can use any sheet and only the rows you need.
- **File names from your data**, built from up to three columns in the order you choose.
- **Separate files or one ZIP**, and a rule for files that already exist.
- **Preview** of the first document before generating.
- **Live log, progress and cancel**: a ✓ / ✗ line per document; finished files are kept if you cancel.
- **Results report** listing every row that failed and why.
- **History**: every run is saved and can be run again.
- **Light and dark theme**, built-in Help with screenshots on every step, and sample files to try it out.
- **Nothing else to install**: Velo brings its own Java runtime. Microsoft Office is not required (when Word is installed, Velo can use it to make PDFs that look exactly like in Word; otherwise it uses its built-in converter).

## Which file do I need?

Open the [latest release](../../releases/latest) and download one file:

| Your computer | File |
|---|---|
| Mac with Apple Silicon (M1 or later), macOS 12 or later | `Velo-<version>-macos-arm64.dmg` |
| Windows 10 (22H2) or Windows 11, 64-bit — installer | `Velo-<version>-windows-x64.msi` |
| Windows 10 / 11, 64-bit — portable, no installation | `Velo-<version>-windows-x64-portable.zip` |

Not sure which Mac you have? Apple menu → **About This Mac**: "Chip: Apple M…" means Apple Silicon. Macs with an Intel processor are not supported yet.

Windows 11 on ARM runs the 64-bit Windows version through Windows' built-in emulation.

Each release also lists the **SHA-256** checksum of every file, so you can check that the download is complete and unchanged.

## Install

### macOS

1. Open the `.dmg` file and drag **Velo** onto **Applications**.
2. The first time, open it with a right-click (see below). After that it opens normally.

**"Velo cannot be opened" or "is damaged".** Test builds are not yet notarized by Apple, so macOS blocks the first launch. Either:

- In Finder, right-click (or Control-click) **Velo** → **Open**, then click **Open** again in the dialog. On macOS 15 and later, if there is no Open button, go to **System Settings → Privacy & Security** and click **Open Anyway**.
- Or run this in Terminal once, after copying the app to Applications:

  ```bash
  xattr -dr com.apple.quarantine "/Applications/Velo.app"
  ```

The first time Velo uses Microsoft Word (for example to make PDFs), macOS asks for permission to control Word. Click **OK**.

### Windows — installer (`.msi`)

1. Double-click the `.msi`. No administrator rights are needed; Velo installs for your user only and adds a Start menu entry.
2. Test builds are not yet code-signed, so Windows may show **"Windows protected your PC"**. Click **More info → Run anyway**.

### Windows — portable (`.zip`)

1. Before extracting, right-click the `.zip` → **Properties**, tick **Unblock**, and click **OK**. This avoids a warning for every file.
2. Extract the folder anywhere (also on a USB stick) and run `Velo\Velo.exe`.

The portable version changes nothing on your system: it doesn't add a Start menu entry or file associations.

## Your data and privacy

- Velo works **offline**. Your sheets, templates and generated documents never leave your computer.
- No account, no sign-in, no tracking.
- Logs are off by default. When you turn them on (to report a problem), they never contain cell values or document content.

Where Velo keeps its own files:

| | macOS | Windows |
|---|---|---|
| Settings and history | `~/Library/Application Support/Velo` | `%APPDATA%\Velo` |
| Logs (only if turned on) | `~/Library/Logs/Velo` | `%LOCALAPPDATA%\Velo\Logs` |

## Uninstall

- **macOS:** move **Velo** from Applications to the Trash. To remove everything, also delete the two folders above.
- **Windows (installer):** **Settings → Apps → Installed apps → Velo → Uninstall**. Your settings in `%APPDATA%\Velo` are kept; delete that folder to remove everything.
- **Windows (portable):** delete the extracted folder.

## Known limitations

- Velo is in **testing**. Builds are not yet notarized (macOS) or code-signed (Windows), hence the warnings above.
- **Intel Macs** are not supported yet.
- In **`.doc`** templates, placeholders in headers, footers, text boxes and footnotes are not filled (the match report says so). Save the template as `.docx` to use them.
- Automatic update check is not active yet: check this page for new versions.

## Questions, problems and feedback

Please [open an issue](../../issues) and describe what you did and what happened. In the app, **Feedback → Copy diagnostics** copies details about your system and Velo version that help a lot — it contains no file contents.

## License

Velo is free to use during testing. The source code is not public. The third-party libraries and fonts that Velo includes, and their licenses, are listed in the app under **Help → Licenses**.
