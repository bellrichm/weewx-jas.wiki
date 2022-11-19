# Defining New Charts

WeeWX uses [Apache ECharts](https://echarts.apache.org/en/index.html) to generate the charts.
A very complete set of [reference documentation](https://echarts.apache.org/handbook/en/get-started) exists.
WeeWX-jas also contains some [basic charts](https://github.com/bellrichm/weewx-jas/wiki/Pages).

With the exception of `series` and `weewx`, options map directly to [EChart configuration options](https://echarts.apache.org/en/option.html).
Specifically, objects ({}) in the echart configuration map to sections ([]) in the weewx.conf.
So if you wanted to configure the title for the chart, the echart configuration  would look like this.

```
var option = {
  title: {
    left: 'center',
    text: 'Inside Temperature',
  }}
  ```

  And the weewx.conf would look like this.

  ```
  [[[[chart_definitions]]]]
      [[[[[inTempChart]]]]]
          [[[[[[title]]]]]]
              left = "'center'"
              text = "'Inside Temperature'"
```

## `[[[[chart_definitions]]]]`

This section is used to define the additional charts.

### `[[[[[chart-name]]]]]`

Each  additional `chart` gets it is own section.
The section is the name of the chart.
The additional charts can then be included on any [page](ToDo:).

#### _EChart Options_

Any valid [EChart option and sub-option(s)](https://echarts.apache.org/en/option.html#yAxis).

#### `[[[[[[weewx]]]]]]`

The `weewx` section is for options that are used by weewx-jas.

data_binding = Sets the WeeWX data_binding for this chart.

title =

##### `[[[[[[[yAxis]]]]]]]`

###### `[[[[[[[[index-number]]]]]]]]`

####### _EChart Options_

Any valid [yAxis option and sub-option(s)](https://echarts.apache.org/en/option.html).

#### `[[[[[[series]]]]]]`

The `[[[[[[series]]]]]]` option can have `N` subsections.
Each subsection is a WeeWX observation to be plotted.
weewx-jas will create the `name` and `data` options for each series.

#### `[[[[[[[observation-name]]]]]]]`

aggregate_type  =

data_binding =

observation =

##### _EChart Options_

So if you wanted to configure a series that charted the inTemp observation, the javascript would look like this.

```
var option = {
  series: [{
    type: 'line',
    smooth: true,
    symbol: 'none',
    label: {
      show: true,
      fontSize: 20,
    },
  } ]}
```

And the weewx.conf would look like this.

```
[[[[chart_definitions]]]]
    [[[[[inTempChart]]]]]
        [[[[[[series]]]]]]
            [[[[[[[inTemp]]]]]]]
                type = "'line'"
                smooth = true
                symbol = "'none'"
                [[[[[[[[label]]]]]]]]
                    show = true
                    fontSize = 20
```

##### `[[[[[[[[weewx]]]]]]]]`

The `weewx` section is for options that are used by weewx-jas.

- `data_binding` - Sets the WeeWX data_binding for this observation .
- `aggregate_type` - Sets the WeeWX aggregate_type for this observation.
- `unit` -

Putting it all together, the WeeWX configuration would look like this.

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            [[[[chart_definitions]]]]
                [[[[[inTempChart]]]]]
                    [[[[[[title]]]]]]
                        left = "'center'"
                        text = "'Inside Temperature'"
                    [[[[[[series]]]]]]
                        [[[[[[[inTemp]]]]]]]
                            type = "'line'"
                            smooth = true
                            symbol = "'none'"
                            [[[[[[[[label]]]]]]]]
                                show = true
                                fontSize = 20
```

Or using weewx-jas defaults, a simple line chart of `inTemp` and `outTemp` would like lthis.

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            [[[chart_definitions]]]]
                [[[[[inTempChart]]]]]
                    [[[[[[series]]]]]]
                        [[[[[[[inTemp]]]]]]]
                        [[[[[[[outTemp]]]]]]]

```
