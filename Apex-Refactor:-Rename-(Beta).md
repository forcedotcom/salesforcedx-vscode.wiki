The latest release of the Salesforce Extensions for VSCode added a beta for Apex rename functionality. This release is limited in functionality as it is a beta and we suggest you only use it to evaluate features and provide us with [feedback](#bugs-and-feedback) - it is not recommended to use in your day to day work yet.

![Demo](images/apex-rename-demo.gif)

### Table of Contents
1. [Preview Setup](#preview-setup)
1. [Getting Started](#getting-started)
1. [Bugs and Feedback](#bugs-and-feedback)

## Preview Setup
Before you can use the features discussed in this article you'll need to install version v44.7.0 or higher of the Salesforce Extensions for VSCode.

Next, you need to enable the feature in VS Code. Open your user and workspace settings, use the following VS Code menu command:

On Windows/Linux - **File > Preferences > Settings**

On macOS - **Code > Preferences > Settings**

Set the following setting in your user settings.
```
"salesforcedx-vscode-apex.enable-rename": true
```

## Getting Started
Apex Refactor Rename is limited to renaming Apex fields, properties, local variables and methods. Open any Apex Class or Apex Trigger, select the code you want to rename & right-click to open the options menu. You should now see `Rename Symbol` option.

## Bugs and Feeback
To report issues with these features or for anything else related to the Salesforce Extensions for VS Code, open a [bug on GitHub](https://github.com/forcedotcom/salesforcedx-vscode/issues/new?template=Bug_report.md). If you would like to suggest a feature, create a [feature request on Github](https://github.com/forcedotcom/salesforcedx-vscode/issues/new?template=Feature_request.md).