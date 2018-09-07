# Salesforce Extensions for VS Code Roadmap

Our aim with the Salesforce Extensions for Visual Studio Code is to quickly respond to feedback and release new features often. We want to be as transparent as possible with our priorities and our roadmap. This document will constantly evolve to reflect a best effort one year roadmap.

> NOTICE: The information presented here is subject to change. [Forward Looking Statement](https://investor.salesforce.com/about-us/investor/forward-looking-statements/)

## Priorities

- **Developer Happiness** - Our top priority is to make Salesforce Developers happy. This means building tools they want to use, not just something they have to use. This means we release quickly, respond to feedback, and keep the quality of our release high. It also means focusing on the details.
- **Premier Salesforce Developer Experience** - The Salesforce Extensions for VS Code will deliver a powerful and productive developer experience. We will include the best features developers have come to love from previous tools such as the Force.com IDE while building new experiences that modern developers have come to expect.
- **Ecosystem** - Being a Salesforce developer doesn't mean you have to use a single toolset. We realize that our developers are diverse and have different preferences on tooling. As such, our team aims to support a rich third-party ecosystem. We do this primarily by building tools that use open standards such as the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) and the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) which allow developers to leverage the same code and investments we have made to VS Code in their own tools. We believe that if our partners are no longer required to write the fundamentals they will be free to write move value add features.

## How We Do Planning

At Salesforce, our planning revolves around the three release per year cycle of the core Salesforce service. As such this is how we do planning for the Salesforce Extensions for Visual Studio Code. However, as we release every week we do maintain flexibility as we want to be agile and leave room to respond to opportunities or customer feedback quickly. So this page will describe our release planning in terms of our three yearly releases, but the exact delivery dates of each individual feature would be in one of the weekly releases in that time period. The exception to this is for features in VS Code that depend on changes in the Salesforce Org - i.e. they depend on a specific API version. When this is the case we will typically release the feature behind a flag for use against preview orgs, but wait to make the feature available by default until the date at which the API version is publically available in all orgs.

## Release Schedule

In the roadmap below some of the features will be marked with the release number to indicate the approximate timeframe they will be delivered.

| Release Name | Release Number | Release Date |
| ------------ | -------------- | ------------ |
| Winter '19   | 216            | 2019-10-12   |
| Spring '19   | 218            | 2019-02-08   |
| Summer '19   | 220            | 2019-06-14   |

Legend of annotations:

| Mark       | Description      |
| ---------- | ---------------- |
| bullet     | work not started |
| check mark | work completed   |
| :runner:   | on-going work    |
| :muscle:   | stretch goal - unclear timeline    |

## Developer Happiness

### Fundamentals

- [ ] :runner: Metrics & Reporting of Feature Usage
  - [x] Basic Analytics
  - [ ] Extention Feature Usage

### Productivity

- [ ] [Org Picker UI](https://github.com/forcedotcom/salesforcedx-vscode/issues/623) (218)
- [ ] [Delete & Clean Scratch Orgs](https://github.com/forcedotcom/salesforcedx-vscode/issues/624) (218)
- [ ] [Replay Debugger: Debug Tests](https://github.com/forcedotcom/salesforcedx-vscode/issues/625) (218)

### Documentation
- [ ] Migrating from Force.com IDE to VS Code
- [ ] Migrating from Mavens Mate to VS Code

## Premier Salesforce Developer Experience
The previous year of the Salesforce Extensions for VS Code were about building the core functionality. The next year will be about being in significant value-add features.

### Fundamentals
- [ ] :runner: [Develop Against any Org](wiki/Develop-Against-Any-Org-in-Visual-Studio-Code)
  - [x] Preview Release
  - [ ] General Availibility (216)
- [ ] :runner: Replay Debugger
  - [x] Preview Release
  - [ ] General Availibility (216)

### Languages

- [ ] Apex Code Refactoring
  - [ ] Rename symbol
  - [ ] Extract Variable/Constant
  - [ ] Extract Method
  - [ ] Declare Missing Methods
- [ ] :muscle: Improved Aura Language Support
- [ ] :muscle: [Apex Code Formatting](https://github.com/forcedotcom/salesforcedx-vscode/issues/95)

## Ecosystem
