## The client is slow when downloading / syncing
Various websites express that Microsoft appears to be playing Web Browser funny business and prioritising end user experience around what sort of Web Browser is detected - for example: https://www.theregister.co.uk/2017/03/23/microsoft_onedrive_linux_slow/

This client utilises the Curl libraries to perform it's actions, thus presents a specific User Agent to the Microsoft Services. Testing was performed when changing this user agent and significant differences were found:

User Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; Trident/7.0; AS; rv:11.0) like Gecko

**IE 11 User Agent - Download**
```
real    0m16.172s
user    0m5.361s
sys     0m0.787s
Throughput ~= 2.48Mb/s
```

**IE 11 User Agent - Upload**
```
real    0m33.508s
user    0m2.623s
sys     0m0.223s
Throughput ~= 1.19Mb/s
```

User-Agent: Phobos-std.net.curl/2.079 (libcurl/7.29.0)

**Standard User Agent - Download**

```
real    0m17.260s
user    0m4.988s
sys     0m0.864s
Throughput ~= 2.32Mb/s
```

**Standard User Agent - Upload**

```
real    0m33.286s
user    0m2.680s
sys     0m0.218s
Throughput ~= 1.20Mb/s
```

## Syncing of Microsoft OneNote items

When attempting to sync Microsoft OneNote items the following is logged:

```
This item type (OneNote Folder Name) is not supported
```

The syncing of OneNote items is not supported. The OneNote files on OneDrive are not really files, but rather links to get OneNote to load the corresponding Notebook. See https://docs.microsoft.com/en-us/onedrive/developer/rest-api/#working-with-onenote-notebooks for further details.

As we can't sync them this is why the message is displayed rather than erroring out.

## Device platform Unknown used by the user is an unsupported device platform

This error is generally presented when attempting to use the client with OneDrive Business Accounts where the Administrator has set restrictions on what platforms a client can access OneDrive from. This is not a bug and will not be fixed.

## Make command during installation encounters error 127 ##
When attempting to compile the onedrive client you receive the following error:
```
~/onedrive$ make
echo v1.1.2-15-g54fcb63 >version
dmd -g -ofonedrive -O -L-lcurl -L-lsqlite3 -L-ldl -J. src/config.d src/itemdb.d src/log.d src/main.d src/monitor.d src/onedrive.d src/qxor.d src/selective.d src/sqlite.d src/sync.d src/upload.d src/util.d
make: dmd: Command not found
Makefile:34: recipe for target 'onedrive' failed
make: *** [onedrive] Error 127
```

This is indicative of not activating dmd before compilation. To activate you need to perform the following:

Run `source ~/dlang/dmd-2.080.1/activate` in your shell to use dmd-2.080.1.

You then should be able to compile onedrive without issue. Once compiled, run `deactivate` to remove dmd from being active in your environment.

## The parent item is not in the local database ##
After upgrading to this branch you may receive the following error:
```
Initializing the Synchronization Engine ...
Syncing changes from OneDrive ...
The parent item is not in the local database
Syncing changes from OneDrive ...
The parent item is not in the local database
Syncing changes from OneDrive ...
object.Exception@src/sync.d(1091): The parent item is not in the local database
```
This is indicative of the application you are running is actually still the 'skilion' version and exists somewhere in your default path, and your prior version has not been successfully uninstalled or removed. If you installed the version from a distribution package, you will need to uninstall that package before using the git version from this repository.

To find where your 'onedrive' application versions are running from, either using sudo or as a root user:

`find / | grep 'onedrive'`

This should tell you where every onedrive file / folder is so you can check against where you think things should be & assist with you manually uninstalling the older version of the application.

Additionally, if you are running 'onedrive' via a service (init.d or systemd) ensure the service is stopped before performing the compilation & installation of the client.

You also may need to ensure you remove any `~/.config/onedrive/items.*` file, however as from v2.1.x, the database should be automatically upgraded to handle all of the applicable data.