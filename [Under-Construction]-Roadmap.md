# [Under Construction] Salesforce Extensions for VS Code Roadmap
_This page is currently under construction_

Our aim with the Salesforce Extensions for Visual Studio Code and Code Builder is to quickly respond to feedback and release new features often. We want to be as transparent as possible with our priorities and our roadmap. This document will constantly evolve to reflect a best effort six-month roadmap.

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
| :clock1:   | work not started - scheduled    |
| ✔️          | work completed                  |
| :rocket:   | WIP or ongoing work             |
| :muscle:   | stretch goal - unclear timeline |
| :octocat:  | community contributed           |

## Features

### Fundamentals

- :clock1: Manifest generator tool
- ✔️ [Detect Differences (potential conflicts) on Deploy / Retrieve](https://github.com/forcedotcom/salesforcedx-vscode/issues/2034)
    - :rocket: Detect & show file differences upon Deploy / Retrieve
    - Enhance with info on When the metadata was modified locally, When the metadata was modified on the org & Who modified the metadata on the org

- ✔️ Deployment & Retrieval Speed - All Deploy & Retrieve commands are available in a new library.  You won’t see a difference except speed.  [Here’s the latest on these Perf Enhancements and how you can try it out](https://developer.salesforce.com/tools/vscode/en/user-guide/perf-enhancements).
- :rocket: Performance - Extension Activation speed and CPU Usage - We're working on improvements to make the extensions activate faster, which can manifest in [issues like this one](https://github.com/forcedotcom/salesforcedx-vscode/issues/2295).  We also have related work in flight to improve Apex performance, especially for large projects.  This can manifest in issues like [2410](https://github.com/forcedotcom/salesforcedx-vscode/issues/2410) or [2803](https://github.com/forcedotcom/salesforcedx-vscode/issues/2803).  This is especially important for users with machines that have limited horsepower.


### Productivity

- ✔️  [Project Create & Template Experience](https://github.com/forcedotcom/salesforcedx-vscode/issues/851)
    -  [Unified Create From Template Command](https://github.com/forcedotcom/salesforcedx-vscode/issues/901)
    -  [Create Static Resources Command](https://github.com/forcedotcom/salesforcedx-vscode/issues/471)
- :clock1: Python Functions Tooling
- :rocket: Org Management and Deploy/Retrieve
    - More flexibility to see schema and other info in Org Browser
    - Expand Org Browser to be able to peek into scratch orgs and source-tracked sandboxes
    - Expand Deploy/Retrieve commands to source-tracked orgs



### Code

- :muscle: Apex - Intellisense & Performance Improvements 
    - Improved suggestions
    - Improve performance on large projects
    - Improve code completion for inline SOQL

- :clock1: LWC - Intellisense improvements
    - Rename LWC Component
    - Improved suggestions
    - Upgrade to latest version of LWC language

- ✔️ Apex Commands Updates - two parts:
    - [Code Coverage updates](https://github.com/forcedotcom/salesforcedx-vscode/issues/2224)
    - Rewrite of Apex Commands - Most will work the same, but changes to human-readable output of Code Coverage for test & report commands 

- :muscle: SOQL Language Features & Tools
     - SOQL Query Builder - https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode-soql
     - SOQL Query Results View
     - SOQL Grammar & Language Server

### Test & Debug

- ✔️ [Simplified path to the Replay Debugger: Debug Tests](https://github.com/forcedotcom/salesforcedx-vscode/issues/625)
- ✔️ Better Log View - https://marketplace.visualstudio.com/items?itemName=financialforce.lana

### Documentation

- :rocket: Tips & Tricks
