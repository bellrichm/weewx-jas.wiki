# Sections

A weewx-jas [page](https://github.com/bellrichm/weewx-jas/wiki/Pages) consists of [charts](https://github.com/bellrichm/weewx-jas/wiki/Charts) and sections.
Sections display information other than charts and can included on any [page](https://github.com/bellrichm/weewx-jas/wiki/Pages).

## current

This section is used to display the current value of WeeWX observations.
Each observation to be displayed is 'listed' below the `[[[[current]]]]` setting.

## forecast

WeeWX-jas uses [Aeris](https://www.aerisweather.com) for its forecast information.
The `client_id =` and `client_secret =` must be set.

## minmax

This section is used to display the min/max value of WeeWX observations.
Each observation to be displayed is 'listed' below the `[[[[minmax]]]]` setting.

A configured `minmax` section would look something like this.

```
            [[[[minmax]]]]
                [[[[[observations]]]]]
                    [[[[[[outTemp]]]]]]
                    [[[[[[heatindex]]]]]]
                    [[[[[[windchill]]]]]]
                    [[[[[[dewpoint]]]]]]
                    [[[[[[outHumidity]]]]]]  
```

### observation

An observation can be displayed more promimently by setting `observation =` to the desired observation.

A configured `cuurent` section would look something like this.

```
            [[[[current]]]]
                observation = outTemp
                [[[[[observations]]]]]
                    [[[[[[heatindex]]]]]]
                    [[[[[[windchill]]]]]]
                    [[[[[[dewpoint]]]]]]
                    [[[[[[outHumidity]]]]]]
```
### observation

An observation can be displayed more promimently by setting `observation =` to the desired observation.

A configured `cuurent` section would look something like this.

```
            [[[[current]]]]
                observation = outTemp
                [[[[[observations]]]]]
                    [[[[[[heatindex]]]]]]
                    [[[[[[windchill]]]]]]
                    [[[[[[dewpoint]]]]]]
                    [[[[[[outHumidity]]]]]]
```

## radar

No configuration of the `radar` section is required.
It just needs to be included on a [page](https://github.com/bellrichm/weewx-jas/wiki/Pages).

## reload

Experimental

## thisdate

## zoomcontrol
