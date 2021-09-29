## Generating the default configuration

The following commands will generate the default, balanced configuration. This config uses all include and exclude modules and will provide an acceptable amount of volume for most environments. Keep in mind that because not everything is configured to be included that his will impose certain blind spots. 
Should that not be acceptable to your organization you could either add additional include modules for certain event types or make use of the more verbose configuration [sysmonconfig-exclude-only.xml](https://github.com/olafhartong/sysmon-modular/blob/master/sysmonconfig-excludes-only.xml)

```Powershell
    $> git clone https://github.com/olafhartong/sysmon-modular.git
    $> cd sysmon-modular
    $> . .\Merge-SysmonXml.ps1
    $> Merge-AllSysmonXml -Path ( Get-ChildItem '[0-9]*\*.xml') -AsString | Out-File sysmonconfig.xml
```

