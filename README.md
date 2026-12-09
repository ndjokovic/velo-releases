# Velodia — Generate Documents

**Turn one Excel sheet and one template into hundreds of ready documents in seconds. 100% offline and private.**

Velodia is a desktop app for macOS and Windows. You give it an Excel sheet (or a JSON file) and a template with placeholders such as `<<Name>>`, and it creates one document for every row: certificates, contracts, offer letters, invoices, badges, notices, client letters, and so on.

Everything happens on your computer. Your files are never uploaded anywhere, so it works for personal data that GDPR or company policy keeps off online tools.

> **Download:** go to [**Releases**](../../releases) and pick the file for your computer (see [Which file do I need?](#which-file-do-i-need)).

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

Velodia never sends email itself: it only writes drafts that you open in your mail app.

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
- **Nothing else to install**: Velodia brings its own Java runtime. Microsoft Office is not required (when Word is installed, Velodia can use it to make PDFs that look exactly like in Word; otherwise it uses its built-in converter).

## Free and full version

| | Free | Full version |
|---|---|---|
| Price | Free, no time limit, no account | **US$119 once** per computer (seat), sales tax and VAT included |
| Rows per run | Up to 25 | Unlimited |
| Features | All six outputs and every feature | The same |
| Updates | — | Free updates for every 1.x version |

- **Buy:** in Velodia, click **Buy full version** (or go to [Pricing](https://generatedocuments.app/pricing)). Payment is handled by Paddle. When you buy from inside the app, it unlocks by itself a few seconds after payment.
- **Bought on the website, or on a new computer?** In Velodia, open **Settings → License → Restore purchase** and enter the email you used to pay. You get a link by email that shows your seats; click **Activate** for this computer.
- **More computers:** each seat is one active computer. Choose the quantity at checkout to buy several.
- **Moving to another computer:** on the old one, **Settings → License → Deactivate this computer**; then Restore purchase on the new one. If the old computer is gone, the emailed link lets you free its seat. A seat can move up to 3 times in 30 days.
- No license key to copy and no account: your purchase email identifies your license.

## Which file do I need?

Open [Releases](../../releases), take the newest release at the top, and download one file from its **Assets**:

| Your computer | File |
|---|---|
| Mac with Apple Silicon (M1 or later), macOS 12 or later | `Velodia-<version>-macos-arm64.dmg` |
| Windows 10 (22H2) or Windows 11, 64-bit — installer | `Velodia-<version>-windows-x64.msi` |
| Windows 10 / 11, 64-bit — portable, no installation | `Velodia-<version>-windows-x64-portable.zip` |

Not sure which Mac you have? Apple menu → **About This Mac**: "Chip: Apple M…" means Apple Silicon. Macs with an Intel processor are not supported yet.

Windows 11 on ARM runs the 64-bit Windows version through Windows' built-in emulation.

## Install

### macOS

1. Open the `.dmg` file and drag **Velodia** onto **Applications**.
2. The first time, open it with a right-click (see below). After that it opens normally.
3. **Upgrading from Velo?** The app used to be called Velo. After installing Velodia, move the old **Velo** from Applications to the Trash. Your settings and history are kept.

**"Velodia cannot be opened" or "is damaged".** Test builds are not yet notarized by Apple, so macOS blocks the first launch. Either:

- In Finder, right-click (or Control-click) **Velodia** → **Open**, then click **Open** again in the dialog. On macOS 15 and later, if there is no Open button, go to **System Settings → Privacy & Security** and click **Open Anyway**.
- Or run this in Terminal once, after copying the app to Applications:

  ```bash
  xattr -dr com.apple.quarantine "/Applications/Velodia.app"
  ```

The first time Velodia uses Microsoft Word (for example to make PDFs), macOS asks for permission to control Word. Click **OK**.

### Windows — installer (`.msi`)

1. Double-click the `.msi`. No administrator rights are needed; Velodia installs for your user only and adds a Start menu entry. It replaces an installed Velo (the app's old name) and keeps your settings.
2. Test builds are not yet code-signed, so Windows may show **"Windows protected your PC"**. Click **More info → Run anyway**.

### Windows — portable (`.zip`)

1. Before extracting, right-click the `.zip` → **Properties**, tick **Unblock**, and click **OK**. This avoids a warning for every file.
2. Extract the folder anywhere (also on a USB stick) and run `Velodia\Velodia.exe`.

The portable version changes nothing on your system: it doesn't add a Start menu entry or file associations.

## Your data and privacy

- Velodia works **offline**. Your sheets, templates and generated documents never leave your computer.
- No account, no sign-in, no tracking. The free version never connects to the internet.
- The full version talks to our license server only when you buy, activate, restore or deactivate, and about once a week to confirm the license. It sends a random installation ID, a one-way hash of hardware properties (the properties themselves never leave the computer), the computer's name, the operating system and Velodia version, and your purchase email only when you use Restore purchase; never your files or their content. Without internet it keeps working with its last confirmation. Details: [Privacy policy](https://generatedocuments.app/legal/privacy).
- Logs are off by default. When you turn them on (to report a problem), they never contain cell values or document content.

Where Velodia keeps its own files (the folders are still named `Velo`, the app's old name, so nothing is lost when you update):

| | macOS | Windows |
|---|---|---|
| Settings, history and license (`license.json`) | `~/Library/Application Support/Velo` | `%APPDATA%\Velo` |
| Logs (only if turned on) | `~/Library/Logs/Velo` | `%LOCALAPPDATA%\Velo\Logs` |

## Uninstall

**Full version:** before you remove Velodia for good, open **Settings → License → Deactivate this computer** so the seat is free for another computer. (Forgot? Use Restore purchase on the new computer; the emailed link lets you free the old seat.)

- **macOS:** move **Velodia** from Applications to the Trash. To remove everything, also delete the two folders above.
- **Windows (installer):** **Settings → Apps → Installed apps → Velodia → Uninstall**. Your settings in `%APPDATA%\Velo` are kept; delete that folder to remove everything.
- **Windows (portable):** delete the extracted folder.

## Known limitations

- Builds are not yet notarized (macOS) or code-signed (Windows), hence the warnings above.
- **Intel Macs** are not supported yet.
- In **`.doc`** templates, placeholders in headers, footers, text boxes and footnotes are not filled (the match report says so). Save the template as `.docx` to use them.
- Automatic update check is not active yet: check this page for new versions.

## Questions, problems and feedback

Please [open an issue](../../issues) and describe what you did and what happened. In the app, **Feedback → Copy diagnostics** copies details about your system and Velodia version that help a lot — it contains no file contents.

## License

Velodia is free to use for up to 25 rows per run; the full version is a one-time purchase ([Pricing](https://generatedocuments.app/pricing), [Terms](https://generatedocuments.app/legal/terms), [Refund policy](https://generatedocuments.app/legal/refunds)). The source code is not public. The third-party libraries and fonts that Velodia includes, and their licenses, are listed in the app under **Help → Licenses**.
