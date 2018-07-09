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

The official documentation is a bit vague what about the available properties.

Here is the complete list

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
* `override-user-level-settings`
* `override-user-level-settings-charge-to`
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
* `advanced-config.archiving.enabled`
* `advanced-config.script.enabled`
* `advanced-config.script.disabled-reason`
* `advanced-config.script.error-count`
* `advanced-config.script.error-desc`
* `advanced-config.script.error-time`
* `advanced-config.script.body`
* `advanced-config.fail.action`
* `advanced-config.fail.reconnect.charge-to`
* `advanced-config.fail.reconnect.shared-acct-id`
* `advanced-config.fail.reconnect.log-user-mode`
* `advanced-config.fail.reconnect.log-user-name`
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
* `advanced-config.stats.rolling-day.pages`

