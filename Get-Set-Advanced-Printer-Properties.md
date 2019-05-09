# Using Advanced Printer Properties


`server-command` and the web services API allow you set and get
properties for printers.

so for example you can say 

```
server-command get-printer-property laptop-alec fake_printer print-stats.page-count
```

or

```
server-command set-printer-property laptop-alec fake_printer disabled true
```

**SPECIAL NOTE: In many instances the web services API (or server-commnand) will
not validate the values you provide when setting properties. It is
your responsibility to check they are correct.**

Here is the list available properties

* `disabled`
* `print-stats.job-count` (Note: This is a read only property)
* `print-stats.page-count` (Note: This is a read only property)
* `printer-id` (Note: This is a read only property, PaperCut MF/NG 18.3 and above)
* `cost-model` (Note: This is a read only property)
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
* `advanced-config.filter.docnames.active`. Note if this field is set to "Y" then define individual filter patterns by assigning values to config keys `advanced-config.filter.docnames.names.<n>`, where n is the value "0" for the first filter, "1" for the second and so on.

NOTES:

1. When setting the properties `advanced-config.override-no-popup-charge-shared-id` or
`advanced-config.fail.reconnect.shared-acct-id` use the value returned from
`getSharedAccountProperty(auth,  "account-id")` method or the corresponding `server-command get-sharedaccount-property ... account-id` command
(supported in PaperCut MF/NG 18.3 and above)

