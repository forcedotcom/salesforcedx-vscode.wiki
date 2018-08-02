## What data is collected?


## Disable Telemetry
If you do not want Salesforce to record telemetry data you can do one of the following:

Set the global telemetry value to false. This will disable the telemetry of the Salesforce Extensions as well as the global Microsoft VS Code telemetry.

```
telemetry.enableTelemetry: false
```

If you want to leave the Microsoft telemetry on, but disable only Salesforce telemetry you can set the following config value.

```
salesforcedx-vscode-core.telemetry.enabled: false
```