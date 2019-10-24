# Salesforce Extensions for VS Code Roadmap

Our aim with the Salesforce Extensions for Visual Studio Code is to quickly respond to feedback and release new features often. We want to be as transparent as possible with our priorities and our roadmap. This document will constantly evolve to reflect a best effort one-year roadmap.

> NOTICE: The information presented here is subject to change. [Forward Looking Statement](https://investor.salesforce.com/about-us/investor/forward-looking-statements/)

## Priorities

- **Developer Happiness** - Our top priority is to make Salesforce Developers happy. This means building tools they want to use, not just something they have to use. This means we release quickly, respond to feedback, and keep the quality of our releases high. It also means focusing on the details.
- **Premier Salesforce Developer Experience** - The Salesforce Extensions for VS Code will deliver a powerful and productive developer experience. We will include the best features developers have come to love from previous tools such as the Force.com IDE while building new experiences that modern developers have come to expect.
- **Ecosystem** - Being a Salesforce developer doesn't mean you have to use a single toolset. We realize that our developers are diverse and have different preferences on tooling. As such, our team aims to support a rich third-party ecosystem. We do this primarily by building tools that use open standards such as the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) and the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) which allow developers to leverage the same code and investments we have made to VS Code in their own tools. We believe that if our partners are no longer required to write the fundamentals they will be free to write more value-add features.

## How We Do Planning

At Salesforce, our planning revolves around the three release per year cycle of the core Salesforce service. As such this is how we do planning for the Salesforce Extensions for Visual Studio Code. However, as we release every week we do maintain flexibility as we want to be agile and leave room to respond to opportunities or customer feedback quickly.

Legend of annotations:

| Mark       | Description                     |
| ---------- | ------------------------------- |
| open box   | work not started - scheduled    |
| check mark | work completed                  |
| :rocket:   | on-going work                   |
| :muscle:   | stretch goal - unclear timeline |
| :octocat:  | community contributed           |

## Features

### Fundamentals

- [x] Metrics & Reporting of Feature Usage
  - [x] Basic Analytics
  - [x] Extention Feature Usage
- [x] :octocat: [Include force:source:deploy errors in problem view](https://github.com/forcedotcom/salesforcedx-vscode/issues/588)
- [x] [Support Versions of Java >8](https://developer.salesforce.com/tools/vscode/articles/getting-started/install)
- [ ] :rocket: [Develop Against any Org](Develop-Against-Any-Org-in-Visual-Studio-Code)
  - [x] Preview Release
  - [ ] :rocket: General Availibility
  - [ ] :rocket: [Detect conflicts on deploy](https://github.com/forcedotcom/salesforcedx-vscode/issues/633#issuecomment-454090714)
  - [x] [Source Diff Tool](https://developer.salesforce.com/tools/vscode/articles/user-guide/source-diff)
  - [ ] [Detect Conflicts on Deploy/Retrieve](https://github.com/forcedotcom/salesforcedx-vscode/issues/971#issuecomment-454090714)
  - [x] [Org Browser](https://github.com/forcedotcom/salesforcedx-vscode/issues/862)
- [ ] :rocket: [Deployment Speed]()
- [x] [Deploy on Save](https://github.com/forcedotcom/salesforcedx-vscode/issues/577)
- [ ] [System Environment Check](https://github.com/forcedotcom/salesforcedx-vscode/issues/902)
- [x] [VS Code Remote Containers](https://developer.salesforce.com/tools/vscode/articles/user-guide/remote-development)

### Productivity

- [ ] Org Management
  - [x] [Org Picker UI](https://github.com/forcedotcom/salesforcedx-vscode/issues/623)
  - [ ] [Delete & Clean Scratch Orgs](https://github.com/forcedotcom/salesforcedx-vscode/issues/624)
  - [ ] [Switch Orgs when Switching Branches](https://github.com/forcedotcom/salesforcedx-vscode/issues/689)
- [x] Adopt Prettier as Default Formatter for Salesforce Delopment
- [ ] [Project Create & Template Experience](https://github.com/forcedotcom/salesforcedx-vscode/issues/851)
  - [ ] [Unified Create From Template Command](https://github.com/forcedotcom/salesforcedx-vscode/issues/901)
  - [ ] [Improved Project Create Process](https://github.com/forcedotcom/salesforcedx-vscode/issues/705)
  - [ ] [Create Static Resources Command](https://github.com/forcedotcom/salesforcedx-vscode/issues/471)
- [ ] SOQL Language Features & Tools
  - [ ] :rocket: [SOQL Grammar & Language Server](https://github.com/forcedotcom/salesforcedx-vscode/issues/626)
  - [ ] [SOQL Query Results View](https://github.com/forcedotcom/salesforcedx-vscode/issues/627)
  - [ ] [SOQL Query Builder](#)
  - [ ] [SOQL Bug - LIKE/INCLUDES not auto-completing](https://github.com/forcedotcom/salesforcedx-vscode/issues/1743)
  - [ ] [SOQL Bug - Restrict situations where the SOQL Snippet appears as an auto-complete option](https://github.com/forcedotcom/salesforcedx-vscode/issues/1748)
  - [ ] [SOQL Bug - Auto complete does not always work as expected for identifiers with multiple tokens] - (https://github.com/forcedotcom/salesforcedx-vscode/issues/1742)
  - [ ] [SOQL Bug - ASC/DESC Token Restrictions](https://github.com/forcedotcom/salesforcedx-vscode/issues/1746)
  - [ ] [SOQL Bug - OFFSET and LIMIT Context Restriction](https://github.com/forcedotcom/salesforcedx-vscode/issues/1745)
  - [ ] [SOQL Bug - Tokens with multiple words don't always auto-complete as expected](https://github.com/forcedotcom/salesforcedx-vscode/issues/1749)
  - [ ] [SOQL Bug - GROUP BY Token Restrictions](https://github.com/forcedotcom/salesforcedx-vscode/issues/1747)
  - [ ] [SOQL Bug - Unexpected Auto-complete results for NOT NOT queries](https://github.com/forcedotcom/salesforcedx-vscode/issues/1744)
- [x] Show deploy errors in problems view for Deploy/Push
- [x] [LWC Local Development](https://developer.salesforce.com/tools/vscode/articles/lwc/localdev)

### Code

- [x] [Apex Code Folding Regions](https://github.com/forcedotcom/salesforcedx-vscode/issues/508)
- [x] Apex Code Refactoring (https://developer.salesforce.com/tools/vscode/articles/apex/refactoring)
  - [x] Rename symbol
  - [x] Extract Variable/Constant
  - [x] Extract Method
  - [x] Declare Missing Methods
- [x] Improved Aura Language Support
- [x] [Lightning Web Components Extenstion](https://developer.salesforce.com/tools/vscode/articles/frameworks/lwc)
- [ ] :rocket: [Apex Code Completion Improvements](https://github.com/forcedotcom/salesforcedx-vscode/issues/575)
- [ ] [Improved Apex Language Support for ".apex" execute anonymous files](https://github.com/forcedotcom/salesforcedx-vscode/issues/441)
- [x] [Apex Code Formatting](https://github.com/forcedotcom/salesforcedx-vscode/issues/95)
  - [x] :octocat: [Apex Prettier](https://github.com/dangmai/prettier-plugin-apex)
- [x] [Support for ApexDoc in Code completion](https://github.com/forcedotcom/salesforcedx-vscode/issues/733)

### Test & Debug

- [x] [Test Explorer UI](https://forcedotcom.github.io/salesforcedx-vscode/articles/apex/testing)
- [x] [Replay Debugger](https://forcedotcom.github.io/salesforcedx-vscode/articles/apex/replay-debugger)
  - [x] Preview Release
  - [x] General Availibility
  - [ ] [Replay Debugger: Debug Tests](https://github.com/forcedotcom/salesforcedx-vscode/issues/625)
- [x] [Code Coverage Reporting & UI](https://github.com/forcedotcom/salesforcedx-vscode/issues/629)

### Documentation

- [x] [Migrating from Force.com IDE to VS Code](https://forcedotcom.github.io/salesforcedx-vscode/articles/getting-started/migrate-from-forcecom-ide)
- [x] [Getting Started Tutorial](https://forcedotcom.github.io/salesforcedx-vscode/articles/getting-started/first-project)