2. The `printer-id` attribute is useful when using the PaperCut NG/MF
[System Health interface](https://www.papercut.com/support/resources/manuals/ng-mf/common/topics/tools-monitor-system-health-api.html)
<!--Is is also useful when setting the advanced-config.ext-device.assoc-printers attribute -->


## Defining cost models

PaperCut MF/NG allows a lot flexibility in setting various
cost models for printers and copiers,
see the tab `Printers` -> Select printer -> `Charging`.
For the following information to make sense you need to be
familiar with the setup of cost models in the PaperCut MF/NG
admin interface. More information at https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/printer-diff-charging.html


So setting up printer charging is a two stage process

1. Define the details of a cost model
2. Select that cost model for use on the printer.

At the current time step 1 may be performed via the `server-command`
utility or web servies API (or admin web interface). Step 2
must be done via the admin web interface.

### Cost models

PaperCut supports six diferent cost models, which have different names depending on where you are:

| Name in Web Interface | Value returned by `get-printer-property cost-model`| name in advanced attribute |
|--------------------|------|---------|
|simple | SIMPLE | n/a  (see below)|
|standard | SIZE_TABLE | pst |
|by paper size category| SIZE_CATEGORY | psc |
|by paper sizes | SIZE_DETAILED | psi |
| by paper length | SIZE_LENGTH | length |
|by paper area |   AREA | area |


### Setting up the individual costs in each model

#### Simple

This is easy -- use the server-command sub command `set-printer-cost-simple`. For example

```
server-command set-printer-cost-simple laptop-alec fake_printer 0.03
```

#### Standard

See
https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/printer-diff-charging.html#printer-charging-type-standard

If the charge model is set to standard then the costs are defined in a series of attributes, one for
each combination of paper size, color or greyscale, and simplex or duplex. So for instance

`advanced-config.cost.pst.11x17.color.simplex`

The first group of attributes set the costs for the default paper size

* `advanced-config.cost.pst.default.color.duplex`
* `advanced-config.cost.pst.default.color.simplex`
* `advanced-config.cost.pst.default.grayscale.duplex`
* `advanced-config.cost.pst.default.grayscale.simplex`
* `advanced-config.cost.pst.default.enabled`

Then for each set of paper sizes that do not use the default cost model
a set of custom costs must be defined. So for instance

* `advanced-config.cost.pst.letter.color.duplex`
* `advanced-config.cost.pst.letter.color.simplex`
* `advanced-config.cost.pst.letter.grayscale.duplex`
* `advanced-config.cost.pst.letter.grayscale.simplex`

Additionally each paper size must be enabled with an additional attribute. For example

* `advanced-config.cost.pst.letter.enabled`

set to "`Y`". It can be set to "`N`" to disable the costs for the corresponding paper size.
Note that the `default` paper size must also have an enabled attribute set
(See the example for `default` above)


#### Paper size category

See https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/printer-diff-charging.html#printer-charging-category

For information on duplex discount see
https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/printer-diff-charging.html#printer-duplex-discount-calculation


Set values for the following attributes

* `advanced-config.cost.psc.duplex.type`	"LESS_PER_PAGE"
* `advanced-config.cost.psc.duplex.value`	"0.0"
* `advanced-config.cost.psc.grayscale.type`	"LESS_PER_PAGE"
* `advanced-config.cost.psc.grayscale.value`	"0.0"
* `advanced-config.cost.psc.large.type`	"EXTRA_PER_PAGE"
* `advanced-config.cost.psc.large.value`	"0.0"
* `advanced-config.cost.psc.verylarge.type`	"EXTRA_PER_PAGE"
* `advanced-config.cost.psc.verylarge.value`	"0.0"

Alternatively this can be configured as a percentage 

* `advanced-config.cost.psc.duplex.type`	"PERCENT_LESS"
* `advanced-config.cost.psc.duplex.value`	"10.0"
* `advanced-config.cost.psc.grayscale.type`	"PERCENT_LESS"
* `advanced-config.cost.psc.grayscale.value`	"5.0"
* `advanced-config.cost.psc.large.type`	"PERCENT_EXTRA"
* `advanced-config.cost.psc.large.value`	"10.0"
* `advanced-config.cost.psc.verylarge.type`	"PERCENT_EXTRA"
* `advanced-config.cost.psc.verylarge.value`	"20.0"

#### Paper Sizes

See https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/printer-diff-charging.html#printer-charging-paper-size

First define costs for a default colour and greyscale page

* `advanced-config.cost.cost.psi.grayscale.default` "0.03"
* `advanced-config.cost.cost.psi.color.default`   "0.03"

Next define the discount for duplex (both type and  value)

* `advanced-config.cost.psi.duplex.discount.type` "LESS_PER_PAGE" or
* `advanced-config.cost.psi.duplex.discount.type` "PERCENT_LESS"

Then custom costs can be added for each page size that is different
to the default. For example

* `advanced-config.cost.psi.grayscale.a4`  "0.02"
* `advanced-config.cost.psi.color.a4`  "0.01"

#### Paper Length

See https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/printer-diff-charging.html#printer-charging-paper-length

For information on duplex discount see
https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/printer-diff-charging.html#printer-duplex-discount-calculation

* `advanced-config.cost.length.cost.unit`    "PER_FOOT" or "PER_METRE"
* `advanced-config.cost.length.cost.value`    "0.30"
* `advanced-config.cost.length.duplex.type`    "LESS_PER_PAGE"  or "PERCENT_LESS"
* `advanced-config.cost.length.duplex.value`    "3.0"
* `advanced-config.cost.length.grayscale.type`   "LESS_PER_PAGE"  or "PERCENT_LESS"
* `advanced-config.cost.length.grayscale.value`   "7.5"

#### Paper Area

See https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/printer-diff-charging.html#printer-charging-paper-area

For information on duplex discount see
https://www.papercut.com/support/resources/manuals/ng-mf/applicationserver/topics/printer-diff-charging.html#printer-duplex-discount-calculation


* `advanced-config.cost.area.cost.unit`  "PER_SQUARE_FOOT" or "PER_SQUARE_METRE"
* `advanced-config.cost.area.cost.value`  "0.03"
* `advanced-config.cost.area.duplex.type` "LESS_PER_PAGE" or "PERCENT_LESS"
* `advanced-config.cost.area.duplex.value`    "0.3"
* `advanced-config.cost.area.grayscale.type` "LESS_PER_PAGE" or "PERCENT_LESS"
* `advanced-config.cost.area.grayscale.value` "7.5"



## Device Properties supported in PaperCut MF

The get/set printer properties feature can also be used to manage the
properties associated with multi function devices in PaperCut MF.

In that case instead of providing the print server name the text "__`device`__" is used.
For example

```
server-command set-printer-property device dev-test-device  advanced-config.ext-device.card-no-regex '^(?:;0)?(\d{8})'
```

__PLEASE NOTE__:

1. Not all values are valid on every device type
2. There is little validation when using these commands that correct values are supplied. Generally you are expected to only supply valid values.


Configuring advanced attributes, include a custom message:
```
server-command set-printer-property device <device-name> advanced-config.<key-name> <value>
```
You can get the key Advanced Config key name under the Advanced Config tab on the device page. Example:
```
server-command set-printer-property device LibraryCopier advanced-config.ext-device-msg.welcome-text “WELCOME”
```

You can set the device groups using the following command:
```
set-printer-groups device <device-name> <group_names>
```

The attributes can be grouped under the following headings:

### Authentication

Boolean indicating if username/password authentication is enabled. (Y/N)
```
advanced-config.ext-device.auth-mode.username-password
```
__NOTE__: You must set the value of `ext-device.auth-mode.username-password` __*before*__ you can
set the value of `ext-device.auth-mode.card` *or* `ext-device.auth-mode.identity-no`.

Boolean indicating if card authentication is enabled. (Y/N)
```
advanced-config.ext-device.auth-mode.card
```

The pin is required for card. (Y/N)
```
advanced-config.ext-device.auth.pin-required-for-card
```

__NOTE__: Set the value of `ext-device.auth-mode.card` before setting the value of `advanced-config.ext-device.auth.pin-required-for-card`

Boolean indicating if identity number authentication is enabled. (Y/N)
```
advanced-config.ext-device.auth-mode.identity-no
```

The pin is required for ID. (Y/N)
```
advanced-config.ext-device.auth.pin-required-for-id
```
__NOTE__: Set the value of `ext-device.auth-mode.identity-no` before setting the value of `ext-device.auth.pin-required-for-id`

The auto login username for the device. <username>
```
advanced-config.ext-device.auth.auto-login-username
```

Determines if the device has self-registration enabled. (Y/N)
```
advanced-config.ext-device.self-registration-enabled
```

Determines if the device has self-association with card enabled. (Y/N)
```
advanced-config.ext-device.self-association-with-card-enabled
```

Determine if the card number should be used for the username (if no username is supplied). (Y/N)
```
advanced-config.ext-device.self-registration-use-card-as-username
```
    * Determines whether we request the PIN for self-registration. NOTE: this pin is also used as the user's password.
    * This is enabled by default. (Y/N)
```
  ext-device.self-registration-request-pin
```

If defined, only cards matching this regex are allowed to be registered.(String with REGEX)
```
advanced-config.ext-device.self-registration-allowed-card-regex
```

If defined, only cards matching this regex are allowed to be associated with existing accounts. (String with REGEX)
```
advanced-config.ext-device.self-association-allowed-card-regex
```

Determine if card swipe logout is allowed. (Y/N)
```
advanced-config.ext-device.swipe-logout-allowed
```

### Additional release options

Indicates if all users should be released on login (if in secure mode and they have the credit).
```
advanced-config.ext-device.release-all-on-login
```

Specifies the mode for releasing jobs to the device when its in error (ALLOW/DISALLOW)
```
advanced-config.ext-device.allow-release-on-error
```

Specifies the list of SNMP errors treated as release error when release on error is not allowed. More info here  https://www.papercut.com/kb/Main/PreventJobReleasePrinterError
```
advanced-config.ext-device.block-release-on-error.snmp-error-list
```


### Other

Self-associate a card with the secondary ID field,
as described [here](https://www.papercut.com/kb/Main/SelfAssociateSecondaryIDField)

```
advanced-config.ext-device.card-self-association.use-secondary-card-number
```

Determine if offline mode is allowed. (Y/N)
```
advanced-config.ext-device.offline-allowed
```

The delay (in seconds) between detecting a connection failure and starting offline. (integer)
```
advanced-config.ext-device.offline-delay-seconds
```

Determine if a code must be entered to unlock offline operation. (Y/N)
```
advanced-config.ext-device.offline-unlock-required
```

The code to unlock offline operation when required. (string)

```
advanced-config.ext-device.offline-unlock-code
```

You should also review the following global setting

```
[ext-device.allow-new-pin-for-id-num](https://www.papercut.com/kb/Main/CardLessAuthentication)
```

### Integrated Scanning

True indicates whether integrated scanning feature is enabled for the device (Y/N) WARNING, setting this prior to the device advertising it’s capabilities to the Application Server can result in a warning to be displayed on the screen.  
```
advanced-config.ext-device.integrated-scanning.enabled
```
