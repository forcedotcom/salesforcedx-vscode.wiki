# Salesforce Extensions for VS Code Roadmap

Our aim with the Salesforce Extensions for Visual Studio Code is to quickly respond to feedback and release new features often. We want to be as transparent as possible with our priorities and our roadmap. This document will constantly evolve to reflect a best effort six-month roadmap.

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
| nothing    | work not started - scheduled    |
| ✔️          | work completed                  |
| :rocket:   | WIP or ongoing work             |
| :muscle:   | stretch goal - unclear timeline |
| :octocat:  | community contributed           |

## Features

### Fundamentals

- :rocket:  [Detect Differences (potential conflicts) on Deploy / Retrieve](https://github.com/forcedotcom/salesforcedx-vscode/issues/2034)
    - :rocket: Detect & show file differences upon Deploy / Retrieve
    - Enhance with info on When the metadata was modified locally, When the metadata was modified on the org & Who modified the metadata on the org

- :rocket: **Deployment & Retrieval Speed** - We’re starting with Single File and then expanding to the rest.  You won’t see a difference except speed.  [Here’s the latest on Single Files and how you can try it out.](https://developer.salesforce.com/tools/vscode/ja/user-guide/perf-enhancements/#site-main-content)
- :rocket: Extension Activation speed - [Improvements to make the extensions activate faster.](https://github.com/forcedotcom/salesforcedx-vscode/issues/2295)  This is especially important for users with machines that have limited horsepower.
- [System Environment Check](https://github.com/forcedotcom/salesforcedx-vscode/issues/902)
- Source Diff - Expand [the current Diff against an Org](https://developer.salesforce.com/tools/vscode/en/user-guide/source-diff/#site-main-content) to all metadata types.  
- ✔️ Help for Missing SObjects info in your project

### Productivity

- 💪  [Project Create & Template Experience](https://github.com/forcedotcom/salesforcedx-vscode/issues/851)
    -  [Unified Create From Template Command](https://github.com/forcedotcom/salesforcedx-vscode/issues/901)
    -  [Create Static Resources Command](https://github.com/forcedotcom/salesforcedx-vscode/issues/471)

- :rocket: Local Development
    - :rocket: LWC GA
    - ✔️ LWC Mobile preview
    -  💪  Flexipages
- :rocket: Functions tooling
- ✔️ SLDS Validator in the Extension Pack
- 💪  **Org Management**
    - [Delete & Clean Scratch Orgs](https://github.com/forcedotcom/salesforcedx-vscode/issues/624)
    - [Switch Orgs when Switching Branches](https://github.com/forcedotcom/salesforcedx-vscode/issues/689)


### Code

- :rocket: **Apex Code Completion Improvements** - 
    - Improved suggestions
    - Improve performance on large projects


- :rocket: Apex Commands Updates - two parts:
    - [Code Coverage updates](https://github.com/forcedotcom/salesforcedx-vscode/issues/2224)
    - Rewrite of Apex Commands - Most will work the same, but changes to human-readable output of Code Coverage for test & report commands (see spec above)
        - apex:log:get
        - apex:log:list
        - apex:execute
        - apex:test:run
        - apex:test:report
        - apex:log:tail
-  [Improved Apex Language Support for ".apex" execute anonymous files](https://github.com/forcedotcom/salesforcedx-vscode/issues/441)
- :rocket: **SOQL Language Features & Tools**
     - [SOQL Grammar & Language Server](https://github.com/forcedotcom/salesforcedx-vscode/issues/626)
     - [SOQL Query Results View](https://github.com/forcedotcom/salesforcedx-vscode/issues/627)
     - [SOQL Query Builder](https://github.com/forcedotcom/salesforcedx-vscode/wiki/Roadmap#)
     - SOQL Bugs:
          -  [LIKE/INCLUDES not auto-completing](https://github.com/forcedotcom/salesforcedx-vscode/issues/1743)
          -  [Restrict situations where the SOQL Snippet appears as an auto-complete option](https://github.com/forcedotcom/salesforcedx-vscode/issues/1748)
          -  [Auto complete does not always work as expected for identifiers with multiple tokens](https://github.com/forcedotcom/salesforcedx-vscode/issues/1742)
          -  [ASC/DESC Token Restrictions](https://github.com/forcedotcom/salesforcedx-vscode/issues/1746)
          -  [OFFSET and LIMIT Context Restriction](https://github.com/forcedotcom/salesforcedx-vscode/issues/1745)
          -  [Tokens with multiple words don't always auto-complete as expected](https://github.com/forcedotcom/salesforcedx-vscode/issues/1749)
          -  [GROUP BY Token Restrictions](https://github.com/forcedotcom/salesforcedx-vscode/issues/1747)

### Test & Debug

- ✔️ Request ID in Debug Logs - [The Request ID exposed through Apex Finalizers](https://releasenotes.docs.salesforce.com/en-us/summer20/release-notes/rn_apex.htm?edition=&impact=) will be added to debug logs.  Request ID is coming with Summer ‘20.
- :rocket: [Simplified path to the Replay Debugger: Debug Tests](https://github.com/forcedotcom/salesforcedx-vscode/issues/625)
- :rocket: Better Log View

### Documentation

- :rocket: Tips & Tricks
