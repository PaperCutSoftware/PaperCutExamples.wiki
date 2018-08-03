# Using Advanced Printer Properies

`server-command` and the web services API allow you set and get
properties for printers.

so for example you can say 

```
server-command get-printer-property laptop-alec fake_printer print-stats.page-count
```

or

```
server-command set-printer-property laptop-alec fake_printer disabled
```


Here is the list available properties

* `disabled`
* `print-stats.job-count`
* `print-stats.page-count`
* `cost-model`
* `custom-field-1`
* `custom-field-2`
* `custom-field-3`
* `custom-field-4`
* `custom-field-5`
* `custom-field-6`
* `advanced-config.override-user-level-settings`
* `advanced-config.override-user-level-settings-charge-to`
* `advanced-config.watermark.enabled`
* `advanced-config.watermark.text`
* `advanced-config.watermark.font-size`
* `advanced-config.watermark.gray-level`
* `advanced-config.watermark.position`
* `advanced-config.watermark.position-overrride-x`
* `advanced-config.watermark.position-overrride-y`
* `advanced-config.watermark.position-direction-x`
* `advanced-config.watermark.position-direction-y`
* `advanced-config.queue-confidentiality-mode`
* `advanced-config.archiving.enabled` (but check the global advanced config key `archiving.enabled` first)
* `advanced-config.script.enabled`
* `advanced-config.script.disabled-reason`
* `advanced-config.script.error-count`
* `advanced-config.script.error-desc`
* `advanced-config.script.error-time`
* `advanced-config.script.body`
* `advanced-config.fail.action` (can be `PRINT_NEW_WITH_REPLAY`, `PRINT_NEW_NO_REPLAY` or `HOLD`)
* `advanced-config.fail.reconnect.charge-to` (if `action` is `PRINT_NEW_WITH_REPLAY`)
* `advanced-config.fail.reconnect.shared-acct-id` (if `action` is `PRINT_NEW_WITH_REPLAY`)
* `advanced-config.fail.reconnect.log-user-mode` (if `action` is `PRINT_NEW_WITH_REPLAY`, can be `USER_FROM_PRINT_QUEUE` or `USER_OVERRIDE` )
* `advanced-config.fail.reconnect.log-user-name` (if `log-user-mode` is `USER_OVERRIDE`)
* `advanced-config.fail.virtual-queue.override`
* `advanced-config.hw-check.enabled`
* `advanced-config.hw-check.adjust-mode`
* `advanced-config.hw-check.auto-adjust.only-if-less`
* `advanced-config.hw-check.received`
* `advanced-config.email-printing.email`
* `advanced-config.email-printing.guest-email`
* `advanced-config.alternate-id`
* `advanced-config.override-no-popup-charge-personal`
* `advanced-config.override-no-popup-charge-shared`
* `advanced-config.override-no-popup-charge-shared-id`
* `advanced-config.override-no-popup-shared-account-action`
* `advanced-config.unauthenticated`
* `advanced-config.charge-rates`
* `advanced-config.charge-rates.user-must-select`
* `advanced-config.stats.rolling-day.pages` (Note: Do not use this field with `set-printer-property`)
* `advanced-config.filter.docnames.active`. Note if this field is set to "Y" then define individual filter patterns by assigning values to config keys `fake_printer advanced-config.filter.docnames.names.<n>`, where n is the value "0" for the first filter, "1" for the second and so on.
