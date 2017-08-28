# Introduction

The Apex Language Server is an IDE-agnostic way for tools to access code-editing capabilities, such as code completion, go to definition, find all usage, and refactoring. It provides a powerful way for our Salesforce DX Tools for VS Code to implement an Apex analyzer that’s also accessible to other IDEs.

The Apex Language Server is an implementation of the Language Server Protocol 3.0 [specification](https://github.com/Microsoft/language-server-protocol/blob/master/protocol.md). The Language Server Protocol allows a tool (in this case, VS Code) to communicate with a language smartness provider (the server). We built the Apex Language Server using this common specification to enable our tooling partners to use it to improve the smartness of their tools.

# For Consumers

## Installation

It is recommended that you install the VS Code Extension Pack at the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode), which will also include the Apex Language Server and its integration with VS Code.

## Usage

Please consult the [README](https://github.com/forcedotcom/salesforcedx-vscode/blob/develop/packages/salesforcedx-vscode-apex/README.md), which is also mirrored at the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode-apex)

## Troubleshooting

### Do you have the salesforce.salesforcedx-vscode-apex extension installed?

In the VS Code menu bar, select View > Extensions. Ensure that the "Apex Code Editor for Visual Studio Code" has been installed.

![Apex Code Editor extension](images/apex-code-editor-extension.png)  

### Is the Apex Language Server Active?

In the VS Code menu bar, select View > Output and select "Apex Language Server" from the dropdown menu on the right hand side. If you don't see an entry for the "Apex Language Server", it means that it did not activate. 

There are several things that you can check:

1. Ensure that you are opening a Salesforce DX project that has a valid sfdx-project.json.
1. Ensure that the Salesforce DX project is opened as a top-level folder.
1. Ensure that you have Java 1.8 installed (you will see a warning if you do not).

If you have checked all of the above and nothing is working, please check to see if there are any errors in VS Code itself. In the VS Code menu bar, select Help > Toggle Developer Tools. Check the console to see if there are any relevant details.

### Are there any errors from the Apex Language Server?

If the Apex Language Server has activated, you can check its output to see if there are any errors. In the VS Code menu bar, select View > Output. Select "Apex Language Server" and see if there are any errors.

![Apex Language Server Output](images/apex-language-server-output.png)

### Can I try clearing the cache?

You can try clearing the <your-project>/.sfdx/tools/apex.db file and restarting VS Code.

# For Developers

If you are a developer looking to integrate with the Apex Language Server, you can do so by using the .jar at https://github.com/forcedotcom/salesforcedx-vscode/blob/develop/packages/salesforcedx-vscode-apex/out/apex-jorje-lsp.jar. 

Please consult the file [languageServer.ts](https://github.com/forcedotcom/salesforcedx-vscode/blob/develop/packages/salesforcedx-vscode-apex/src/languageServer.ts) for a sample of how to initialize and communicate with the Apex Language Server.

For more information, consult the following resources:

* [Language Server Protocol Specification](https://github.com/Microsoft/language-server-protocol)
* [Language Server Protocol - Eclipse Newsletter May 2017](http://www.eclipse.org/community/eclipse_newsletter/2017/may/article1.php)
* [VS Code's Implementation of the Language Server Protocol](https://github.com/Microsoft/vscode-languageserver-node)
* [Langserver.org - Information about other language servers and clients, e.g., Atom, Sublime, Vim, etc](http://langserver.org/)