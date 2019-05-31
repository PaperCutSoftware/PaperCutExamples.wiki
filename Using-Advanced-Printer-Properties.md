`server-command` and the web services API allow you set and get
properties for printers and [devices](https://github.com/PaperCutSoftware/PaperCutExamples/wiki/Configuring-And-Applying-Changes-To-Devices).

```
server-command get/set-printer-property <print server> <printer name> [<value>]
```
E.g:

```
server-command get-printer-property laptop-alec fake_printer disabled
```
```
server-command set-printer-property laptop-alec fake_printer disabled true
```

Alernatively, as of PaperCut NG/MF 19.1, you can assign and retieve multiple properties at a time(through the web services API __only__):
```python
import xmlrpc.client
from ssl import create_default_context, Purpose
import sys

host="http://localhost:9191/rpc/api/xmlrpc" # If not localhost then the client address will need to be whitelisted in PaperCut

auth="password"  # Value defined in advanced config property "auth.webservices.auth-token". Should be random

proxy = xmlrpc.client.ServerProxy(host, verbose=False,
      context = create_default_context(Purpose.CLIENT_AUTH))

properties = [["advanced-config.watermark.enabled","Y"],
["advanced-config.WATERMARK.text", "TESTING FROM COMMAND LINE %user% at %date% "],
["advanced-config.watermark.font-size", "14"],
["advanced-config.watermark.gray-level", "DARK"],
["advanced-config.watermark.position", "CROSS"],
["advanced-config.watermark.position-overrride-x","650"],
["advanced-config.watermark.position-overrride-y","1500"],
["advanced-config.watermark.position-direction-x", "Y"],
["advanced-config.watermark.position-direction-y", "Y"]]

# properties = ["advanced-config.watermark.enabled",
# "advanced-config.watermark.text",
# "advanced-config.watermark.font-size",
# "advanced-config.watermark.gray-level",
# "advanced-config.watermark.position",
# "advanced-config.watermark.position-overrride-x",
# "advanced-config.watermark.position-overrride-y",
# "advanced-config.watermark.position-direction-x",
# "advanced-config.watermark.position-direction-y"]

server = "l-ryanr.papercutsoftware.com"
printer = "toshiba2505"

try:
    result = proxy.api.setPrinterProperties(auth, server, printer, properties);
    # result = proxy.api.getPrinterProperties(auth, server, printer, get_properties);
except xmlrpc.client.Fault as error:
    # Handle exceptions
    print("\ncalled get/set printer properties. Return fault is {}".format(error.faultString))
    sys.exit(1)
except xmlrpc.client.ProtocolError as error:
    print("\nA protocol error occurred\nURL: {}\nHTTP/HTTPS headers: {}\nError code: {}\nError message: {}".format(
        error.url, error.headers, error.errcode, error.errmsg))
    sys.exit(1)

print(result)
```

Here is the list available printer properties

* `disabled`
* `print-stats.job-count` (Note: This is a __read only__ property)
* `print-stats.page-count` (Note: This is a __read only__ property)
* `printer-id` (Note: This is a __read only__ property, PaperCut MF/NG 18.3 and above)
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
* `advanced-config.filter.docnames.active`. Note if this field is set to "Y" then define individual filter patterns by assigning values to config keys `advanced-config.filter.docnames.names.<n>`, where n is the value "0" for the first filter, "1" for the second and so on.

NOTES:

1. *IMPORTANT: The web services API (or server-commnand) will
not validate the values you provide when setting properties. It is
your responsibility to check they are correct.*
2. When setting the properties `advanced-config.override-no-popup-charge-shared-id` or
`advanced-config.fail.reconnect.shared-acct-id` use the value returned from
`getSharedAccountProperty(auth,  "account-id")` method or the corresponding `server-command get-sharedaccount-property ... account-id` command
(supported in PaperCut MF/NG 18.3 and above)

3. The `printer-id` attribute is useful when using the PaperCut NG/MF
[System Health interface](https://www.papercut.com/support/resources/manuals/ng-mf/common/topics/tools-monitor-system-health-api.html) 
<!--Is is also useful when setting the advanced-config.ext-device.assoc-printers attribute -->

