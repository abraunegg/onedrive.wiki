In some cases it may be necessary to generate a https debug log to assist further with analysing what is occurring. Before generating a debug log, if you are running the OneDrive init.d or systemd service, you must stop this service first before generating the debug log.

To generate the https debug log, use one of the following commands:

#### Standalone mode
```
onedrive --synchronize --verbose --verbose --debug-https > debug_output.log 2>&1
```

#### Monitor mode
```
onedrive --monitor --verbose --verbose --debug-https > debug_output.log 2>&1
```

Once the debug file is complete, remove your 'Authorization: bearer' from your log file with the following:
```
sed -i '/^Authorization:\ bearer\ /d' debug_output.log
```

Once complete, archive and email debug_output.log to support@mynas.com.au