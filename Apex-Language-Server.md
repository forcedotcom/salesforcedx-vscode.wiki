# Introduction

The Apex Language Server is an IDE-agnostic way for tools to access code-editing capabilities such as code completion, go to definition, find all usage, and refactoring. It provides a powerful way for our Salesforce DX Tools for VS Code to implement an Apex analyzer that’s also accessible to other IDEs.

The Apex Language Server is an implementation of the Language Server Protocol 3.0 [specification](https://github.com/Microsoft/language-server-protocol/blob/master/protocol.md). The Language Server Protocol allows a tool (in this case, VS Code) to communicate with a language smartness provider (the server). We built the Apex Language Server using this common specification to enable our tooling partners to improve the smartness of their tools.

# For Consumers

## Installation

We recommend that you install the VS Code Extension Pack from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode). The extension pack includes the Apex Language Server and its integration with VS Code.

## Usage

See the [README](https://github.com/forcedotcom/salesforcedx-vscode/blob/develop/packages/salesforcedx-vscode-apex/README.md). The same content is provided in the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode-apex).

## Troubleshooting

### How do I know if the salesforce.salesforcedx-vscode-apex extension is installed?

In the VS Code menu bar, select View > Extensions. If the extension is installed, you will see "Apex Code Editor for Visual Studio Code" on the left.

![Apex Code Editor extension](images/apex-code-editor-extension.png)  

### Is the Apex Language Server active?

In the VS Code menu bar, select View > Output and select "Apex Language Server" from the drop-down list on the right. If you don't see an "Apex Language Server" entry, it did not activate. 

If the Apex Language Server did not activate, ensure that you've:

1. Opened a Salesforce DX project that has a valid `sfdx-project.json` file.
1. Opened the Salesforce DX project as a top-level folder.
1. Installed Java 1.8; you will see a warning if it's not installed.

If you've checked all of the above and nothing is working, check for errors in VS Code itself. In the VS Code menu bar, select Help > Toggle Developer Tools, click Console, and search for relevant messages.

### How do I configure the version Java that is used for the Apex Language Server?

By default, VS Code will attempt to locate your local installation of Java. It looks for a `JAVA_HOME` or `JDK_HOME` environment variable on your current machine. However, if VS Code cannot locate your Java installation , or if you want to use a different installation, you can change the `salesforcedx-vscode-apex.java.home` setting.

1. Select Code > Preferences > Settings (if you are on a Mac) or File > Preferences > Settings if you are on Linux or Windows.
1. Search for 'apex'.
1. Change the value of the "salesforcedx-vscode-apex.java.home" setting. You want this to point the location of your Java Runtime, **not** the Java executable itself. For instance, you would set it to "/Library/Java/JavaVirtualMachines/jdk1.8.0_131.jdk/Contents/Home" and **not** "/Library/Java/JavaVirtualMachines/jdk1.8.0_131.jdk/Contents/Home/bin/java"

![Apex Java Setting](images/apex-java-home-setting.png)  

### Are there any errors from the Apex Language Server?

If the Apex Language Server has activated, you can check its output to see if there are any errors. In the VS Code menu bar, select View > Output, select "Apex Language Server" from the drop-down list, and view the messages.

![Apex Language Server Output](images/apex-language-server-output.png)

### How can I clear the cache?

Delete the `PROJECT_DIR/.sfdx/tools/apex.db` file and restart VS Code.

# For Developers

If you are a developer looking to integrate with the Apex Language Server, use the [apex-jorje-lsp.jar](https://github.com/forcedotcom/salesforcedx-vscode/blob/develop/packages/salesforcedx-vscode-apex/out/apex-jorje-lsp.jar) file. 

See the [languageServer.ts](https://github.com/forcedotcom/salesforcedx-vscode/blob/develop/packages/salesforcedx-vscode-apex/src/languageServer.ts) file for an example of initializing and communicating with the Apex Language Server.

For more information, consult these resources:

* [Language Server Protocol Specification](https://github.com/Microsoft/language-server-protocol)
* [Language Server Protocol - Eclipse Newsletter May 2017](http://www.eclipse.org/community/eclipse_newsletter/2017/may/article1.php)
* [VS Code's Implementation of the Language Server Protocol](https://github.com/Microsoft/vscode-languageserver-node)
* [Langserver.org - Information about other language servers and clients, e.g., Atom, Sublime, Vim, etc](http://langserver.org/)