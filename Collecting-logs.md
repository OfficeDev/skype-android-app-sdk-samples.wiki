How to collect logs to help debugging:

Log files are here on the device: <BR>
 `/data/data/[Your App ID]/Tracing/*.log`<BR>
All .log files at this location.


E.g. log files will be app_log_0.log etc.<BR>
 `adb shell "run-as com.microsoft.office.sfb.sfbdemo ls /data/data/com.microsoft.office.sfb.sfbdemo/Tracing"`