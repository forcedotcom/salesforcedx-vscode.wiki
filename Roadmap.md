# Salesforce Extensions for VS Code Roadmap

Our aim with the Salesforce Extensions for Visual Studio Code is to quickly respond to feedback and release new features often. We want to be as transparent as possible with our priorities and our roadmap. This document will constantly evolve to reflect a best effort one year roadmap.

> NOTICE: The information presented here is subject to change. [Forward Looking Statement](https://investor.salesforce.com/about-us/investor/forward-looking-statements/)

## Priorities

- **Developer Happiness** - Our top priority is to make Salesforce Developers happy. This means building tools they want to use, not just something they have to use. This means we release quickly, respond to feedback, and keep the quality of our releases high. It also means focusing on the details.
- **Premier Salesforce Developer Experience** - The Salesforce Extensions for VS Code will deliver a powerful and productive developer experience. We will include the best features developers have come to love from previous tools such as the Force.com IDE while building new experiences that modern developers have come to expect.
- **Ecosystem** - Being a Salesforce developer doesn't mean you have to use a single toolset. We realize that our developers are diverse and have different preferences on tooling. As such, our team aims to support a rich third-party ecosystem. We do this primarily by building tools that use open standards such as the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) and the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) which allow developers to leverage the same code and investments we have made to VS Code in their own tools. We believe that if our partners are no longer required to write the fundamentals they will be free to write more value-add features.

## How We Do Planning

At Salesforce, our planning revolves around the three release per year cycle of the core Salesforce service. As such this is how we do planning for the Salesforce Extensions for Visual Studio Code. However, as we release every week we do maintain flexibility as we want to be agile and leave room to respond to opportunities or customer feedback quickly. So this page will describe our release planning in terms of our three yearly releases, but the exact delivery dates of each individual feature would be in one of the weekly releases in that time period. The exception to this is for features in VS Code that depend on changes in the Salesforce Org - i.e. they depend on a specific API version. When this is the case we will typically release the feature behind a flag for use against preview orgs, but wait to make the feature available by default until the date at which the API version is publically available in all orgs.

## Release Schedule

In the roadmap below some of the features will be marked with the release to indicate the approximate timeframe they will be delivered.

| Release Name | API Version     | Release Date |
| ------------ | --------------- | ------------ |
| Spring '19   | 45.0 <!--218--> | 2019-02-08   |
| Summer '19   | 46.0 <!--220--> | 2019-06-14   |
| Winter '20   | 47.0 <!--222--> | 2019-10-12   |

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
- [ ] [Support Versions of Java >8](https://github.com/forcedotcom/salesforcedx-vscode/issues/398) (Summer '19)
- [ ] 🚀 [Develop Against any Org](Develop-Against-Any-Org-in-Visual-Studio-Code)
  - [x] Preview Release
  - [ ] 🚀 [General Availibility](https://github.com/forcedotcom/salesforcedx-vscode/milestone/5) (Summer '19)
  - [ ] [Detect conflicts on deploy](https://github.com/forcedotcom/salesforcedx-vscode/issues/633#issuecomment-454090714) (Summer '19)
  - [ ] [Org Browser & Working Sets](https://github.com/forcedotcom/salesforcedx-vscode/issues/862) (Summer '19)
- [ ] [Deployment Speed]()
- [x] [Deploy on Save](https://github.com/forcedotcom/salesforcedx-vscode/issues/577)
- [ ] [System Environment Check](https://github.com/forcedotcom/salesforcedx-vscode/issues/902)

### Productivity

- [ ] Org Management
  - [x] [Org Picker UI](https://github.com/forcedotcom/salesforcedx-vscode/issues/623)
  - [ ] [Delete & Clean Scratch Orgs](https://github.com/forcedotcom/salesforcedx-vscode/issues/624)
  - [ ] [Switch Orgs when Switching Branches](https://github.com/forcedotcom/salesforcedx-vscode/issues/689)
- [ ] [Adopt Prettier as Default Formatter for Salesforce Delopment](https://github.com/forcedotcom/salesforcedx-vscode/issues/707) (Spring '19)
- [ ] [Project Create & Template Experience](https://github.com/forcedotcom/salesforcedx-vscode/issues/851)
  - [ ] [Unified Create From Template Command](https://github.com/forcedotcom/salesforcedx-vscode/issues/901)
  - [ ] [Improved Project Create Process](https://github.com/forcedotcom/salesforcedx-vscode/issues/705)
  - [ ] [Create Static Resources Command](https://github.com/forcedotcom/salesforcedx-vscode/issues/471)
- [ ] SOQL Language Features & Tools
  - [ ] [SOQL Grammar & Language Server](https://github.com/forcedotcom/salesforcedx-vscode/issues/626)
  - [ ] [SOQL Query Results View](https://github.com/forcedotcom/salesforcedx-vscode/issues/627)
  - [ ] [SOQL Query Builder](#)

### Code

- [x] [Apex Code Folding Regions](https://github.com/forcedotcom/salesforcedx-vscode/issues/508)
- [ ] 🚀 Apex Code Refactoring
  - [x] [Rename symbol](https://github.com/forcedotcom/salesforcedx-vscode/wiki/Apex-Refactor:-Rename-(Beta))
  - [ ] Extract Variable/Constant
  - [ ] Extract Method
  - [ ] Declare Missing Methods
- [ ] 🚀 Improved Aura Language Support (Spring '19)
- [ ] [Apex Code Completion Improvements](https://github.com/forcedotcom/salesforcedx-vscode/issues/575)
- [ ] [Improved Apex Language Support for ".apex" execute anonymous files](https://github.com/forcedotcom/salesforcedx-vscode/issues/441)
- [ ] 💪 [Apex Code Formatting](https://github.com/forcedotcom/salesforcedx-vscode/issues/95)
  - [ ] :octocat: [Apex Prettier](https://github.com/dangmai/prettier-plugin-apex)
- [ ] [Support for ApexDoc in Code completion](https://github.com/forcedotcom/salesforcedx-vscode/issues/733)

### Test & Debug

- [x] [Test Explorer UI](https://github.com/forcedotcom/salesforcedx-vscode/blob/master/packages/salesforcedx-vscode-core/README.md#explore-your-apex-tests)
- [x] [Replay Debugger](https://github.com/forcedotcom/salesforcedx-vscode/blob/master/packages/salesforcedx-vscode-apex-replay-debugger/README.md#apex-replay-debugger-for-visual-studio-code-beta)
  - [x] Preview Release
  - [x] General Availibility
  - [ ] [Replay Debugger: Debug Tests](https://github.com/forcedotcom/salesforcedx-vscode/issues/625)
- [ ] [Code Coverage Reporting & UI](https://github.com/forcedotcom/salesforcedx-vscode/issues/629)

### Documentation

- [x] [Migrating from Force.com IDE to VS Code](Migrate-From-Forcecom-IDE-to-Visual-Studio-Code)
- [ ] Migrating from Mavens Mate to VS Code
- [ ] Getting Started Tutorial
