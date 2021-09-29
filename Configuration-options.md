## Generating the default configuration

The following commands will generate the default, balanced configuration. This config uses nearly all include and exclude modules and will provide an acceptable amount of volume for most environments. All with the exception of FileDelete events and ClipboardEvents. these have been disabled for disk space preservation and privacy reasons. Use them during IR, not all the time.

Keep in mind that because not everything is configured to be logged that his will impose certain blind spots. 
Should that not be acceptable to your organization you could either add additional include modules for certain event types or make use of the more verbose configuration [sysmonconfig-exclude-only.xml](https://github.com/olafhartong/sysmon-modular/blob/master/sysmonconfig-excludes-only.xml)

```Powershell
    $> git clone https://github.com/olafhartong/sysmon-modular.git
    $> cd sysmon-modular
    $> . .\Merge-SysmonXml.ps1
    $> Merge-AllSysmonXml -AsString -VerboseLogging -BasePath .\  -ExcludeList .\0_custom_configuration\file_delete_modules.txt | Out-File -Encoding utf8 sysmonconfig.xml
```


## Generating a full configuration

To utilize all modules and generate a configuration that includes the FileDelete events

```Powershell
    $> git clone https://github.com/olafhartong/sysmon-modular.git
    $> cd sysmon-modular
    $> . .\Merge-SysmonXml.ps1
    $> Merge-AllSysmonXml -Path ( Get-ChildItem '[0-9]*\*.xml') -AsString | Out-File -Encoding utf8 sysmonconfig-with-deletes.xml
```

