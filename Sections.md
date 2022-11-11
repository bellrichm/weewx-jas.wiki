# Sections

A weewx-jas [page](https://github.com/bellrichm/weewx-jas/wiki/Pages) consists of [charts](https://github.com/bellrichm/weewx-jas/wiki/Charts) and sections.
Sections display information other than charts and can included on any [page](https://github.com/bellrichm/weewx-jas/wiki/Pages).

## The `[[[[current]]]]` section

This section is used to display the current value of WeeWX observations.

### observation

An observation can be displayed more promimently by setting `observation =` to the desired observation.

### header_max_decimals

The maximum number of decimals to display for the 'header' observation.
The default is not set.

### The `[[[[[observations]]]]]` section

#### The `[[[[[[observation-name]]]]]]` section

Each section is the name of a WeeWX observation to be displayed.
The observations are displayed in the order that they are in.
#### max_decimals

The maximum number of decimals to display for this observation.
The default is not set.

#### mqtt

When set to false the observation will not be updated from the MQTT message.
This is useful for observations that are 'summed', like rain and ET.
The default is `True`.

##### suffix

Additional text to be appended to the observation value.
This can be a combination of WeeWX `tags`.

##### type

The WeeWX `aggregate_type`.
The default is not having it set.

##### unit
A WeeWX `unit`.
This observation will be converted to this unit.

A configured `current` section would look something like this.

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            [[[[current]]]]
                observation = outTemp
                [[[[[observations]]]]]
                    [[[[[[outTemp]]]]]]
                    [[[[[[heatindex]]]]]]
                    [[[[[[windchill]]]]]]
                    [[[[[[dewpoint]]]]]]
                    [[[[[[outHumidity]]]]]] 
```

## The `[[[[forecast]]]]` section

WeeWX-jas uses [Aeris](https://www.aerisweather.com) for its forecast information.
There is no configuration, but the `client_id =` and `client_secret =` must be set and then included on a [page](https://github.com/bellrichm/weewx-jas/wiki/Pages).

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            client_id = REPLACE_ME
            client_secret = REPLACE_ME
```

## The `[[[[minmax]]]]` section

This section is used to display the min/max value of WeeWX observations.
Each observation to be displayed is 'listed' below the `[[[[minmax]]]]` setting.

### data_binding =

### The `[[[[[observations]]]]]` section

#### The `[[[[[[observation-name]]]]]]` section

Each section is the name of a WeeWX observation to be displayed.
The observations are displayed in the order that they are in.

#### max_decimals

The maximum number of decimals to display for this observation.
The default is not set.

##### data_binding =

##### unit
A WeeWX `unit`.
This observation will be converted to this unit.

A configured `minmax` section would look something like this.

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            [[[[minmax]]]]
                [[[[[observations]]]]]
                    [[[[[[outTemp]]]]]]
                    [[[[[[heatindex]]]]]]
                    [[[[[[windchill]]]]]]
                    [[[[[[dewpoint]]]]]]
                    [[[[[[outHumidity]]]]]]  
```

## The `[[[[radar]]]]` section

No configuration of the `radar` section is required.
It just needs to be included on a [page](https://github.com/bellrichm/weewx-jas/wiki/Pages).

## The `[[[[thisdate]]]]` section

### data_binding - 

### The `[[[[[observations]]]]]` section

#### The `[[[[[[observation-name]]]]]]` section

Each section is the name of a WeeWX observation to be displayed.
The observations are displayed in the order that they are in.

##### data_binding =

##### type

The WeeWX `aggregate_type`.
The default is not having it set.

##### unit
A WeeWX `unit`.
This observation will be converted to this unit.

A configured `thisdate` section would look something like this.

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            [[[[thisdate]]]]
                [[[[[observations]]]]]
                    [[[[[[outTemp]]]]]]
                    [[[[[[heatindex]]]]]]
                    [[[[[[windchill]]]]]]
                    [[[[[[dewpoint]]]]]]
                    [[[[[[outHumidity]]]]]]  
```

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            client_id = REPLACE_ME
            client_secret = REPLACE_ME
             
            [[[[current]]]]
                observation = outTemp
                [[[[[observations]]]]]
                    [[[[[[outTemp]]]]]]
                    
            [[[[minmax]]]]
                [[[[[observations]]]]]
                    [[[[[[outTemp]]]]]]
                    
            [[[[thisdate]]]]
                [[[[[observations]]]]]
                    [[[[[[outTemp]]]]]]
                    
            [[[[pages]]]]
                [[[[[day]]]]]
                    [[[[[[current]]]]]]
                    [[[[[[minmax]]]]]]
                    [[[[[[forecast]]]]]]
                    [[[[[[radar]]]]]]
                [[[[[year]]]]] 
                    [[[[[[thisdate]]]]]]
```
