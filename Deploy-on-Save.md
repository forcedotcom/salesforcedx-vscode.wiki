You can now optionally enable the setting to deploy or push changes to your org immediately on file save. This setting works with both scratch orgs (using push) and non-scratch orgs (using deploy).

This setting can be enabled globally or just with a single workspace. For the [full documentation on VS Code settings see their documentation](https://code.visualstudio.com/docs/getstarted/settings).

VS Code provides two different scopes for settings:

- **User Settings** - Settings that apply globally to any instance of VS Code you open.
- **Workspace Settings** - Settings stored inside your workspace and only apply when the workspace is opened.

To open your user and workspace settings, use the following VS Code menu command:

On Windows/Linux - **File > Preferences > Settings**
On macOS - **Code > Preferences > Settings**

You can also open the Settings editor from the Command Palette (`⇧⌘P`) with Preferences: Open Settings or use the keyboard shortcut (`⌘,`).

With the settings open you will need to find the setting named `salesforcedx-vscode-core.push-or-deploy-on-save.enabled`. The easiest way to do this is by using the search bar.

Once you have located the setting, change the value to `true`. Note, you can set this value in either your user settings or your workspace settings.

Once the setting is enabled, every time you save a file the changes will be deployed or pushed to the org.

![Deploy on Save settings](images/deploy-on-save.gif)

## Manual Process

If you want to enable this setting without using the visual settings editor, just open the `.vscode/settings.json` file in your workspace and add the following line.

```json
{
  "salesforcedx-vscode-core.push-or-deploy-on-save.enabled": true
}
```
