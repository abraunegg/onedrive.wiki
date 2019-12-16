In some cases it may be necessary to generate a debug log to assist further with analysing what is occuring. To generate the debug log, use one of the following commands:

#### Standalone mode
```
onedrive --synchronize --verbose --verbose > debug_output.log 2>&1
```

#### Monitor mode
```
onedrive --monitor --verbose --verbose > debug_output.log 2>&1
```

Once complete, archive and email debug_output.log to support@mynas.com.au