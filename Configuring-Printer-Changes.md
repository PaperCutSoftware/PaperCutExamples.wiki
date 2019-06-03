Usage as follows:
```
server-command [get<or>set]-printer-property <print server> <printer name> [<value>]
```

__IMPORTANT__:
The web services API (or server-commnand) will
not validate the values you provide when setting properties. It is
your responsibility to check they are correct.
Here is the list available printer properties

Here is a full list of available __`printer`__ properties(Available properties for devices [here](https://github.com/PaperCutSoftware/PaperCutExamples/wiki/Configuring-And-Applying-Changes-To-Devices)).

### Disabled
Boolean indicating whether or not the printer is enabled(True/False)

```
server-command set-printer-property laptop-alec fake_printer disabled true
```
### Job count(Read only)
The total number of jobs the printer has processed
```
server-command get-printer-property laptop-alec fake_printer printer-stats.job-count
```
### Page count(Read only)
The total number of pages the printer has printed
```
server-command get-printer-property laptop-alec fake_printer printer-stats.page-count
```
### Printer ID(Read only, as of PaperCut MF/NG 18.3 and above)
The ID of the printer. Useful when using the PaperCut NG/MF
[System Health interface](https://www.papercut.com/support/resources/manuals/ng-mf/common/topics/tools-monitor-system-health-api.html) 
```
server-command get-printer-property laptop-alec fake_printer printer-id
```

### Custom fields
User-defined names that can represent any data that would find useful for printer management.

E.g: Asset number, lease period, device status, date of acquisition, last maintenance date, department ownership, etc.


```
server-command set-printer-property laptop-alec fake_printer custom-field-<1-6> "Asset Number: XXXX-XXX-XXX-XX"
```
### Overriding user settings
Boolean indicating whether or not to override user settings for charging to a specified account.(Y/N)
```
server-command set-printer-property laptop-alec fake_printer advanced-config.override-user-level-settings "Y"
```
String indiciating which account to change jobs to
```
server-command set-printer-property laptop-alec fake_printer advanced-config.override-user-level-settings "Y"
```
* `advanced-config.override-user-level-settings-charge-to`
* `advanced-config.override-no-popup-charge-personal`
* `advanced-config.override-no-popup-charge-shared`
* `advanced-config.override-no-popup-charge-shared-id`
* `advanced-config.override-no-popup-shared-account-action`
### Watermarking
Boolean indicating whether or not watermarking is enabled. (Y/N)
```
server-command set-printer-property laptop-alec fake_printer advanced-config.watermark.enabled "Y"
```
The text displayed in the watermark.
```
server-command set-printer-property laptop-alec fake_printer advanced-config.watermark.enabled "Text in watermark"
```
The font size of the watermark text.(`5`,`8`,`9`,`10`,`11`,`12`,`13`,`14`)
```
server-command set-printer-property laptop-alec fake_printer advanced-config.watermark.font-size "12"
```
Denotes how dark the watermark text is.(`BLACK`,`DARK`,`MEDIUM`,`LIGHT`,`OUTLINE`)
```
server-command set-printer-property laptop-alec fake_printer advanced-config.watermark.gray-level "BLACK"
```
The position of the watermark.(`TOP,BOTTOM,CROSS,CUSTOM`)
```
server-command set-printer-property laptop-alec fake_printer advanced-config.watermark.position "BOTTOM"
```
__NOTE__: The following properties are only valid for `advanced-config.watermark.position "CUSTOM"` 

Boolean indicating whether we want the horizotal(x) position of the watermark from the left or the right of the page. Or whether we want the vertical position(y) from the top or the bottom of the page. (Y/N)

Y = Bottom(y position)/Left(x position)
N = Top(y position)/Right(x position)
```
server-command set-printer-property laptop-alec fake_printer advanced-config.watermark.position-overrride-<x<or>y> "Y"
```
Integer value indication how far from the x/y position to place the watermark(in millimeters)
```
server-command set-printer-property laptop-alec fake_printer advanced-config.watermark.position-direction-<x<or>y> "1000"
```
* `advanced-config.queue-confidentiality-mode`
* `advanced-config.archiving.enabled` (but check the global advanced config key `archiving.enabled` first)
### Print Scripting
Boolean denoting if print scripting is enabled.(Y/N)
```
server-command set-printer-property laptop-alec fake_printer advanced-config.script.enabled "Y"
```
A string stating the reason why print scripting is disabled.
```
server-command set-printer-property laptop-alec fake_printer advanced-config.script.disabled-reason "Insert reason here"
```
* `advanced-config.script.error-count`
* `advanced-config.script.error-desc`
* `advanced-config.script.error-time`
* `advanced-config.script.body`

### Failure mode
Actions if the print if the printer is in error state. i.e connection problems(`PRINT_NEW_WITH_REPLAY`, `PRINT_NEW_NO_REPLAY` or `HOLD`)
```
server-command set-printer-property laptop-alec fake_printer advanced-config.fail.action "PRINT_NEW_WITH_REPLAY"
```
__NOTE__: The following properties are only valid for `advanced-config.fail.action "PRINT_NEW_WITH_REPLAY"` 

By default, after reconnection the job gets charged to `User's personal account`.

To Charge a shared account, you will need to get the shared account id
```
server-command get-shared-account-property <Shared account name> account-id
```
E.g.
```
server-command get-shared-account-property Admin account-id
```
And enter 
server-command set-printer-property laptop-alec fake_printer advanced-config.fail.reconnect.charge-to "PRINT_NEW_WITH_REPLAY"
```
 server-command set-printer-property laptop-alec fake_printer advanced-config.fail.reconnect.shared-acct-id <account number>
```
E.g.
```
 server-command set-printer-property laptop-alec fake_printer advanced-config.fail.reconnect.shared-acct-id 14015
```
Furthermore, after reconnection, the job(by default) logs the job as `The user reported by the print queue`. You can override this value by specifying a particular user.
```
 server-command set-printer-property laptop-alec fake_printer advanced-config.fail.reconnect.log-user-name "ryanr"
 ```
 __NOTE__: If your printer is a [Virtual Queue](https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/find-me-printing.html), you need to override the recommended failure mode to use the above options. (Y/N)
 ```
  server-command set-printer-property laptop-alec fake_printer advanced-config.fail.virtual-queue.override "Y"
 ```
### Hardware checking

* `advanced-config.hw-check.enabled`
* `advanced-config.hw-check.adjust-mode`
* `advanced-config.hw-check.auto-adjust.only-if-less`
* `advanced-config.hw-check.received`
### Email printing
* `advanced-config.email-printing.email`
* `advanced-config.email-printing.guest-email`

### Cost adjustments
* `advanced-config.charge-rates`
* `advanced-config.charge-rates.user-must-select`

* `advanced-config.stats.rolling-day.pages` (Note: Do not use this field with `set-printer-property`)
### Filter
* `advanced-config.filter.docnames.active`. Note if this field is set to "Y" then define individual filter patterns by assigning values to config keys `advanced-config.filter.docnames.names.<n>`, where n is the value "0" for the first filter, "1" for the second and so on.

### Miscellaneous
* `advanced-config.alternate-id`
* `advanced-config.unauthenticated`