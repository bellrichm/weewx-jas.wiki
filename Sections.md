# Sections

A weewx-jas [page](https://github.com/bellrichm/weewx-jas/wiki/Pages) consists of [charts](https://github.com/bellrichm/weewx-jas/wiki/Charts) and sections.
Sections display information other than charts and can included on any [page](https://github.com/bellrichm/weewx-jas/wiki/Pages).

## [[[[current]]]]

This section is used to display the current value of WeeWX observations.
Each observation to be displayed is 'listed' below the `[[[[current]]]]` setting.

### observation

An observation can be displayed more promimently by setting `observation =` to the desired observation.

### [*observation*]

#### source

#### suffix

#### type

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

## [[[[forecast]]]]

WeeWX-jas uses [Aeris](https://www.aerisweather.com) for its forecast information.
There is no configuration, but the `client_id =` and `client_secret =` must be set and then included on a [page](https://github.com/bellrichm/weewx-jas/wiki/Pages).

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            client_id = REPLACE_ME
            client_secret = REPLACE_ME
```

## [[[[minmax]]]]

This section is used to display the min/max value of WeeWX observations.
Each observation to be displayed is 'listed' below the `[[[[minmax]]]]` setting.

### [[[[[observations]]]]]

#### [[[[[[*observation*]]]]]]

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

## [[[[radar]]]]

No configuration of the `radar` section is required.
It just needs to be included on a [page](https://github.com/bellrichm/weewx-jas/wiki/Pages).

## [[[[thisdate]]]]

### [[[[[observations]]]]]

#### [[[[[[*observation*]]]]]]

##### type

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
