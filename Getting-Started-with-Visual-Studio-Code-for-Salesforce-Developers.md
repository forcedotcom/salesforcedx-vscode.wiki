# Getting Started with Visual Studio Code for Salesforce Developers

This guide helps Salesforce developers who are new to Visual Studio Code go from zero to a deployed app using the Salesforce Extensions for Visual Studio Code.

> NOTE: This tutorial is a work in progress. More sections will be added.

## Part 1: System Setup

Before you get started you need to install the required software on your machine.

### Install Visual Studio Code

Visual Studio Code can be installed on any computer running macOS, Windows, or Linux. The [system requirements](https://code.visualstudio.com/docs/supporting/requirements) are faily small so it should run about on any machine.

To install Visual Studio Code visit <https://code.visualstudio.com> and click the big green download button. Once it is downloaded open the installer and follow the steps to complete the installation.

### Install the Salesforce CLI

The Salesforce CLI is used to execute commands against the Salesforce Org and work with source files and metadata on your local machine. You can use the CLI directly, but even if you don't the Salesforce Extensions for Visual Studio Code require the CLI to be installed on your machine.

To install the CLI visit <https://developer.salesforce.com/tools/sfdxcli> and click the download button. Once it is downloaded open the installer and follow the steps to complete the installation.

### Salesforce Extensions for Visual Studio Code

Next, you will need to install the Salesforce Extension Pack to Visual Studio Code. The extension pack contains everything you need to develop Salesforce apps using Visual Studio Code.

To install the extensions visit <https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode> and click the green "Install" link. This will prompt you to open Visual Studio Code. Once Visual Studio Code is open a dialog will open in the lower right corner asking you to install the extension. Click "Install" to proceed.

![Install Extension](images/install-salesforce-extensions-dialog.png)

Once the extensions are installed you will see the blue button asking you to reload Visual Studio Code to finish the install. You can also just close and reopen Visual Studio Code.

## Part 2: Creating a Project

There are two types of developer processes or models supported in Visual Studio Code. These models are explained below. Each model offers pros and cons and is fully supported.

### Org Development Model

The first supported model is the model most developers are already familiar with today - called Org Development Model. This model allows you to connect directly to you Sandbox, Developer Edition, Trailhead, or even Production orgs and retrieve and deploy code directly. This is the type of development you have done in the past using tools such as the Force.com IDE or MavensMate.

In order to start developing with this model, see the guide [Develop Against Any Org in Visual Studio Code](https://github.com/forcedotcom/salesforcedx-vscode/wiki/Develop-Against-Any-Org-in-Visual-Studio-Code).

### Package Development Model

The second supported model is called Package Development Model. This model allows you to create self-contained applications or libraries that are deployed to your org as a single package. You can also use this model with the new type of org called Scratch Orgs. This model of development is geared toward a more modern type of software development process that uses org source tracking, source control, and continous integration/deployment.

If you are starting a new project we would recommend you consider the Package Development Model.

The best place to start with this model is the Trailhead about [Getting Starting with Salesforce DX](https://trailhead.salesforce.com/en/content/learn/trails/sfdx_get_started). A tutorial specifically for Visual Studio Code will be coming soon.
