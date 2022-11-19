# Localization

With  the exception of date/time formatting, weewx-jas uses [WeeWX localization support](http://http://weewx.com/docs/customizing.htm).
weewx-jas does not follow WeeWX convention for these reasons.

1. WeeWX uses javascript to format the dates and times.
Because weewx-jas receives some data via MQTT it formats the data with [momentjs](http://https://momentjs.com).
2. weewx-jas allows different date and time formats depending on the context.

For example the date shown as an x-axis label might be different than what is shown in the tooltip.
This results in date and time formats also being defined in the 'lang.conf' file under the `[Texts]` section.
If one wishes to change the format but does not want or need to translate the skin, the weewx.conf can be updated to accomplish this.
It would look something like this.

```
[StdReport]
.
.
.
    [[jas]]
        skin = jas
.
.
.
        [[[Texts]]]
            [[[[aggregate_interval_none]]]]
                tooltip_x              = HH:mm
                xaxis_label            = HH:mm    
                label                  = HH:mm 
```
