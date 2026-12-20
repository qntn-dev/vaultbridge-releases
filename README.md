# Vaultbridge

Vaultbridge gives you one interface for **Keeper, 1Password and IT Glue**. Connect the accounts you already use and search them together in the desktop app or browser extension. Each login stays in its original vault.

**[All releases](https://github.com/qntn-dev/vaultbridge-releases/releases)** | [Windows 0.2.70 (preview)](https://github.com/qntn-dev/vaultbridge-releases/releases/tag/v0.2.70) | [Windows 0.2.28](https://github.com/qntn-dev/vaultbridge-releases/releases/tag/v0.2.28) | [Windows 0.2.26](https://github.com/qntn-dev/vaultbridge-releases/releases/tag/v0.2.26) | [Mac & Windows 0.1.0](https://github.com/qntn-dev/vaultbridge-releases/releases/tag/v0.1.0)

## Find the right account

Select **All Items** and search by title, username or website. A search for `microsoft` can bring up your work account from Keeper, your personal account from 1Password and client accounts from IT Glue in the same list. Click a vault in the sidebar to search just that vault.

The browser extension also searches IT Glue organisation names. For example, `bakker microsoft` finds Bakker’s login even if its title is just “Microsoft”. Open the result to check the account and folder before using it.

## Where changes go

Edits go back to the original vault. If you change a shared password in Keeper through Vaultbridge, your colleagues see the new password in Keeper, even if they don’t use Vaultbridge.

For a new login, click **+** in the desktop app and choose a Keeper account or a 1Password vault under **Save in**. You can edit existing IT Glue logins with write access, but you’ll need to create new ones in IT Glue itself.

## Downloads

For all three password managers, choose the Windows preview. The older downloads support Keeper only. Find the files under **Assets** on [GitHub Releases](https://github.com/qntn-dev/vaultbridge-releases/releases).

| Download | Password managers | Installation |
| --- | --- | --- |
| [Windows 0.2.70](https://github.com/qntn-dev/vaultbridge-releases/releases/tag/v0.2.70) (preview) | Keeper, 1Password and IT Glue | Extract the zip file and double-click `Installeer.cmd`. |
| [Windows 0.2.28](https://github.com/qntn-dev/vaultbridge-releases/releases/tag/v0.2.28) | Keeper only | Run `Vaultbridge-0.2.28-setup.exe` and open Vaultbridge from the Start menu. |
| [Mac: Kluis 0.1.0](https://github.com/qntn-dev/vaultbridge-releases/releases/tag/v0.1.0) (preview) | Keeper only | On macOS 26 or later, open the `.dmg`, drag **Kluis** to **Applications** and open it from there. |

If your computer can’t verify the publisher, ask your administrator for a signed installer.

## Connect your vaults

Open Vaultbridge and follow the prompts for your first account. For each additional account, choose **Settings > Vaults > Add Vault…**. In the Mac preview, use the **Accounts** section in Settings.

- **Keeper:** On Windows, install [Python (x64)](https://www.python.org/downloads/windows/) first. Enter your Keeper email address and select your region. Repeat for each Keeper account.
- **1Password:** Install 1Password CLI if prompted. Unlock the 1Password app, go to **Settings > Developer** and turn on **Integrate with 1Password CLI**. Return to Vaultbridge and select **Check Again**.
- **IT Glue:** Connect to your office network or VPN. Select **Sign In** and sign in with your work account.

## Use your vaults in Chrome or Edge

The extension uses the accounts you connected in the desktop app. Start Vaultbridge, then follow these steps once per browser:

1. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge.
2. Turn on **Developer mode** and select **Load unpacked**.
3. Choose the extension folder:
   - **Windows:** Paste `%LOCALAPPDATA%\Kluis\venster\pagina` into the folder picker’s address bar.
   - **Mac:** Extract [`vaultbridge-extensie-0.1.0.zip`](https://github.com/qntn-dev/vaultbridge-releases/releases/tag/v0.1.0) and select the extracted folder. Leave it in place.

To leave your personal logins out of a work browser’s search results, open the account menu at the top left of the extension and deselect your personal account. It stays connected in the desktop app.

## Missing a login?

If an entire vault is missing, open and unlock Vaultbridge. Select **Sign In Again…** next to the affected account if its session has expired.

If a login appears in the app but not in the extension, check that its account and folder are selected in the extension’s account menu.

[Report a problem](https://github.com/qntn-dev/vaultbridge-releases/issues) with your app version, browser and error message. Leave out passwords, verification codes and client details.
